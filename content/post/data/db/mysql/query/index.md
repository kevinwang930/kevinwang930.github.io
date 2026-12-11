---
title: "MySQL Query Processing Internals"
date: 2024-09-13T18:07:46+08:00
categories:
- data
- db
- mysql
tags:
- data
- db
- mysql
keywords:
- mysql
- query-processing
- parser
- optimizer
- volcano
#thumbnailImage: //example.com/image.jpg
---

MySQL processes SQL queries across a layered architecture that cleanly separates connection handling, SQL compilation, and query optimization in the server layer (`mysqld`) from physical data storage, indexing, and transactions in pluggable storage engines like InnoDB. This post walks through MySQL's overall architecture and traces the full execution path of a query—from socket accept and wire framing down to Volcano execution and commit.

<!--more-->

# 1. MySQL Architecture Overview

MySQL is organized into four distinct layers, separating relational query processing from physical storage so different storage engines can share the same SQL frontend, optimizer, and replication pipeline:

![MySQL Server Architecture](images/arch.png)

1. **Client Layer (Connectors & Tools)**: Application drivers (JDBC, ODBC, Python, Node.js, Go, C/C++) and CLI tools (`mysql`, MySQL Shell) that connect over TCP or local IPC sockets using the MySQL wire protocol.
2. **MySQL Server Layer (`mysqld`)**: Handles all storage-engine-agnostic work:
   * **Connection & Thread Management**: Accepts connections, authenticates clients, manages TLS, and schedules session threads.
   * **SQL Interface, Parser & Optimizer**: Parses SQL text into a syntax tree, resolves tables/columns/privileges, acquires metadata locks, chooses an execution plan via cost-based optimization, and executes the plan using Volcano iterators.
   * **Server-Level Services**: Manages views, triggers, stored routines, global caches (such as the table and metadata caches), and the **Binary Log** (used for replication and point-in-time recovery).
3. **Pluggable Storage Engine Layer**: Manages how rows and indexes are physically stored, cached, locked, and recovered. **InnoDB** is the default transactional ACID engine (clustered B+Tree indexes, Buffer Pool, MVCC snapshots, row/gap/next-key locks, and Redo/Undo logs), while other engines (`Memory`, `MyISAM`, `NDB`) can be selected per table. The server talks to every engine through two C++ interfaces: **`handlerton`** (engine-global hooks such as transaction prepare/commit) and **`handler`** (per-table cursors such as `ha_innobase` for point lookups, range scans, and row mutations).
4. **Physical Storage Layer (Files & Logs)**: Persists tablespaces (`.ibd` data and index pages), InnoDB Redo/Undo logs, and server-level Binary, Error, General, and Slow Query logs on the filesystem.

## 1.1 End-to-End Query Lifecycle

Every SQL statement travels through seven stages from the incoming client packet to the final reply:

1. **Network & Connection Management**: The server accepts the connection, authenticates the client, and decodes each incoming wire packet into a command.
2. **Lexical Analysis, Parsing, & Contextualization**: SQL text is tokenized into an AST, then assembled into query blocks, referenced table lists, expressions, and a command object.
3. **Table Opening, Metadata Locking, & Semantic Resolution**: Referenced tables are protected from concurrent DDL with metadata locks, opened from the table cache, and bound to real columns and types.
4. **Server & Storage Engine Locking**: The statement acquires required table locks and attaches a storage-engine transaction before planning begins.
5. **Logical & Physical Query Optimization**: Predicates are rewritten and simplified, and the cost-based optimizer chooses access paths, join order, and a physical plan.
6. **Volcano Iterator Compilation & Execution**: The physical plan is compiled into an iterator tree that pulls rows from the storage engine and streams results back over the socket.
7. **Transaction Commit, Binary Logging, & Statement Teardown**: The server coordinates commit/rollback across the storage engine and binary log, then releases tables, locks, and statement memory.

## 1.2 Core Runtime Structures & ACID Cooperation

Across those seven stages, every active session and statement is anchored by three lightweight runtime objects:

* **`THD` (Thread Descriptor)**: Bound 1:1 to a client session, holding its network state (`NET`, `Protocol`), active query string, session variables, metadata lock context (`MDL_context`), open tables, transaction state, diagnostics area, and statement memory arena.
* **`LEX`**: Holds the compiled representation of one SQL statement—its `Query_expression` / `Query_block` tree, referenced `Table_ref` list, and target `Sql_cmd`.
* **`MEM_ROOT`**: A per-statement arena allocator embedded in `THD`. Instead of calling `malloc`/`free` per AST node, expression `Item`, or iterator, MySQL bump-allocates statement objects from contiguous slabs and reclaims the entire arena in $O(1)$ time via `ClearForReuse()` at statement end.

Relational **ACID** guarantees are likewise split cleanly between the SQL Server Layer and InnoDB:

| Property | SQL Server Layer (`mysqld`) | Storage Engine (InnoDB) |
|---|---|---|
| **Atomicity** | Coordinates cross-engine & binlog atomicity via XA Two-Phase Commit (`MYSQL_BIN_LOG`). | Records row pre-images in Undo Logs (`trx_undo_t`) for statement and transaction rollback. |
| **Consistency** | Enforces strict type checks, `CHECK` constraints, triggers, and schema stability (`MDL`). | Preserves physical page integrity with Doublewrite Buffer, Redo Log, and page checksums. |
| **Isolation** | Enforces DDL/DML concurrency with Metadata Locks (`MDL_context`). | Enforces row concurrency with MVCC (`ReadView` + Undo chains) and Record/Gap/Next-Key locks. |
| **Durability** | Flushes and syncs the Binary Log (`sync_binlog`) during group commit. | Flushes the Redo Log (`innodb_flush_log_at_trx_commit`) on commit. |

---

# 2. Network & Connection Management

Before any SQL statement can be parsed or executed, `mysqld` must expose transport endpoints, accept incoming clients without stalling active queries, assign each connection an execution thread, authenticate the session, and frame commands over the wire.

### High-Level Network & Threading Model

MySQL's network layer is built around three straightforward design choices:

1. **Multi-Transport Listening**: At startup, the server opens TCP listeners (default port `3306`, plus an optional dedicated admin port `33062`) alongside local IPC endpoints—Unix-domain sockets (`/var/run/mysqld/mysqld.sock`) on Linux/macOS, or Named Pipes and Shared Memory on Windows. Clients connecting to `localhost` automatically use the Unix socket to stay in kernel IPC and bypass the TCP/IP stack.
2. **One Dedicated Thread Per Connection (Default)**: In MySQL Community Server (`thread_handling = one-thread-per-connection`), a single listener loop accepts sockets via `poll()`/`select()` and hands each connection to **one dedicated OS thread (`pthread`) for its entire lifetime**. A connection **never migrates between threads**, even while completely idle: between commands, its thread simply sleeps in a blocking socket `read()` (bounded by `wait_timeout` / `interactive_timeout`) holding its `THD` state.
3. **Thread Cache ≠ Multiplexed Thread Pool**: Setting `thread_cache_size > 0` does *not* multiplex multiple live connections onto fewer threads. Instead, when a client **disconnects**, its worker thread destroys the closed `THD` and parks in the thread cache so a *future* connection can reuse the OS thread without paying for `pthread_create()`.
   * *Why not use a fixed worker thread pool by default?* Unlike stateless HTTP servers, MySQL sessions hold open transactions and InnoDB row locks across statements. In a naive fixed pool, if all workers block waiting on locks held by an idle client, that client's `COMMIT` queues up with no free worker to run it—deadlocking the server. Solving this requires instrumenting blocking waits (`thd_wait_begin` / `thd_wait_end`), priority queues, and stall-triggered oversubscription—capabilities MySQL exposes via a dynamic plugin hook (`Connection_handler_manager::load_connection_handler()`, used by MySQL Enterprise Thread Pool and Percona/MariaDB thread pools).

### Connection Lifecycle Overview

```plantuml
@startuml
participant "Client" as C
participant "Listener Thread\n(Connection_acceptor)" as L
participant "Connection_handler\n_manager" as M
participant "Worker pthread\n(handle_connection)" as W

== 1. Accept & Dispatch ==
C -> L ++ : TCP / AF_UNIX connect
L -> L : poll()/select() -> accept()\nwrap fd in Channel_info
L -> M ++ : process_new_connection(Channel_info)
alt Idle thread parked in thread cache
  M -> W ++ : enqueue Channel_info &\nsignal COND_thread_cache
else Cache empty
  M -> W ++ : mysql_thread_create(handle_connection)
end
deactivate M
deactivate L

== 2. Session Init & Handshake ==
W -> W : init_new_thd() -> bind THD & Vio
W --> C : HandshakeV10 (protocol, auth plugin, salt)
C -> W : HandshakeResponse41 (optional TLS + credentials)
W --> C : OK / Auth result (thd_prepare_connection)

== 3. Command Loop (Same pthread for entire session) ==
loop while thd_connection_alive(thd)
  W -> W : do_command(thd): blocking read\n(timeout = net_wait_timeout, m_server_idle = true)
  C -> W : Classic Packet (COM_QUERY / COM_STMT_*)
  W -> W : get_command() -> dispatch_command()
  W --> C : Resultset / OK / ERR
end

== 4. Teardown & Thread Cache Recycle ==
W -> W : close_connection(thd) -> delete thd
W -> W : block_until_new_connection()\n[park on COND_thread_cache if < thread_cache_size]
deactivate W
@enduml
```

### Core Network & Session Classes

The class diagram below maps those stages directly onto `mysqld`'s C++ implementation:

```plantuml
@startuml
class "Connection_acceptor<Listener>" as Connection_acceptor <<template>> {
  - Listener *m_listener
  + init_connection_acceptor() : bool
  + connection_event_loop() : void
  + close_listener() : void
}

class Mysqld_socket_listener {
  + setup_listener() : bool
  + listen_for_connection_event() : Channel_info*
  + close_listener() : void
}

class Named_pipe_listener {
  + setup_listener() : bool
  + listen_for_connection_event() : Channel_info*
  + close_listener() : void
}

class Shared_mem_listener {
  + setup_listener() : bool
  + listen_for_connection_event() : Channel_info*
  + close_listener() : void
}

Connection_acceptor *-- Mysqld_socket_listener : Listener
Connection_acceptor *-- Named_pipe_listener : Listener\n(_WIN32)
Connection_acceptor *-- Shared_mem_listener : Listener\n(_WIN32)

class Connection_handler_manager {
  - Connection_handler *m_connection_handler
  + {static} connection_count : uint
  + process_new_connection(Channel_info *channel_info) : void
  + load_connection_handler(Connection_handler*) : void
}

class Per_thread_connection_handler {
  - {static} blocked_pthread_count : ulong
  - {static} wake_pthread : ulong
  - {static} waiting_channel_info_list : list<Channel_info*>*
  + add_connection(Channel_info *channel_info) : bool
  - check_idle_thread_and_enqueue_connection(Channel_info*) : bool
  + {static} block_until_new_connection() : Channel_info*
}

abstract class Channel_info {
  + create_thd() : THD*
  + create_and_init_vio() : Vio*
}

class THD {
  - Protocol *m_protocol
  - Protocol_text protocol_text
  - Protocol_binary protocol_binary
  + NET net
  + Diagnostics_area *m_stmt_da
  + System_variables variables
}

abstract class Protocol {
  + {abstract} get_command(COM_DATA *com_data, enum_server_command *cmd) : int
  + {abstract} flush() : bool
}

class Protocol_classic extends Protocol {
  # ulong input_packet_length
  # uchar *input_raw_packet
  + read_packet() : int
  + get_command(COM_DATA*, enum_server_command*) : int
  + parse_packet(COM_DATA*, enum_server_command) : int
  + start_row() : void
  + end_row() : bool
}

class Protocol_text extends Protocol_classic
class Protocol_binary extends Protocol_classic

struct NET {
  + Vio *vio
  + uchar *buff
  + uchar *write_pos
  + ulong max_packet_size
  + uint pkt_nr
  + uint compress_pkt_nr
}

struct Vio {
  + MYSQL_SOCKET mysql_socket
  + enum_vio_type type
  + SSL *ssl_arg
}

Connection_acceptor ..> Connection_handler_manager : process_new_connection
Connection_handler_manager *-- Per_thread_connection_handler
Per_thread_connection_handler ..> Channel_info : enqueues
Channel_info ..> THD : creates
THD *-- Protocol_text
THD *-- Protocol_binary
THD *-- NET
Protocol_classic --> NET
NET *-- Vio
@enduml
```

## 2.1 Creating the Listening Sockets & Accept Loop

Startup calls `network_init()` (`sql/mysqld.cc`), which builds a `Mysqld_socket_listener` with the configured bind addresses, TCP port, optional admin port, and Unix-socket path, then wraps it in `Connection_acceptor<Mysqld_socket_listener>`. Calling `init_connection_acceptor()` forwards to `Mysqld_socket_listener::setup_listener()` (`sql/conn_handler/socket_connection.cc`):

```cpp
static bool network_init(void) {
  // Empty on platforms that have no Unix-domain sockets (HAVE_SYS_UN_H unset).
#ifdef HAVE_SYS_UN_H
  std::string const unix_sock_name(mysqld_unix_port ? mysqld_unix_port : "");
#else
  std::string const unix_sock_name("");
#endif

  // TCP port defaults to 3306 (mysqld_port). unix_sock_name is the AF_UNIX path.
  Mysqld_socket_listener *mysqld_socket_listener = new (std::nothrow)
      Mysqld_socket_listener(bind_addresses_info, mysqld_port,
                             admin_address_info, mysqld_admin_port,
                             admin_address_info.address.empty()
                                 ? false
                                 : listen_admin_interface_in_separate_thread,
                             back_log, mysqld_port_timeout, unix_sock_name);

  // The acceptor owns the listener for the rest of the process lifetime.
  mysqld_socket_acceptor = new (std::nothrow)
      Connection_acceptor<Mysqld_socket_listener>(mysqld_socket_listener);

  // setup_listener(): socket(), bind(), listen() for TCP and, if set, AF_UNIX.
  if (mysqld_socket_acceptor->init_connection_acceptor())
    return true;
  return false;
}
```

`setup_listener()` creates one listening socket per bind address, then the Unix-domain socket when the path is non-empty. Each listening descriptor is pushed onto `m_socket_vector` and registered with `poll()` (or `select()` where `poll` is unavailable):

```cpp
bool Mysqld_socket_listener::setup_listener() {
  // Optional admin TCP port, created before the ordinary listeners.
  if (!m_admin_bind_address.address.empty()) {
    TCP_socket tcp_socket(m_admin_bind_address.address,
                          m_admin_bind_address.network_namespace,
                          m_admin_tcp_port, m_backlog, m_port_timeout);
    MYSQL_SOCKET mysql_socket = tcp_socket.get_listener_socket();
    if (mysql_socket.fd == INVALID_SOCKET) return true;
    m_admin_interface_listen_socket = mysql_socket;
  }

  // One TCP listening socket per --bind-address, on m_tcp_port.
  if (m_tcp_port) {
    for (const auto &bind_address_info : m_bind_addresses) {
      TCP_socket tcp_socket(bind_address_info.address,
                            bind_address_info.network_namespace, m_tcp_port,
                            m_backlog, m_port_timeout);
      MYSQL_SOCKET mysql_socket = tcp_socket.get_listener_socket();
      if (mysql_socket.fd == INVALID_SOCKET) return true;
      m_socket_vector.emplace_back(mysql_socket, Socket_type::TCP_SOCKET,
                                   &bind_address_info.network_namespace,
                                   Socket_interface_type::DEFAULT_INTERFACE);
    }
  }

#if defined(HAVE_SYS_UN_H)
  // Local IPC path. Clients using host "localhost" connect here, not via TCP.
  if (m_unix_sockname != "") {
    Unix_socket unix_socket(&m_unix_sockname, m_backlog);
    MYSQL_SOCKET mysql_socket = unix_socket.get_listener_socket();
    if (mysql_socket.fd == INVALID_SOCKET) return true;
    m_socket_vector.push_back(Listen_socket(mysql_socket, Socket_type::UNIX_SOCKET));
    m_unlink_sockname = true;  // unlink the socket file on shutdown
  }
#endif

  setup_connection_events(m_socket_vector);  // add every fd to poll()/select()
  return false;
}
```

Inside `TCP_socket::create_socket()`, MySQL resolves each bind address (`*` prefers IPv6 `::` when available, otherwise IPv4 `0.0.0.0`), sets `SO_REUSEADDR` on POSIX platforms, binds (retrying up to `--port-open-timeout`), listens with `m_backlog`, and marks the listener non-blocking:

```cpp
// TCP_socket::create_socket(): allocate, bind, listen, and set non-blocking.
MYSQL_SOCKET sock =
    mysql_socket_socket(key_socket_tcpip, cur_ai->ai_family,  // AF_INET or AF_INET6
                        cur_ai->ai_socktype,                  // SOCK_STREAM
                        cur_ai->ai_protocol);

#ifndef _WIN32
// Allow a restart to bind the same port. Not set on Windows: there it would
// let two servers listen on one TCP port.
int option_flag = 1;
mysql_socket_setsockopt(listener_socket, SOL_SOCKET, SO_REUSEADDR,
                        (char *)&option_flag, sizeof(option_flag));
#endif

mysql_socket_bind(listener_socket, a->ai_addr, a->ai_addrlen);
mysql_socket_listen(listener_socket, static_cast<int>(m_backlog));
mysql_sock_set_nonblocking(listener_socket);
```

The Unix-domain listener (`Unix_socket::get_listener_socket()`) uses `AF_UNIX`, unlinks any stale socket file from a prior run, binds to the filesystem pathname (`mysqld_unix_port`), and enters the same `poll()` set as the TCP sockets:

```cpp
MYSQL_SOCKET listener_socket =
    mysql_socket_socket(key_socket_unix, AF_UNIX, SOCK_STREAM, 0);

struct sockaddr_un UNIXaddr;
memset(&UNIXaddr, 0, sizeof(UNIXaddr));
UNIXaddr.sun_family = AF_UNIX;
my_stpcpy(UNIXaddr.sun_path, m_unix_sockname.c_str());
unlink(m_unix_sockname.c_str());  // drop a stale socket file from a previous run

mysql_socket_set_thread_owner(listener_socket);
int option_enable = 1;
mysql_socket_setsockopt(listener_socket, SOL_SOCKET, SO_REUSEADDR,
                        (char *)&option_enable, sizeof(option_enable));
mysql_socket_bind(listener_socket, (struct sockaddr *)&UNIXaddr, sizeof(UNIXaddr));
mysql_socket_listen(listener_socket, (int)m_backlog);
mysql_sock_set_nonblocking(listener_socket);
```

Once startup finishes, the main thread enters `connection_event_loop()`. `listen_for_connection_event()` blocks in `poll()`/`select()`, calls `accept()` on the ready listening socket, and wraps the client descriptor into `Channel_info_tcpip_socket` or `Channel_info_local_socket` before handing it to `Connection_handler_manager::process_new_connection()` (which checks `max_connections`—reserving one extra slot for `SUPER`/admin—and forwards to the active `Connection_handler`):

```cpp
void Connection_acceptor<Listener>::connection_event_loop() {
  Connection_handler_manager *mgr = Connection_handler_manager::get_instance();
  while (!connection_events_loop_aborted()) {
    // Blocks in poll()/select(), then accept()s one ready listening socket.
    Channel_info *channel_info = m_listener->listen_for_connection_event();
    if (channel_info != nullptr)
      mgr->process_new_connection(channel_info);
  }
}
```

On Windows (`_WIN32`), `setup_conn_event_handler_threads()` spawns one listener thread per enabled transport (`Mysqld_socket_listener`, plus `Named_pipe_listener` and `Shared_mem_listener`), each executing the same loop.

## 2.2 Thread Cache Handoff & Dedicated Worker Loop

Under the default `SCHEDULER_ONE_THREAD_PER_CONNECTION` handler (`sql/conn_handler/connection_handler_per_thread.cc`), `Per_thread_connection_handler::add_connection()` first attempts to wake a cached pthread already parked on `COND_thread_cache`. Only when the cache is empty does it spawn a new OS thread running `handle_connection()`:

```cpp
bool Per_thread_connection_handler::add_connection(Channel_info *channel_info) {
  // Fast path: wake an idle pthread already parked in the thread cache
  if (!check_idle_thread_and_enqueue_connection(channel_info)) return false;

  // Slow path: cache is empty; spawn a new OS worker thread
  my_thread_handle id;
  channel_info->set_prior_thr_create_utime();
  int error = mysql_thread_create(key_thread_one_connection, &id,
                                  &connection_attrib, handle_connection,
                                  static_cast<void *>(channel_info));
  if (error) {
    channel_info->send_error_and_close_channel(ER_CANT_CREATE_THREAD, error, true);
    Connection_handler_manager::dec_connection_count();
    return true;
  }
  Global_THD_manager::get_instance()->inc_thread_created();
  return false;
}
```

Inside `handle_connection()`, an outer `for (;;)` loop lets one OS pthread serve multiple *sequential* connections over its lifetime, while the inner `while (thd_connection_alive(thd))` loop pins an active connection to that exact pthread until disconnect:

```cpp
// Session thread started by add_connection(), or woken from the thread cache.
// channel_info carries the fd that accept() returned on the listener thread.
extern "C" void *handle_connection(void *arg) {
  Channel_info *channel_info = static_cast<Channel_info *>(arg);
  my_thread_init();

  for (;;) {
    THD *thd = init_new_thd(channel_info);  // allocates THD, binds stack & thread-locals
    if (thd == nullptr) break;

    thd_manager->add_thd(thd);

    // Emit HandshakeV10, negotiate optional TLS, authenticate via plugin (login_connection)
    if (thd_prepare_connection(thd)) {
      handler_manager->inc_aborted_connects();
    } else {
      // Dedicated loop: stays on this pthread even while idle between commands
      while (thd_connection_alive(thd)) {
        if (do_command(thd)) break;
      }
      end_connection(thd);
    }

    close_connection(thd, 0, false, false);
    thd->release_resources();
    thd_manager->remove_thd(thd);
    Connection_handler_manager::dec_connection_count();
    delete thd;

    if (connection_events_loop_aborted()) break;
    // Recycle pthread into thread cache if blocked_pthread_count < thread_cache_size
    channel_info = Per_thread_connection_handler::block_until_new_connection();
    if (channel_info == nullptr) break;
  }

  my_thread_end();
  return nullptr;
}
```

*(Note: When a dynamic thread-pool plugin is installed, `Connection_handler_manager::load_connection_handler()` swaps `Per_thread_connection_handler` for a `Plugin_connection_handler` that watches idle sockets with `epoll`/`kqueue` and dispatches statements across worker groups.)*

## 2.3 Classic Wire Framing & `do_command()` Dispatch

Every MySQL Classic packet read or written through `NET` (`sql/net_serv.cc`) begins with a **4-byte header** (3-byte little-endian payload length + 1-byte wrapping sequence ID `pkt_nr`), followed by a 1-byte command opcode (`enum_server_command`) and command payload:

```text
 0               1               2               3
 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|            payload_length (24-bit little-endian) | seq_id (8) |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  command (8)  |             payload (variable) ...            |
+---------------------------------------------------------------+
```

* **`payload_length` (3 B, little-endian)**: Byte length of `command + payload` (`0 .. 16,777,215`, i.e., `16 MiB - 1 B`). Payloads `>= 16 MiB - 1 B` are split across consecutive `0xFFFFFF`-byte frames up to `max_allowed_packet` and reassembled into `NET::buff` by `my_net_read()`.
* **`seq_id` (`pkt_nr`, 1 B)**: Incremented on each packet within an exchange and reset to `0` at the start of every new client command via `net_new_transaction()`.
* **`command` (1 B)**: Identifies the client RPC (`COM_QUERY = 0x03`, `COM_STMT_PREPARE = 0x16`, `COM_STMT_EXECUTE = 0x17`, `COM_PING = 0x0e`, `COM_QUIT = 0x01`, etc.).

At the start of each command cycle, `do_command()` (`sql/sql_parse.cc`) resets the previous statement's diagnostics area, sets the socket read timeout to **`net_wait_timeout`** (the idle session timeout), marks `thd->m_server_idle = true`, and blocks inside `Protocol_classic::get_command()` waiting for the next packet. Once a command arrives, it switches the timeout to **`net_read_timeout`** for active I/O and forwards to `dispatch_command()`:

```cpp
// One iteration per client command, on the session thread, after the handshake.
bool do_command(THD *thd) {
  NET *net = thd->get_protocol_classic()->get_net();
  enum enum_server_command command = COM_SLEEP;
  COM_DATA com_data;

  thd->lex->set_current_query_block(nullptr);
  thd->clear_error();
  thd->get_stmt_da()->reset_diagnostics_area();

  // Idle wait: blocks in socket read until next packet, disconnect, or wait_timeout
  my_net_set_read_timeout(net, thd->variables.net_wait_timeout);
  net_new_transaction(net);

  thd->m_server_idle = true;
  int rc = thd->get_protocol()->get_command(&com_data, &command);
  thd->m_server_idle = false;

  if (rc) {
    thd->send_statement_status();
    return (rc < 0);  // rc < 0 closes connection; rc > 0 recovers
  }

  my_net_set_read_timeout(net, thd->variables.net_read_timeout);
  return dispatch_command(thd, &com_data, command);
}

int Protocol_classic::get_command(COM_DATA *com_data,
                                  enum_server_command *cmd) {
  if (const int rc = read_packet()) return rc;  // my_net_read(&m_thd->net)

  if (input_packet_length == 0) {
    input_raw_packet[0] = static_cast<uchar>(COM_SLEEP);
    input_packet_length = 1;
  }
  input_raw_packet[input_packet_length] = '\0';

  *cmd = static_cast<enum_server_command>(input_raw_packet[0]);
  if (*cmd >= COM_END) *cmd = COM_END;

  input_packet_length--;
  input_raw_packet++;
  return parse_packet(com_data, *cmd);  // populates COM_DATA union
}
```

`dispatch_command()` switches on `enum_server_command`:

* **`COM_QUERY`**: Copies `com_data->com_query.query` into `thd->mem_root` via `alloc_query()` and calls `dispatch_sql_command()` for full SQL parsing and execution.
* **`COM_STMT_PREPARE` / `COM_STMT_EXECUTE`**: Routes to `mysqld_stmt_prepare()` (compiling and storing a `Prepared_statement` in `thd->stmt_map`) or `mysqld_stmt_execute()` (binding binary `Item_param` values and executing over `Protocol_binary`).
* **`COM_INIT_DB` / `COM_PING` / `COM_QUIT`**: Handles lightweight administrative commands directly without invoking the SQL parser.

Active worker threads, transport types, and thread-cache hit rates can be inspected directly at runtime:

```sql
SHOW FULL PROCESSLIST;

SELECT THREAD_ID, PROCESSLIST_ID, PROCESSLIST_USER, PROCESSLIST_COMMAND,
       PROCESSLIST_STATE, CONNECTION_TYPE
FROM performance_schema.threads
WHERE TYPE = 'FOREGROUND';

SHOW GLOBAL STATUS LIKE 'Threads_%';
```

---

# 3. Lexical Analysis, Parsing, & Contextualization

Rather than mutating global `LEX` state directly inside Bison grammar actions—which historically coupled syntax rules to execution side effects—MySQL 8.0 divides front-end SQL compilation into two distinct passes:

1. **Bottom-Up Parse-Tree Construction (`parse_sql` $\rightarrow$ `my_sql_parser_parse`)**: Tokenizes the query string via `Lex_input_stream` (simultaneously computing normalized SQL digests) and reduces grammar productions into a side-effect-free AST rooted at **`Parse_tree_root`** (`PT_select_stmt`, `PT_insert`, `PT_update`, `PT_delete`, `PT_table_ddl_stmt_base`) composed of **`Parse_tree_node`** and **`Parse_tree_item`** (`PTI_*`) nodes.
2. **Top-Down Contextualization (`LEX::make_sql_cmd` $\rightarrow$ `Parse_tree_root::make_cmd`)**: Traverses the AST with a **`Parse_context`**, assembling `LEX`'s semantic scaffold—`Query_expression` units, `Query_block` scopes, `Table_ref` lists (with pre-initialized `MDL_request` descriptors), lowered `Item` expression trees, and the target **`Sql_cmd`** instance—without touching catalog caches or storage engines.

## 3.1 Parse-Tree & Statement Context Class Hierarchies

The front-end AST hierarchy separates statement roots (`Parse_tree_root`), structural clauses (`Parse_tree_node`), and expression parse wrappers (`Parse_tree_item`):

```plantuml
@startuml
abstract class Parse_tree_root {
  + {abstract} make_cmd(THD *thd) : Sql_cmd*
}

class PT_select_stmt extends Parse_tree_root {
  - enum_sql_command m_sql_command
  - PT_query_expression_body *m_qe
  - PT_into_destination *m_into
  + make_cmd(THD *thd) : Sql_cmd*
}

class PT_insert extends Parse_tree_root
class PT_update extends Parse_tree_root
class PT_delete extends Parse_tree_root
class PT_explain extends Parse_tree_root

abstract class PT_table_ddl_stmt_base extends Parse_tree_root {
  # Alter_info m_alter_info
}
class PT_create_table_stmt extends PT_table_ddl_stmt_base
class PT_alter_table_stmt extends PT_table_ddl_stmt_base

struct Parse_context {
  + THD *const thd
  + MEM_ROOT *mem_root
  + Query_block *select
  + mem_root_deque<QueryLevel> m_stack
  + finalize_query_expression() : bool
}

abstract class Parse_tree_node {
  - bool contextualized
  + contextualize(Parse_context *pc) : bool
  # {abstract} do_contextualize(Parse_context *pc) : bool
}

abstract class PT_query_expression_body extends Parse_tree_node
class PT_query_expression extends PT_query_expression_body {
  - PT_with_clause *m_with_clause
  - PT_query_expression_body *m_body
  - PT_order *m_order
  - PT_limit_clause *m_limit
}

class PT_query_specification extends PT_query_expression_body {
  - PT_hint_list *opt_hints
  - Query_options options
  - PT_item_list *item_list
  - Mem_root_array_YY<PT_table_reference*> from_clause
  - Item *opt_where_clause
  - PT_group *opt_group_clause
  - Item *opt_having_clause
  - PT_window_list *opt_window_clause
}

class Item extends Parse_tree_node {
  + uint8 m_data_type
  + bool fixed
  + itemize(Parse_context *pc, Item **res) : bool
}

abstract class Parse_tree_item extends Item
class PTI_context extends Parse_tree_item {
  - Item *expr
  - enum_parsing_context m_parsing_place
}
class PTI_where extends PTI_context
class PTI_comp_op extends Parse_tree_item {
  - Item *left
  - chooser_compare_func_creator boolfunc2creator
  - Item *right
}

class Item_ident extends Item {
  + Name_resolution_context *context
  + const char *db_name
  + const char *table_name
  + const char *field_name
}
class Item_field extends Item_ident {
  + Field *field
  + Table_ref *m_table_ref
}

PT_select_stmt *-- PT_query_expression_body : m_qe
PT_query_expression *-- PT_query_expression_body : m_body
PT_query_specification *-- PTI_where : opt_where_clause
PTI_where *-- PTI_comp_op
PTI_comp_op *-- Item : left / right
Parse_tree_node ..> Parse_context : contextualize
@enduml
```

Contextualization populates `LEX` and its recursive `Query_expression` $\leftrightarrow$ `Query_block` containers, binding the resulting `Sql_cmd` to `LEX::m_sql_cmd`:

```plantuml
@startuml
class Query_arena {
  + Item *m_item_list
  + MEM_ROOT *mem_root
}

class Open_tables_state {
  + TABLE *open_tables
  + TABLE *temporary_tables
  + MYSQL_LOCK *lock
}

class THD extends Query_arena, Open_tables_state {
  + MDL_context mdl_context
  + LEX *lex
  + LEX_CSTRING m_query_string
  + Transaction_ctx m_transaction
  + Cost_model_server m_cost_model
  + sql_parser() : bool
}

class Query_tables_list {
  + enum_sql_command sql_command
  + Table_ref *query_tables
  + Table_ref **query_tables_last
}

class LEX extends Query_tables_list {
  + THD *thd
  + Query_expression *unit
  + Query_block *query_block
  + Query_block *all_query_blocks_list
  + Sql_cmd *m_sql_cmd
  + Query_result *result
  + make_sql_cmd(Parse_tree_root *parse_tree) : bool
}

abstract class Query_term {
  + Query_term_set_op *m_parent
  + Query_result *m_setop_query_result
}

class Query_expression {
  + Query_block *master
  + Query_expression *next
  + Query_term *m_query_term
  + Query_result *m_query_result
  + AccessPath *m_root_access_path
  + unique_ptr_destroy_only<RowIterator> m_root_iterator
}

class Query_block extends Query_term {
  + mem_root_deque<Item*> fields
  + Item *m_where_cond
  + Item *m_having_cond
  + SQL_I_List<Table_ref> m_table_list
  + SQL_I_List<ORDER> group_list
  + SQL_I_List<ORDER> order_list
  + List<Window> m_windows
  + Name_resolution_context context
  + JOIN *join
}

abstract class Sql_cmd {
  # Prepared_statement *m_owner
  + {abstract} prepare(THD *thd) : bool
  + {abstract} execute(THD *thd) : bool
}

abstract class Sql_cmd_dml extends Sql_cmd {
  # LEX *lex
  # Query_result *result
  # {abstract} prepare_inner(THD *thd) : bool
  # execute_inner(THD *thd) : bool
}

class Sql_cmd_select extends Sql_cmd_dml

THD *-- LEX
LEX *-- Query_expression : unit
LEX *-- Sql_cmd : m_sql_cmd
Query_expression *-- Query_block : first / slave
Query_block *-- Query_expression : inner subqueries
@enduml
```

## 3.2 Pass 1: Tokenization, Digest Stream, & Bison Reduction (`parse_sql`)

`dispatch_sql_command()` resets `THD` statement flags (`mysql_reset_thd_for_next_command`), initializes `thd->lex` (`lex_start`), runs any pre-parse rewrite plugins, and invokes `parse_sql()`. Inside `parse_sql()`:

1. **Arena Memory Guard**: `thd->mem_root->set_max_capacity(thd->variables.parser_max_mem_size)` enforces an upper bound on parser allocations so deeply nested or oversized SQL text fails deterministically with `ER_CAPACITY_EXCEEDED` instead of exhausting host memory.
2. **Single-Pass Lexing & SQL Digesting (`Lex_input_stream`)**: `parser_state->m_lip.m_digest` attaches `thd->m_digest` directly to the lexer (`MYSQLlex`). As characters are scanned into tokens (resolving character sets, stripping comments, and invoking a secondary hint lexer for `/*+ ... */` optimizer hints), the lexer emits normalized token IDs into `sql_digest_storage`, replacing literal constants with `?` to produce the statement digest hash used by `performance_schema` and post-parse rewrite plugins.
3. **Grammar Reduction (`THD::sql_parser`)**: Calls the reentrant Bison parser (`my_sql_parser_parse`), allocating `Parse_tree_node` objects on `thd->mem_root` and passing the root node to `LEX::make_sql_cmd()` at the top-level grammar rule:

```cpp
void dispatch_sql_command(THD *thd, Parser_state *parser_state, bool is_retry) {
  mysql_reset_thd_for_next_command(thd);
  lex_start(thd);

  if (get_max_digest_length() != 0)
    parser_state->m_input.m_compute_digest = true;

  bool err = parse_sql(thd, parser_state, nullptr);
  if (!err) err = invoke_post_parse_rewrite_plugins(thd, false);

  if (!err && !thd->is_error()) {
    mysql_execute_command(thd, /*first_level=*/true);
  }
}

bool parse_sql(THD *thd, Parser_state *parser_state,
               Object_creation_ctx *creation_ctx) {
  thd->m_parser_state = parser_state;

  // Hook digest listener into Lex_input_stream for single-pass normalization
  if (parser_state->m_input.m_has_digest && thd->m_digest != nullptr &&
      parser_state->m_input.m_compute_digest) {
    parser_state->m_lip.m_digest = thd->m_digest;
  }

  // Cap parser MEM_ROOT allocations and isolate parser Diagnostics_area
  Parser_oom_handler poomh;
  Diagnostics_area *parser_da = thd->get_parser_da();
  thd->mem_root->set_max_capacity(thd->variables.parser_max_mem_size);
  thd->mem_root->set_error_for_capacity_exceeded(true);
  thd->push_internal_handler(&poomh);
  thd->push_diagnostics_area(parser_da, false);

  // Invokes my_sql_parser_parse() -> LEX::make_sql_cmd(root)
  const bool mysql_parse_status = thd->sql_parser();

  thd->pop_diagnostics_area();
  thd->pop_internal_handler();
  thd->mem_root->set_max_capacity(0);
  thd->m_parser_state = nullptr;
  return mysql_parse_status || thd->is_error();
}
```

## 3.3 Pass 2: AST Contextualization (`make_sql_cmd` & `make_cmd`)

At the end of grammar reduction, `LEX::make_sql_cmd()` invokes `parse_tree->make_cmd(thd)`. Each `Parse_tree_node::contextualize(Parse_context *pc)` checks its `contextualized` guard and delegates to `do_contextualize(pc)`:

```cpp
bool LEX::make_sql_cmd(Parse_tree_root *parse_tree) {
  if (!will_contextualize) return false;

  m_sql_cmd = parse_tree->make_cmd(thd);
  return (m_sql_cmd == nullptr);
}

Sql_cmd *PT_select_stmt::make_cmd(THD *thd) {
  Parse_context pc(thd, thd->lex->current_query_block());
  thd->lex->sql_command = m_sql_command;

  // Recursively contextualize WITH, UNION/INTERSECT/EXCEPT, and Query_blocks
  if (m_qe->contextualize(&pc)) return nullptr;
  if (contextualize_safe(&pc, m_into)) return nullptr;
  if (pc.finalize_query_expression()) return nullptr;

  if (thd->lex->sql_command == SQLCOM_SELECT)
    return new (thd->mem_root) Sql_cmd_select(thd->lex->result);
  else
    return new (thd->mem_root) Sql_cmd_do(nullptr);
}
```

During `m_qe->contextualize(&pc)` (`PT_query_specification::do_contextualize`):

* **Scope Construction (`Query_expression` & `Query_block`)**: Single `SELECT` blocks populate a `Query_block`; set operations (`UNION`, `INTERSECT`, `EXCEPT`) construct a `Query_term_set_op` tree under `Query_expression::m_query_term`, while subqueries in `SELECT`, `FROM` (derived tables), or `WHERE` allocate nested `Query_expression` units linked beneath their parent `Query_block`.
* **Table List & `MDL_request` Pre-Initialization**: Each `PT_table_reference` appends a `Table_ref` to both the local `Query_block::m_table_list` and the statement-wide `LEX::query_tables` chain, initializing `Table_ref::mdl_request` (`MDL_SHARED_READ` for `SELECT`, `MDL_SHARED_WRITE` for modifying DML) so every metadata lock needed by the query is known before catalog access begins.
* **Expression Lowering (`Item::itemize`)**: `Parse_tree_item` nodes (`PTI_where`, `PTI_comp_op`, `PTI_function_call_*`) rewrite themselves in place into concrete runtime `Item` nodes (`Item_func_eq`, `Item_ident`, `Item_sum_*`) tagged with the active `Name_resolution_context` (`CTX_SELECT_LIST`, `CTX_WHERE`, `CTX_GROUP_BY`).

---

# 4. Table Opening, Metadata Locking, & Semantic Resolution

When `mysql_execute_command()` dispatches `Sql_cmd_dml::execute(thd)`, an ordinary `COM_QUERY` statement (`!is_prepared()`) enters **`Sql_cmd_dml::prepare(thd)`**. Preparation bridges syntax and storage in two sub-phases:

1. **Table Opening & Schema Stabilization (`open_tables_for_query`)**: Acquires Metadata Locks (`MDL_context`) on every `Table_ref`, binds thread-private `TABLE` instances from the sharded `Table_cache` (loading `TABLE_SHARE` definitions from the transactional InnoDB Data Dictionary `mysql.ibd` on cache misses), and expands views recursively.
2. **Semantic Resolution (`Query_block::prepare`)**: Merges eligible views and derived tables, expands `*` wildcards, binds `Item_ident` nodes to physical `Field *` descriptors via `Item::fix_fields()`, populates `TABLE::read_set` column bitmaps, enforces `ONLY_FULL_GROUP_BY` and column ACLs, and simplifies null-rejecting outer joins.

```plantuml
@startuml
class THD {
  + MDL_context mdl_context
  + TABLE *open_tables
  + MYSQL_LOCK *lock
}

class MDL_context {
  - MDL_ticket_store m_ticket_store
  + acquire_lock(MDL_request*, Timeout_type) : bool
  + release_statement_locks() : void
}

class MDL_request {
  + MDL_key key
  + enum_mdl_type type
  + enum_mdl_duration duration
  + MDL_ticket *ticket
}

class Table_cache_manager {
  - Table_cache m_table_cache[MAX_TABLE_CACHES]
  + get_cache(THD *thd) : Table_cache*
}

class Table_cache {
  - mysql_mutex_t m_lock
  - unordered_map<string, Table_cache_element*> m_cache
  - TABLE *m_unused_tables
  + get_table(THD*, const char*, size_t, bool, TABLE_SHARE**) : TABLE*
}

class Table_cache_element {
  + TABLE_SHARE *share
  + TABLE_list used_tables
  + TABLE_list free_tables_slim
  + TABLE_list free_tables_full_triggers
}

class Table_ref {
  + const char *db
  + const char *table_name
  + TABLE *table
  + MDL_request mdl_request
  + Query_expression *m_derived_query_expression
}

struct TABLE {
  + THD *in_use
  + TABLE_SHARE *s
  + handler *file
  + Field **field
  + uchar *record[2]
  + MY_BITMAP *read_set
  + MY_BITMAP *write_set
  + KEY *key_info
  + reginfo_t reginfo
}

struct TABLE_SHARE {
  + LEX_CSTRING table_cache_key
  + ulong version
  + uint fields
  + Field **field
  + KEY *key_info
}

class KEY {
  + uint user_defined_key_parts
  + KEY_PART_INFO *key_part
  + ha_key_alg algorithm
}

class KEY_PART_INFO {
  + Field *field
  + uint offset
  + uint16 length
}

abstract class Field {
  + TABLE *table
  + uchar *ptr
  + const char *field_name
  + Key_map part_of_key
}

abstract class handler {
  + TABLE *table
  + TABLE_SHARE *table_share
  + handlerton *ht
}

THD *-- MDL_context
THD o-- TABLE : open_tables
Table_ref *-- MDL_request
Table_ref o-- TABLE : table
TABLE --> TABLE_SHARE : s
TABLE *-- handler : file
TABLE *-- Field : field[]
TABLE *-- KEY : key_info[]
KEY *-- KEY_PART_INFO
Table_cache_manager *-- Table_cache
Table_cache *-- Table_cache_element
Table_cache_element o-- TABLE : used / free
Table_cache_element --> TABLE_SHARE
@enduml
```

## 4.1 `Sql_cmd_dml::prepare()`, MDL Acquisition, & Sharded `Table_cache`

`Sql_cmd_dml::prepare()` performs a coarse privilege check (`precheck()`), opens all referenced tables (`open_tables_for_query()`), and delegates query-block resolution to `prepare_inner()` (`Sql_cmd_select::prepare_inner()`):

```cpp
bool Sql_cmd_dml::prepare(THD *thd) {
  lex = thd->lex;
  result = lex->result;

  // 1. Coarse table-level ACL precheck
  if (precheck(thd)) goto err;

  // 2. Acquire MDL tickets, open TABLE instances, and expand views
  if (open_tables_for_query(
          thd, lex->query_tables,
          needs_explicit_preparation() ? MYSQL_OPEN_FORCE_SHARED_MDL : 0))
    goto err;

  lex->set_using_hypergraph_optimizer(
      thd->optimizer_switch_flag(OPTIMIZER_SWITCH_HYPERGRAPH_OPTIMIZER));

  // 3. Resolve tables, wildcards, expressions, and static rewrites
  {
    const Prepare_error_tracker tracker(thd);
    const Prepared_stmt_arena_holder ps_arena_holder(thd);
    if (prepare_inner(thd)) goto err;
    set_prepared();
  }
  return false;

err:
  if (result != nullptr) result->cleanup();
  lex->cleanup(false);
  return true;
}

bool Sql_cmd_select::prepare_inner(THD *thd) {
  if (result == nullptr) {
    result = new (thd->mem_root) Query_result_send();
    if (result == nullptr) return true;
  }

  Query_expression *const unit = lex->unit;
  if (unit->is_simple()) {
    Query_block *const select = unit->first_query_block();
    select->context.resolve_in_select_list = true;
    select->set_query_result(result);
    unit->set_query_result(result);
    if (select->prepare(thd, nullptr)) return true;
    unit->set_prepared();
  } else {
    // UNION / INTERSECT / EXCEPT across multiple query blocks
    if (unit->prepare(thd, result, nullptr, SELECT_NO_UNLOCK, 0)) return true;
  }
  return false;
}
```

Inside `open_tables_for_query()` $\rightarrow$ `open_tables()` $\rightarrow$ `open_table()`:

1. **Metadata Locking (`MDL_context::acquire_lock`)**: Submits `table_ref->mdl_request`. `SELECT` acquires `MDL_SHARED_READ`, modifying DML acquires `MDL_SHARED_WRITE`, and DDL (`ALTER TABLE`, `DROP TABLE`) requires `MDL_EXCLUSIVE`. Compatible shared modes allow concurrent readers and writers to execute in parallel while blocking concurrent schema changes; transactional MDL tickets use `MDL_TRANSACTION` duration and remain held until transaction commit or rollback (see [MySQL Metadata Internals](/post/data/db/mysql/metadata/)).
2. **`TABLE_SHARE` vs. `TABLE` & Lock-Sharded `Table_cache`**:
   * **`TABLE_SHARE`** holds immutable cross-session schema metadata loaded once from `dd::Table` in `mysql.ibd` and shared across all threads.
   * **`TABLE`** holds thread-private mutable state (`in_use = thd`, `record[0]`/`record[1]` row buffers, `read_set`/`write_set` bitmaps, `Field **` pointers into `record[0]`, and a dedicated `handler *file` cursor).
   To prevent global `LOCK_open` contention on multi-core servers, `table_cache_manager.get_cache(thd)` hashes `thd->thread_id() % table_cache_instances` into one of up to 64 independent `Table_cache` shards. On a cache hit, `Table_cache::get_table()` pops a free `TABLE` under the local shard's `m_lock`—preferring slim instances without loaded triggers for read-only `SELECT`s (`free_tables_slim`) and trigger-loaded instances for writes (`free_tables_full_triggers`):

```cpp
Table_cache *Table_cache_manager::get_cache(THD *thd) {
  return &m_table_cache[thd->thread_id() % table_cache_instances];
}

TABLE *Table_cache::get_table(THD *thd, const char *key, size_t key_length,
                              bool is_update, TABLE_SHARE **share) {
  assert_owner();  // Holds only this shard's m_lock (not global LOCK_open)
  *share = nullptr;

  const auto el_it = m_cache.find(std::string(key, key_length));
  if (el_it == m_cache.end()) return nullptr;
  Table_cache_element *el = el_it->second.get();
  *share = el->share;

  TABLE *table = !is_update ? el->free_tables_slim.pop_front()
                            : el->free_tables_full_triggers.pop_front();
  if (!table) {
    table = !is_update ? el->free_tables_full_triggers.pop_front()
                       : el->free_tables_slim.pop_front();
  }

  if (table) {
    unlink_unused_table(table);
    table->in_use = thd;
    el->used_tables.push_front(table);
  }
  return table;
}
```

On a cache miss (`table == nullptr`), `open_table()` acquires `TABLE_SHARE` (`get_table_share()` consulting `dd::cache::Dictionary_client` against `mysql.ibd`) and calls `open_table_from_share()` to instantiate a new `TABLE` and `ha_innobase` handler. If the catalog object is a `VIEW`, `open_table()` parses the view definition and splices its underlying `Table_ref`s into `lex->query_tables`, repeating the loop until all base tables are open.

## 4.2 Identifier Binding, Type Checking, & Join Simplification (`Query_block::prepare`)

Once every leaf `Table_ref` owns an open `TABLE`, `Query_block::prepare()` resolves the block in deterministic clause order:

```cpp
bool Query_block::prepare(THD *thd, mem_root_deque<Item *> *insert_field_list) {
  // 1. Bind leaf Table_refs and merge/prepare derived tables, views, and CTEs
  if (setup_tables(thd, get_table_list(), false)) return true;
  if ((derived_table_count || table_func_count) &&
      resolve_placeholder_tables(thd, true))
    return true;

  // 2. Expand SELECT * / t.* wildcards from TABLE::field[]
  if (with_wild && setup_wild(thd)) return true;
  if (setup_base_ref_items(thd)) return true;

  // 3. Resolve SELECT projection expressions (Item::fix_fields)
  if (setup_fields(thd, thd->want_privilege, /*allow_sum_func=*/true,
                   /*split_sum_funcs=*/true, /*column_update=*/false,
                   insert_field_list, &fields, base_ref_items))
    return true;

  // 4. Resolve JOIN ON and WHERE predicates (disallowing local aggregates)
  if (setup_conds(thd)) return true;

  // 5. Resolve GROUP BY, HAVING, WINDOW specifications, and ORDER BY
  if (setup_group(thd)) return true;
  if (m_having_cond && m_having_cond->fix_fields(thd, &m_having_cond))
    return true;
  if (m_windows.elements != 0 &&
      Window::setup_windows1(thd, this, base_ref_items, get_table_list(),
                             &fields, &m_windows))
    return true;
  if (setup_order(thd, base_ref_items, get_table_list(), &fields)) return true;

  // 6. Convert outer joins to inner joins where WHERE/ON rejects NULLs
  if (simplify_joins(thd, &m_table_nest, false, false, &m_where_cond))
    return true;

  return false;
}
```

Three mechanisms inside `Query_block::prepare()` directly shape downstream optimization and execution:

* **Derived Table Merging (`resolve_placeholder_tables` $\rightarrow$ `merge_derived`)**: Views and `FROM (SELECT ...)` derived tables lacking `GROUP BY`, `DISTINCT`, aggregates, window functions, or `LIMIT` are flattened into the outer `Query_block`—eliminating temporary-table materialization and allowing inner tables to participate freely in outer join reordering.
* **Column Binding & `TABLE::read_set` Population (`Item::fix_fields`)**: `Item_ident::fix_fields()` searches `Name_resolution_context` scopes (local `FROM` tables, then enclosing query blocks for correlated outer references), replaces itself with `Item_field` pointing to `TABLE::field[i]`, checks column-level `SELECT_ACL`, propagates SQL data type/collation/nullability, and sets bit $i$ in **`TABLE::read_set`**. Accurate `read_set` bitmaps let InnoDB skip decoding unused columns and let the optimizer detect **Covering Index** (`index-only`) scans when `read_set` is covered by `KEY` columns.
* **Null-Rejecting Outer-Join Simplification (`simplify_joins`)**: If a `WHERE` or parent `ON` condition evaluates to `FALSE` or `UNKNOWN` whenever an inner table's columns are `NULL`-extended (e.g., `FROM t1 LEFT JOIN t2 ON t1.id = t2.id WHERE t2.amount > 0`), `simplify_joins()` rewrites the `LEFT JOIN` into an inner join before cost optimization begins.

> **Server-Side Prepared Statements (`COM_STMT_PREPARE` vs. `COM_STMT_EXECUTE`)**: During `COM_STMT_PREPARE`, `Sql_cmd_dml::prepare()` runs once inside the `Prepared_statement`'s dedicated `MEM_ROOT` (`Prepared_stmt_arena_holder`) and marks `is_prepared() = true`. Subsequent `COM_STMT_EXECUTE` calls bypass lexing, parsing, and `Query_block::prepare()`—executing `open_tables_for_query()`, rebinding `Item_field` pointers to the newly acquired `TABLE` instances (`restore_cmd_properties()`), substituting `Item_param` values, and jumping directly to `lock_tables()`.

---

# 5. Server & Storage Engine Locking

Once `prepare()` completes inside `Sql_cmd_dml::execute()`, MySQL calls **`lock_tables()`** ($\rightarrow$ `mysql_lock_tables()`) **before** entering `execute_inner()` (`JOIN::optimize()`). Executing `lock_tables()` at this exact boundary ensures static view resolution has already pruned unneeded tables, while guaranteeing an active storage-engine transaction exists before the optimizer queries live index statistics or reads constant tables.

```plantuml
@startuml
class THD {
  + MDL_context mdl_context
  + MYSQL_LOCK *lock
  + Transaction_ctx m_transaction
}

struct MYSQL_LOCK {
  + TABLE **table
  + uint table_count
  + uint lock_count
  + THR_LOCK_DATA **locks
}

struct THR_LOCK_DATA {
  + THR_LOCK_INFO *owner
  + THR_LOCK *lock
  + thr_lock_type type
}

class Transaction_ctx {
  - THD_TRANS m_scope_info[2]
  - XID_STATE m_xid_state
  + register_ha(enum_trx_scope, Ha_trx_info*, handlerton*) : void
}

struct THD_TRANS {
  + Ha_trx_info *m_ha_list
  + int m_rw_ha_count
  + bool m_no_2pc
}

class Ha_trx_info {
  - Ha_trx_info *m_next
  - handlerton *m_ht
  - uint m_flags
}

struct TABLE {
  + handler *file
  + reginfo_t reginfo
}

abstract class handler {
  + {abstract} lock_count() : uint
  + {abstract} store_lock(THD*, THR_LOCK_DATA**, thr_lock_type) : THR_LOCK_DATA**
  + ha_external_lock(THD *thd, int lock_type) : int
}

class ha_innobase extends handler {
  - row_prebuilt_t *m_prebuilt
  + lock_count() : uint
  + store_lock(THD*, THR_LOCK_DATA**, thr_lock_type) : THR_LOCK_DATA**
  + external_lock(THD *thd, int lock_type) : int
}

struct row_prebuilt_t {
  + trx_t *trx
  + dict_table_t *table
  + lock_mode select_lock_type
  + select_mode_t select_mode
}

struct trx_t {
  + trx_id_t id
  + trx_state_t state
  + ReadView *read_view
  + ulint n_mysql_tables_in_use
}

THD *-- MYSQL_LOCK : lock
THD *-- Transaction_ctx : m_transaction
MYSQL_LOCK o-- TABLE : table[]
MYSQL_LOCK o-- THR_LOCK_DATA : locks[]
Transaction_ctx *-- THD_TRANS : STMT / SESSION
THD_TRANS o-- Ha_trx_info : m_ha_list
TABLE *-- handler : file
ha_innobase *-- row_prebuilt_t
row_prebuilt_t --> trx_t
@enduml
```

## 5.1 `mysql_lock_tables()`, `store_lock()`, & `external_lock()`

In `Sql_cmd_dml::execute()`, `lock_tables()` invokes `mysql_lock_tables(thd, tables, count, flags)`, which coordinates server-layer `THR_LOCK` descriptors and storage-engine transaction hooks in three steps:

```cpp
bool Sql_cmd_dml::execute(THD *thd) {
  lex = thd->lex;
  if (!is_prepared()) {
    if (prepare(thd)) goto err;
  } else {
    if (open_tables_for_query(thd, lex->query_tables, 0)) goto err;
    if (restore_cmd_properties(thd)) goto err;
  }

  // Acquire engine transaction context and server locks before optimization
  if (!is_empty_query()) {
    if (lock_tables(thd, lex->query_tables, lex->table_count, 0)) goto err;
  }

  if (execute_inner(thd)) goto err;
  lex->cleanup(false);
  return false;
  // ...
}

MYSQL_LOCK *mysql_lock_tables(THD *thd, TABLE **tables, size_t count,
                              uint flags) {
  // 1. Allocate MYSQL_LOCK and pass SQL lock intent via handler::store_lock()
  MYSQL_LOCK *sql_lock = get_lock_data(thd, tables, count, GET_LOCK_STORE_LOCKS);
  if (!sql_lock) return nullptr;

  // 2. Notify storage engines via handler::ha_external_lock(F_RDLCK / F_WRLCK)
  if (sql_lock->table_count &&
      lock_external(thd, sql_lock->table, sql_lock->table_count)) {
    reset_lock_data_and_free(&sql_lock);
    return nullptr;
  }

  // 3. Acquire server-level THR_LOCKs (zero entries when all tables are InnoDB)
  memcpy(sql_lock->locks + sql_lock->lock_count, sql_lock->locks,
         sql_lock->lock_count * sizeof(*sql_lock->locks));
  int rc = thr_lock_errno_to_mysql[static_cast<int>(thr_multi_lock(
      sql_lock->locks + sql_lock->lock_count, sql_lock->lock_count,
      &thd->lock_info, thd->variables.lock_wait_timeout))];
  if (rc) {
    unlock_external(thd, sql_lock->table, sql_lock->table_count);
    reset_lock_data_and_free(&sql_lock);
  }
  return sql_lock;
}
```

How InnoDB implements `lock_count()`, `store_lock()`, and `external_lock()` explains why server-level table locking does **not** bottleneck concurrent InnoDB queries:

```cpp
// InnoDB contributes zero THR_LOCK_DATA slots to MYSQL_LOCK::locks!
uint ha_innobase::lock_count(void) const { return 0; }

THR_LOCK_DATA **ha_innobase::store_lock(THD *thd, THR_LOCK_DATA **to,
                                        thr_lock_type lock_type) {
  trx_t *trx = check_trx_exists(thd);

  if (lock_type != TL_IGNORE && trx->n_mysql_tables_in_use == 0) {
    trx->isolation_level =
        innobase_trx_map_isolation_level(thd_get_trx_isolation(thd));
    // Under READ COMMITTED / READ UNCOMMITTED, close prior statement's ReadView
    if (trx->isolation_level <= TRX_ISO_READ_COMMITTED &&
        MVCC::is_view_active(trx->read_view)) {
      mutex_enter(&trx_sys->mutex);
      trx_sys->mvcc->view_close(trx->read_view, true);
      mutex_exit(&trx_sys->mutex);
    }
  }

  // Translate SQL lock_type into InnoDB row-level read mode on m_prebuilt
  if (lock_type == TL_READ_WITH_SHARED_LOCKS || lock_type == TL_READ_NO_INSERT ||
      (lock_type != TL_IGNORE && thd_sql_command(thd) != SQLCOM_SELECT)) {
    m_prebuilt->select_lock_type = LOCK_S;
  } else if (lock_type != TL_IGNORE) {
    m_prebuilt->select_lock_type = LOCK_NONE;  // Consistent MVCC read
  }

  // Configure NOWAIT / SKIP LOCKED modifiers if present
  // Returns `to` unchanged because lock_count() == 0
  return to;
}

int ha_innobase::external_lock(THD *thd, int lock_type) {
  update_thd(thd);
  trx_t *trx = m_prebuilt->trx;
  m_prebuilt->sql_stat_start = true;

  if (lock_type == F_WRLCK) {
    // Strengthen SELECT ... FOR UPDATE and DML writes to exclusive row locks
    m_prebuilt->select_lock_type = LOCK_X;
  }

  if (lock_type != F_UNLCK) {
    // Register innobase_hton in THD::m_transaction (STMT, and SESSION if active)
    innobase_register_trx(ht, thd, trx);
    trx->n_mysql_tables_in_use++;
    TrxInInnoDB::begin_stmt(trx);
    return 0;
  }
  // F_UNLCK path runs during close_thread_tables() ...
  return 0;
}
```

1. **Zero Server-Level `THR_LOCK` Contention (`lock_count() == 0`)**: Because `ha_innobase::lock_count()` returns `0`, `get_lock_data()` allocates zero `THR_LOCK_DATA` entries for InnoDB tables (`sql_lock->lock_count == 0` on pure InnoDB queries). `thr_multi_lock()` is only exercised by legacy/non-transactional engines (`MyISAM`, `MEMORY`).
2. **Intent Translation in `store_lock()`**: Even though no `THR_LOCK_DATA` is stored, `get_lock_data()` still calls `ha_innobase::store_lock()` to inform InnoDB of the SQL statement's lock intent: mapping ordinary `SELECT` (`TL_READ`) to `LOCK_NONE` (non-locking MVCC snapshot read), `SELECT ... FOR SHARE` (`TL_READ_WITH_SHARED_LOCKS`) to `LOCK_S`, and refreshing per-statement isolation under `READ COMMITTED` by closing the previous statement's `ReadView`.
3. **Transaction Registration in `external_lock()`**: `lock_external()` passes `F_RDLCK` or `F_WRLCK` to `ha_innobase::external_lock()`. Write operations (`F_WRLCK`, including `SELECT ... FOR UPDATE` and modifying DML) upgrade `m_prebuilt->select_lock_type` to `LOCK_X`, `innobase_register_trx()` links InnoDB's `Ha_trx_info` into `thd->m_transaction` (`Transaction_ctx::STMT`, plus `Transaction_ctx::SESSION` when `autocommit = 0` or `BEGIN` is active), and `TrxInInnoDB::begin_stmt(trx)` opens the engine statement context.

## 5.2 Summary of MySQL's Three Lock Subsystems

| Lock Subsystem | Granularity | Owner & Data Structure | Acquisition / Release Boundary | Primary Guarantee |
| :--- | :--- | :--- | :--- | :--- |
| **Metadata Lock (`MDL`)** | Schema, Table, Tablespace, Commit | SQL Layer (`THD::mdl_context` / `MDL_map`) | Acquired in `open_tables()`; transactional table locks held until session commit/rollback | Prevents concurrent DDL (`ALTER` / `DROP` / `RENAME`) from mutating table definitions beneath active queries or open transactions. |
| **Server Table Lock (`THR_LOCK`)** | Whole Table | SQL Layer (`MYSQL_LOCK` / `thr_multi_lock`) | Acquired in `mysql_lock_tables()`; released in `close_thread_tables()` | Serializes whole-table readers and writers for non-transactional engines (`MyISAM`, `MEMORY`); bypassed (`lock_count() == 0`) by InnoDB. |
| **Engine Intention & Row Locks + MVCC** | Table (`IS`/`IX`) & B+Tree Record / Gap | Storage Engine (`lock_sys_t` & `MVCC` in InnoDB) | Acquired lazily during index/table scans and writes; held until `trx_commit` | Non-locking `SELECT` reads lock-free via `ReadView` snapshots; locking reads and DML acquire `LOCK_REC_NOT_GAP`, `LOCK_GAP`, `LOCK_ORDINARY` (next-key), or `LOCK_INSERT_INTENTION` (see [MySQL DML Internals](/post/data/db/mysql/dml/)). |

---

# 6. Logical & Physical Query Optimization

After `lock_tables()` returns, `Sql_cmd_dml::execute_inner()` calls `Query_expression::optimize()`, which instantiates a **`JOIN`** optimizer controller for each `Query_block` and runs **`JOIN::optimize()`**. Regardless of whether the session selects the **Traditional Left-Deep Optimizer** (`Optimize_table_order`) or the **Hypergraph Join Optimizer** (`FindBestQueryPlan`), the output of optimization is a unified tree of **`AccessPath`** structs allocated on `thd->mem_root`.

```plantuml
@startuml
class Query_expression {
  + AccessPath *m_root_access_path
  + optimize(THD*, TABLE*, bool finalize_access_paths) : bool
}

class Query_block {
  + JOIN *join
  + mem_root_deque<Table_ref*> sj_nests
}

class JOIN {
  + Query_block *const query_block
  + THD *const thd
  + JOIN_TAB *join_tab
  + QEP_TAB *qep_tab
  + Prealloced_array<Key_use, 20> keyuse_array
  + AccessPath *m_root_access_path
  + double best_read
  + ha_rows best_rowcount
  + optimize(bool finalize_access_paths) : bool
  + make_join_plan() : bool
}

class Optimize_table_order {
  - THD *const thd
  - JOIN *const join
  - uint search_depth
  - uint prune_level
  + choose_table_order() : bool
}

struct JoinHypergraph {
  + Hypergraph graph
  + Prealloced_array<Node, 8> nodes
  + Prealloced_array<Predicate, 16> predicates
}

class Cost_model_server {
  + row_evaluate_cost(double rows) : double
  + key_compare_cost(double keys) : double
  + disk_seek_base_cost() : double
}

class Cost_model_table {
  + page_read_cost(double pages) : double
  + io_block_read_cost(double blocks) : double
  + memory_block_read_cost(double blocks) : double
}

struct AccessPath {
  + Type type
  + double cost
  + double init_cost
  + double num_output_rows()
  --
  Physical Operator Variants (Type):
  TABLE_SCAN / INDEX_SCAN / REF / EQ_REF
  INDEX_RANGE_SCAN / INDEX_SKIP_SCAN
  FILTER / SORT / AGGREGATE / TEMPTABLE_AGGREGATE
  WINDOW / NESTED_LOOP_JOIN / HASH_JOIN / BKA_JOIN
  MATERIALIZE / LIMIT_OFFSET / ZERO_ROWS
}

Query_expression *-- Query_block
Query_block *-- JOIN
JOIN ..> Optimize_table_order : traditional path
JOIN ..> JoinHypergraph : hypergraph path
JOIN --> Cost_model_server
Cost_model_server *-- Cost_model_table
JOIN *-- AccessPath : m_root_access_path
Query_expression *-- AccessPath : m_root_access_path
AccessPath o-- AccessPath : child / outer / inner
@enduml
```

## 6.1 Logical Rewrites, Range Analysis, & Traditional Left-Deep Planning

`Sql_cmd_dml::execute_inner()` orchestrates optimization, iterator compilation, and execution across three calls on `lex->unit`:

```cpp
bool Sql_cmd_dml::execute_inner(THD *thd) {
  Query_expression *unit = lex->unit;

  // 1. Optimize every Query_block and construct physical AccessPath tree
  if (unit->optimize(thd, /*materialize_destination=*/nullptr,
                     /*finalize_access_paths=*/true))
    return true;

  if (optimize_secondary_engine(thd)) return true;

  // 2. Compile AccessPath tree into Volcano RowIterator pipeline
  if (unit->create_iterators(thd)) return true;

  // 3. Render EXPLAIN plan or pull rows through ExecuteIteratorQuery()
  if (lex->is_explain()) return explain_query(thd, thd, unit);
  return unit->execute(thd);
}
```

Inside `JOIN::optimize()` and `JOIN::make_join_plan()`, the traditional optimizer transforms predicates, gathers access paths, and searches join orders sequentially:

```cpp
bool JOIN::optimize(bool finalize_access_paths) {
  set_optimized();
  tables_list = query_block->leaf_tables;

  // 1. Optimize materialized derived tables and views first
  for (Table_ref *tl = query_block->leaf_tables; tl; tl = tl->next_leaf) {
    if (tl->is_view_or_derived() && tl->optimize_derived(thd)) return true;
  }

  // 2. Normalize predicates: equality propagation (Item_multi_eq) + constant folding
  if (optimize_cond(thd, &where_cond, &cond_equal, query_block->m_table_nest,
                    &where_value))
    return true;
  if (where_value == Item::COND_FALSE) {
    zero_result_cause = "Impossible WHERE";
    create_root_access_path_for_join();  // Emits AccessPath::ZERO_ROWS
    return false;
  }

  // 3. Dynamic partition pruning against normalized predicates
  if (prune_table_partitions()) return true;

  // 4. Branch to Hypergraph optimizer if enabled; otherwise build left-deep plan
  if (thd->lex->using_hypergraph_optimizer()) {
    m_root_access_path = FindBestQueryPlan(thd, query_block);
    return (m_root_access_path == nullptr);
  }

  if (make_join_plan()) return true;

  // 5. Plan post-join GROUP BY, DISTINCT, WINDOW, ORDER BY, and lower QEP_TAB[]
  //    into AccessPath nodes via create_access_paths()
  create_access_paths();
  return false;
}

bool JOIN::make_join_plan() {
  if (init_planner_arrays()) return true;
  if (propagate_dependencies()) return true;

  // Extract sargable equality predicates into Key_use[] for REF / EQ_REF lookups
  if (where_cond || query_block->outer_join) {
    if (update_ref_and_keys(thd, &keyuse_array, join_tab, tables, where_cond,
                            ~query_block->outer_join, query_block, &sargables))
      return true;
  }

  // Pull out trivial correlated/uncorrelated semijoin tables
  if (!query_block->sj_nests.empty() && pull_out_semijoin_tables(this))
    return true;

  // Lookup PRIMARY/UNIQUE constant-key tables immediately during optimization!
  if (!(query_block->active_options() & OPTION_NO_CONST_TABLES)) {
    if (extract_const_tables()) return true;
  }

  // Fetch engine stats (handler::info) & run Range Optimizer (test_quick_select)
  if (estimate_rowcount()) return true;

  // Configure semijoin strategies (Materialize / FirstMatch / LooseScan / Weedout)
  if (!query_block->sj_nests.empty()) {
    set_semijoin_embedding();
    query_block->update_semijoin_strategies(thd);
  }

  // Greedy + bounded DFS join-order search under Cost_model_server
  if (Optimize_table_order(thd, this, nullptr).choose_table_order())
    return true;

  return get_best_combination();
}
```

Key mechanisms within this flow:

1. **Equality Propagation & Constant Folding (`optimize_cond`)**: `build_equal_items()` groups transitively equal columns and literals into **`Item_multi_eq`** equivalence sets (inferring `o.cust_id = 42` from `o.cust_id = c.id AND c.id = 42`), pushing selective constants to every joined table. `fold_condition()` evaluates deterministic constant expressions and out-of-range type comparisons at compile time, emitting `AccessPath::ZERO_ROWS` immediately if `WHERE` collapses to `COND_FALSE`.
2. **Const-Table Extraction (`extract_const_tables` $\rightarrow$ `join_read_const_table`)**: In the traditional optimizer, tables filtered by literal constants on a `PRIMARY KEY` or non-null `UNIQUE` key are looked up in InnoDB **during `make_join_plan()`**, populating `table->record[0]` so their column values act as known constants during downstream range analysis of remaining tables.
3. **Range Analysis & Buffer-Pool-Aware Costing (`estimate_rowcount` $\rightarrow$ `test_quick_select`)**: Builds `SEL_TREE` interval graphs for range predicates (`<`, `>`, `BETWEEN`, `IN`, prefix `LIKE`). For narrow equality lists ($< \text{eq\_range\_index\_dive\_limit}$), InnoDB performs live **B+Tree index dives** (`records_in_range()`) to count matching entries accurately; wider predicates fall back to index cardinality stats or column **histograms** (`mysql.column_statistics`). Page read cost in `Cost_model_table::page_read_cost()` weights `memory_block_read_cost` ($0.25$) and `io_block_read_cost` ($1.0$) by InnoDB's `table_in_memory_estimate()`.
4. **Semijoin & Join Algorithms (`Optimize_table_order::choose_table_order`)**: Evaluates left-deep prefixes up to `optimizer_search_depth` with dominance pruning (`optimizer_prune_level = 1`), selecting among `EQ_REF`/`REF` Index Nested-Loop, Batched Key Access (`BKA_JOIN` with Multi-Range Read), Hash Join (`HASH_JOIN` for unindexed equi-joins and Cartesian products), and the four semijoin execution strategies (**Materialization**, **FirstMatch**, **LooseScan**, **DuplicateWeedout**). `create_access_paths()` (`CreateAccessPathsFromQepTabs()`) converts the winning `QEP_TAB[]` array into `AccessPath` nodes.

## 6.2 Hypergraph Join Optimizer (`FindBestQueryPlan` / `DPhyp`)

When `optimizer_switch = 'hypergraph_optimizer=on'`, `JOIN::optimize()` bypasses `make_join_plan()` and invokes `FindBestQueryPlan()`. Instead of restricting search to left-deep prefixes, `MakeJoinHypergraph()` encodes tables as vertices and binary or complex non-associative join conditions (outer joins, antijoins, semijoins whose associativity/commutativity rules depend on multi-table eligibility sets) as **hyperedges**, then runs the `DPhyp` connected-subgraph enumerator (`EnumerateAllConnectedPartitions`):

```cpp
// Simplified core of FindBestQueryPlanInner()
JoinHypergraph graph(mem_root, query_block);
MakeJoinHypergraph(thd, &trace, &graph);  // Vertices = tables, Hyperedges = joins

CostingReceiver receiver(thd, query_block, graph, &orderings, ...);

// Bottom-up dynamic programming (DPhyp) over connected subgraph pairs:
// explores bushy join trees, HASH_JOIN vs NESTED_LOOP_JOIN, and interesting orders
EnumerateAllConnectedPartitions(graph.graph, &receiver);

AccessPathArray root_candidates = receiver.root_candidates();
ExpandFilterAccessPaths(thd, graph, root_path, graph.join());
ApplyAggregation(thd, &graph, receiver, ...);   // GROUP BY -> AGGREGATE
ApplyWindowing(thd, &graph, receiver, ...);     // OVER()   -> WINDOW
ApplyOrderBy(thd, &graph, receiver, ...);       // ORDER BY -> SORT
NewLimitOffsetAccessPath(thd, root_path, ...);  // LIMIT    -> LIMIT_OFFSET
```

For each connected vertex subset, `CostingReceiver` maintains a Pareto frontier of `AccessPath` subtrees (retaining multiple candidates only when one has higher total cost but produces an **interesting sort order** that avoids a downstream `SORT` for `GROUP BY`, `ORDER BY`, or merge-friendly aggregation, or lower first-row cost under `LIMIT`).

Both optimizers expose their final `AccessPath` tree directly through `EXPLAIN FORMAT=TREE` and `OPTIMIZER_TRACE`:

```sql
EXPLAIN FORMAT=TREE
SELECT c.name, SUM(o.total) AS spend
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE c.country = 'DE' AND o.created_at >= '2026-01-01'
GROUP BY c.id, c.name
ORDER BY spend DESC
LIMIT 10;
```

```text
-> Limit: 10 row(s)                                                  [LIMIT_OFFSET]
    -> Sort: spend DESC, limit input to 10 row(s) per chunk          [SORT (top-N)]
        -> Table scan on <temporary>                                 [TABLE_SCAN]
            -> Aggregate using temporary table                       [TEMPTABLE_AGGREGATE]
                -> Nested loop inner join                            [NESTED_LOOP_JOIN]
                    -> Index range scan on o using idx_created_at    [INDEX_RANGE_SCAN]
                        (cost=142.50 rows=310)
                    -> Filter: (c.country = 'DE')                    [FILTER]
                        -> Single-row index lookup on c using PRIMARY (id=o.customer_id)
                            (cost=0.25 rows=1)                       [EQ_REF]
```

---

# 7. Volcano Iterator Compilation & Execution

With `m_root_access_path` finalized, `Sql_cmd_dml::execute_inner()` invokes `unit->create_iterators(thd)` to lower `AccessPath` nodes into physical **`RowIterator`** instances, followed by `unit->execute(thd)` (`Query_expression::ExecuteIteratorQuery()`) to pull rows through the pipeline and stream them into **`Query_result`**. (See [MySQL Volcano Iterator Model](/post/data/db/mysql/volcano/) for the full operator catalog.)

```plantuml
@startuml
class Query_expression {
  + AccessPath *m_root_access_path
  + unique_ptr_destroy_only<RowIterator> m_root_iterator
  + Query_result *m_query_result
  + create_iterators(THD *thd) : bool
  + ExecuteIteratorQuery(THD *thd) : bool
}

abstract class RowIterator {
  # THD *const m_thd
  + Init() : bool
  + Read() : int
  + {abstract} SetNullRowFlag(bool is_null_row) : void
  + {abstract} UnlockRow() : void
  - {abstract} DoInit() : bool
  - {abstract} DoRead() : int
}

class "TimingIterator<RealIterator>" as TimingIterator extends RowIterator {
  - RealIterator m_iterator
  - uint64_t m_num_rows
  - uint64_t m_num_init_calls
}

abstract class TableRowIterator extends RowIterator {
  # TABLE *const m_table
}

class TableScanIterator extends TableRowIterator {
  - uchar *const m_record
  - ha_rows *m_examined_rows
}
class IndexRangeScanIterator extends TableRowIterator
class RefIterator extends TableRowIterator

class FilterIterator extends RowIterator {
  - unique_ptr_destroy_only<RowIterator> m_source
  - Item *m_condition
}
class NestedLoopIterator extends RowIterator {
  - unique_ptr_destroy_only<RowIterator> m_source_outer
  - unique_ptr_destroy_only<RowIterator> m_source_inner
  - JoinType m_join_type
}
class HashJoinIterator extends RowIterator {
  - unique_ptr_destroy_only<RowIterator> m_build_input
  - unique_ptr_destroy_only<RowIterator> m_probe_input
  - hash_join_buffer::HashJoinRowBuffer m_row_buffer
}
class SortingIterator extends RowIterator

abstract class Query_result {
  # Query_expression *unit
  + start_execution(THD *thd) : bool
  + {abstract} send_result_set_metadata(THD*, const mem_root_deque<Item*>&, uint) : bool
  + {abstract} send_data(THD*, const mem_root_deque<Item*>&) : bool
  + {abstract} send_eof(THD *thd) : bool
}

class Query_result_send extends Query_result
class Query_result_insert extends Query_result

struct TABLE {
  + uchar *record[2]
  + MY_BITMAP *read_set
  + Field **field
  + handler *file
}

Query_expression *-- RowIterator : m_root_iterator
Query_expression o-- Query_result : m_query_result
FilterIterator *-- RowIterator : m_source
NestedLoopIterator *-- RowIterator : outer / inner
HashJoinIterator *-- RowIterator : build / probe
TableRowIterator --> TABLE : writes record[0]
@enduml
```

## 7.1 Iterative Compilation (`CreateIteratorFromAccessPath`)

`Query_expression::create_iterators()` delegates to `CreateIteratorFromAccessPath()`. Rather than recursing on the C++ call stack, it uses an explicit `MEM_ROOT`-backed `todo` stack, mapping each `AccessPath::Type` to a `RowIterator` subclass via `NewIterator<T>()` (which transparently wraps every operator in `TimingIterator<T>` whenever `thd->lex->is_explain_analyze` is true):

```cpp
unique_ptr_destroy_only<RowIterator> CreateIteratorFromAccessPath(
    THD *thd, MEM_ROOT *mem_root, AccessPath *top_path, JOIN *top_join,
    bool top_eligible_for_batch_mode) {
  unique_ptr_destroy_only<RowIterator> ret;
  Mem_root_array<IteratorToBeCreated> todo(mem_root);
  todo.push_back({top_path, top_join, top_eligible_for_batch_mode, &ret, {}});

  while (!todo.empty()) {
    AccessPath *path = todo.back().path;
    JOIN *join = todo.back().join;
    unique_ptr_destroy_only<RowIterator> *destination = todo.back().destination;

    switch (path->type) {
      case AccessPath::TABLE_SCAN: {
        const auto &param = path->table_scan();
        *destination = NewIterator<TableScanIterator>(
            thd, mem_root, param.table, path->num_output_rows(),
            join != nullptr ? &join->examined_rows : nullptr);
        todo.pop_back();
        break;
      }
      case AccessPath::FILTER: {
        const auto &param = path->filter();
        // Push child onto todo stack first, then wire FilterIterator(child, cond)
        // ...
      }
      case AccessPath::HASH_JOIN:
      case AccessPath::NESTED_LOOP_JOIN:
      case AccessPath::SORT:
      // ... instantiates matching RowIterator subclass
    }
  }
  return ret;
}
```

## 7.2 Zero-Copy `TABLE::record[0]` Row Model & Operator `Read()` Mechanics

Every `RowIterator` exposes two non-virtual entry points—`Init()` and `Read()`—wrapping private virtual `DoInit()` and `DoRead()` hooks. `Read()` returns an integer status rather than a `Row` struct (`0` = row produced, `-1` = `EOF`, `1` = error):

```cpp
class RowIterator {
 public:
  bool Init() { return DoInit(); }
  int Read() { return DoRead(); }  // 0 = row ready, -1 = EOF, 1 = error
  virtual void SetNullRowFlag(bool is_null_row) = 0;
  virtual void UnlockRow() = 0;

 private:
  virtual bool DoInit() = 0;
  virtual int DoRead() = 0;
};
```

Row values pass from storage engines to upstream operators and `Item` expressions **without copying tuples**, through shared per-table `TABLE::record[0]` buffers:

```cpp
int TableScanIterator::DoRead() {
  int tmp;
  // m_record aliases m_table->record[0]; ha_innobase unpacks read_set columns
  // directly into m_record after checking MVCC ReadView visibility
  while ((tmp = table()->file->ha_rnd_next(m_record))) {
    if (tmp == HA_ERR_RECORD_DELETED && !thd()->killed) continue;
    return HandleError(tmp);  // Maps HA_ERR_END_OF_FILE -> -1
  }
  if (m_examined_rows != nullptr) ++*m_examined_rows;
  return 0;
}

int FilterIterator::DoRead() {
  for (;;) {
    int err = m_source->Read();
    if (err != 0) return err;

    // Evaluates Item tree in place by dereferencing Field::ptr inside record[0]
    bool matched = m_condition->val_int();
    if (thd()->killed) {
      thd()->send_kill_message();
      return 1;
    }
    if (thd()->is_error()) return 1;

    if (!matched) {
      // Releases non-matching row locks early under READ COMMITTED / semi-consistent reads
      m_source->UnlockRow();
      continue;
    }
    return 0;
  }
}
```

1. **In-Place Engine Unpacking**: Leaf `TableRowIterator`s pass `m_record` (`table->record[0]`) into `handler` methods (`ha_rnd_next`, `ha_index_read_map`, `ha_index_next`). Inside InnoDB (`row_search_mvcc()`), the cursor locates the B+Tree record, verifies `DB_TRX_ID` against the active `ReadView` (reconstructing older versions along `DB_ROLL_PTR` Undo chains if invisible), and decodes only columns marked in `table->read_set` into `table->record[0]`.
2. **Zero-Copy Expression Evaluation**: Each `Field` in `table->field[]` holds `Field::ptr` pointing directly into `table->record[0]`. Upstream `FilterIterator`s, join key builders (`NestedLoopIterator`), and projections (`Item_field::val_*()`) read `Field::ptr` in place. Columns are copied out of `record[0]` only at **pipeline breakers** (`HashJoinIterator` writing build-input columns into `HashJoinRowBuffer`—spilling Grace-Hash partitions to disk if exceeding `join_buffer_size`—`SortingIterator` filling filesort buffers, or `MaterializeIterator` writing internal temporary tables).

## 7.3 Pull Driver & Wire Streaming (`ExecuteIteratorQuery` & `Query_result_send`)

`Query_expression::ExecuteIteratorQuery()` drives the root iterator and streams rows into the polymorphic `Query_result` sink (`Query_result_send` for client result sets, `Query_result_insert` for `INSERT ... SELECT`, `Query_result_union` for materialized `UNION`s):

```cpp
bool Query_expression::ExecuteIteratorQuery(THD *thd) {
  mem_root_deque<Item *> *fields = get_field_list();
  Query_result *query_result = this->query_result();

  if (query_result->start_execution(thd)) return true;
  // Emits Classic Protocol column count + ColumnDefinition41 metadata packets
  if (query_result->send_result_set_metadata(
          thd, *fields, Protocol::SEND_NUM_ROWS | Protocol::SEND_EOF))
    return true;

  {
    // Scope guard closes storage-engine cursors (ha_index_or_rnd_end) before EOF
    auto join_cleanup = create_scope_guard([this, thd] {
      for (Query_block *sl = first_query_block(); sl; sl = sl->next_query_block()) {
        sl->join->join_free();
        thd->inc_examined_row_count(sl->join->examined_rows);
      }
    });

    if (m_root_iterator->Init()) return true;

    for (;;) {
      int error = m_root_iterator->Read();
      if (error > 0 || thd->is_error()) return true;
      if (error < 0) break;  // -1 = EOF
      if (thd->killed) {
        thd->send_kill_message();
        return true;
      }

      ++*send_records_ptr;
      if (query_result->send_data(thd, *fields)) return true;
    }
  }

  return query_result->send_eof(thd);
}

bool Query_result_send::send_data(THD *thd,
                                  const mem_root_deque<Item *> &items) {
  Protocol *protocol = thd->get_protocol();
  protocol->start_row();
  // Evaluates each Item::send(protocol, &buffer) from TABLE::record[0] into NET::buff
  if (thd->send_result_set_row(items)) {
    protocol->abort_row();
    return true;
  }
  thd->inc_sent_row_count(1);
  return protocol->end_row();  // Flushes NET::buff to socket when >= net_buffer_length
}
```

Because `protocol->end_row()` appends encoded rows into the $16\text{ KiB}$ `NET::buff` buffer and flushes full buffers incrementally to the client socket, `mysqld` streams arbitrarily large result sets in constant server memory unless blocked by an explicit sort or hash/temp-table aggregation operator.

---

# 8. Transaction Commit, Binary Logging, & Statement Teardown

When `Sql_cmd::execute()` returns to `mysql_execute_command()`, the server finalizes statement and session transactions (`trans_commit_stmt()` $\rightarrow$ `ha_commit_trans()`), coordinates crash-consistent durability across the InnoDB Redo Log and the Server Binary Log via **Binary Log Group Commit** (`MYSQL_BIN_LOG::ordered_commit()`), closes open tables (`close_thread_tables()`), releases statement-scoped MDL tickets, and resets `thd->mem_root`.

```plantuml
@startuml
class THD {
  + Transaction_ctx m_transaction
  + MDL_context mdl_context
  + THD *next_to_commit
  + Commit_error commit_error
}

class Transaction_ctx {
  + SAVEPOINT *m_savepoints
  - THD_TRANS m_scope_info[2]
  - XID_STATE m_xid_state
  + ha_trx_info(enum_trx_scope) : Ha_trx_info_list
  + cleanup() : void
}

struct THD_TRANS {
  + Ha_trx_info *m_ha_list
  + int m_rw_ha_count
  + bool m_no_2pc
}

class Ha_trx_info {
  - Ha_trx_info *m_next
  - handlerton *m_ht
  + is_trx_read_write() : bool
}

abstract class TC_LOG {
  + {abstract} prepare(THD *thd, bool all) : int
  + {abstract} commit(THD *thd, bool all) : int
  + {abstract} rollback(THD *thd, bool all) : int
}

class MYSQL_BIN_LOG extends TC_LOG {
  - mysql_mutex_t LOCK_log
  - mysql_mutex_t LOCK_sync
  - mysql_mutex_t LOCK_commit
  - Binlog_ofile *m_binlog_file
  + prepare(THD *thd, bool all) : int
  + commit(THD *thd, bool all) : int
  + ordered_commit(THD *thd, bool all, bool skip_commit) : int
}

class Commit_stage_manager {
  - Mutex_queue m_queue[STAGE_COUNTER]
  + enroll_for(StageID stage, THD *first, mysql_mutex_t *stage_mutex) : bool
  + fetch_queue_acquire_lock(StageID stage) : THD*
}

class binlog_cache_mngr {
  + binlog_cache_data stmt_cache
  + binlog_cache_data trx_cache
  + flush(THD*, my_off_t*, bool*) : int
}

struct handlerton {
  + uint slot
  + prepare(handlerton*, THD*, bool all) : int
  + commit(handlerton*, THD*, bool all) : int
  + flush_logs(handlerton*, bool binlog_group_flush) : bool
}

struct trx_t {
  + trx_id_t id
  + trx_state_t state
  + XID xid
}

THD *-- Transaction_ctx : m_transaction
Transaction_ctx *-- THD_TRANS : STMT / SESSION
THD_TRANS o-- Ha_trx_info : m_ha_list
Ha_trx_info --> handlerton : m_ht
MYSQL_BIN_LOG ..> Commit_stage_manager : stages 1..3
MYSQL_BIN_LOG ..> binlog_cache_mngr : flushes per-THD cache
MYSQL_BIN_LOG ..> handlerton : prepare / flush_logs / commit
handlerton ..> trx_t : InnoDB state
@enduml
```

## 8.1 Statement vs. Session Scope & `ha_commit_trans()` Coordinator

`Transaction_ctx` maintains two `THD_TRANS` registrations: `STMT` (current statement) and `SESSION` (explicit `BEGIN` / `START TRANSACTION` or `autocommit = 0`).

* **Multi-Statement Transaction (`SESSION` active, `all == false`)**: Completing a single statement inside `BEGIN ... COMMIT` merges `STMT` flags into `SESSION` without committing durability or releasing row locks (`is_real_trans == false`). If the statement fails mid-way, `ha_rollback_trans(thd, false)` rolls InnoDB back to the statement's undo savepoint while keeping earlier statements intact.
* **Read-Only Fast Path (`rw_ha_count == 0`)**: For pure `SELECT` queries under `autocommit = 1`, `ha_check_and_coalesce_trx_read_only()` observes zero write-registered engines, skipping 2PC and binary logging completely and closing InnoDB's `ReadView` in memory (`innobase_commit_low`).
* **Read-Write Two-Phase Commit (`rw_ha_count > 1`)**: When InnoDB modifies rows and `log_bin` is enabled, both `innobase_hton` and `binlog_hton` register as read-write participants (`rw_ha_count == 2`), and `tc_log` points to `mysql_bin_log`:

```cpp
int ha_commit_trans(THD *thd, bool all, bool ignore_global_read_lock) {
  Transaction_ctx *trn_ctx = thd->get_transaction();
  const auto trx_scope = all ? Transaction_ctx::SESSION : Transaction_ctx::STMT;
  const bool is_real_trans =
      all || !trn_ctx->is_active(Transaction_ctx::SESSION);
  auto ha_info = trn_ctx->ha_trx_info(trx_scope);

  MDL_request mdl_request;
  bool release_mdl = false;
  int error = 0;

  if (ha_info) {
    uint rw_ha_count = ha_info->is_started()
                           ? ha_check_and_coalesce_trx_read_only(thd, ha_info, all)
                           : 0;
    trn_ctx->set_rw_ha_count(trx_scope, rw_ha_count);
    const bool rw_trans = is_real_trans && (rw_ha_count > 0);

    // Block COMMIT if FLUSH TABLES WITH READ LOCK is active (and vice versa)
    if (rw_trans && !ignore_global_read_lock) {
      MDL_REQUEST_INIT(&mdl_request, MDL_key::COMMIT, "", "",
                       MDL_INTENTION_EXCLUSIVE, MDL_EXPLICIT);
      if (thd->mdl_context.acquire_lock(&mdl_request,
                                        thd->variables.lock_wait_timeout)) {
        ha_rollback_trans(thd, all);
        return 1;
      }
      release_mdl = true;
    }

    // Phase 1 of 2PC: prepare InnoDB (TRX_STATE_PREPARED + XID in undo/redo)
    if (!trn_ctx->no_2pc(trx_scope) && (rw_ha_count > 1))
      error = tc_log->prepare(thd, all);
  }

  // Phase 2 of 2PC: MYSQL_BIN_LOG::commit() -> ordered_commit()
  if (error || (error = tc_log->commit(thd, all))) {
    ha_rollback_trans(thd, all);
    error = 1;
  }

  if (release_mdl && mdl_request.ticket)
    thd->mdl_context.release_lock(mdl_request.ticket);
  if (is_real_trans) trn_ctx->cleanup();
  return error;
}
```

## 8.2 Three-Stage Binary Log Group Commit (`MYSQL_BIN_LOG::ordered_commit`)

In Phase 1 (`tc_log->prepare` $\rightarrow$ `ha_prepare_low` $\rightarrow$ `innobase_xa_prepare`), InnoDB stamps the internal `my_xid` into the undo header, sets `trx->state = TRX_STATE_PREPARED`, and appends prepare records to the Redo Log buffer. Phase 2 (`MYSQL_BIN_LOG::commit` $\rightarrow$ `ordered_commit`) then pipelines concurrent sessions through three queues in `Commit_stage_manager`. In each stage, `change_stage()` (`enroll_for()`) appends the thread list to the stage queue: if the queue was **non-empty**, the thread blocks as a **follower** and returns immediately once the leader finishes all remaining stages; if the queue was **empty**, the thread becomes the **stage leader** and executes the stage batch for everyone queued:

```cpp
int MYSQL_BIN_LOG::ordered_commit(THD *thd, bool all, bool skip_commit) {
  // Stage 1: BINLOG_FLUSH_STAGE — Leader flushes engine redo & writes binlog caches
  if (change_stage(thd, Commit_stage_manager::BINLOG_FLUSH_STAGE, thd, nullptr,
                   &LOCK_log)) {
    return finish_commit(thd);  // Follower: woken after leader completes commit
  }

  THD *wait_queue = nullptr;
  my_off_t total_bytes = 0, flush_end_pos = 0;
  // Ensures InnoDB redo is synced up to batch Prepare LSNs (ha_flush_logs),
  // assigns GTIDs, and copies each THD's binlog_cache_data into OS page cache
  int flush_error = process_flush_stage_queue(&total_bytes, &wait_queue);
  if (flush_error == 0 && total_bytes > 0)
    flush_error = flush_cache_to_file(&flush_end_pos);

  // Stage 2: SYNC_STAGE — Leader batches fsync() of the binary log file
  if (change_stage(thd, Commit_stage_manager::SYNC_STAGE, wait_queue, &LOCK_log,
                   &LOCK_sync)) {
    return finish_commit(thd);
  }

  if (!flush_error && (sync_counter + 1 >= get_sync_period())) {
    Commit_stage_manager::get_instance().wait_count_or_timeout(
        opt_binlog_group_commit_sync_no_delay_count,
        opt_binlog_group_commit_sync_delay, Commit_stage_manager::SYNC_STAGE);
  }
  THD *final_queue = Commit_stage_manager::get_instance()
                         .fetch_queue_acquire_lock(Commit_stage_manager::SYNC_STAGE);

  int sync_error = 0;
  if (flush_error == 0 && total_bytes > 0) {
    // Single fsync() persists the entire group (ATOMIC COMMIT POINT)
    sync_error = sync_binlog_file(false).first;
  }

  // Stage 3: COMMIT_STAGE — Leader commits storage engines in binlog order
  if (opt_binlog_order_commits && sync_error == 0) {
    if (change_stage(thd, Commit_stage_manager::COMMIT_STAGE, final_queue,
                     &LOCK_sync, &LOCK_commit)) {
      return finish_commit(thd);
    }
    THD *commit_queue = Commit_stage_manager::get_instance()
                            .fetch_queue_acquire_lock(Commit_stage_manager::COMMIT_STAGE);
    // Calls ha_commit_low() -> innobase_commit() per THD (releases row locks)
    process_commit_stage_queue(thd, commit_queue);
    mysql_mutex_unlock(&LOCK_commit);
  } else {
    mysql_mutex_unlock(&LOCK_sync);
  }

  // Wake all followers enrolled in final_queue
  Commit_stage_manager::get_instance().signal_done(final_queue);
  return finish_commit(thd);
}
```

Why this three-stage 2PC protocol guarantees zero divergence between InnoDB and replicas across crashes at any instruction boundary (assuming **`innodb_flush_log_at_trx_commit = 1`** and **`sync_binlog = 1`**):

| Crash Timing | InnoDB `trx_t` State on Disk | `Xid_log_event` Durable in Binlog? | Crash Recovery Decision (`MYSQL_BIN_LOG::recover`) |
| :--- | :--- | :--- | :--- |
| Before `tc_log->prepare()` | Active (unprepared) | No | **Roll back** via InnoDB Undo Log. |
| After Prepare / Stage 1 Redo flush, before Stage 2 Binlog `fsync()` | `TRX_STATE_PREPARED` | No | **Roll back** via InnoDB Undo Log; neither primary nor replicas retain the transaction. |
| After Stage 2 Binlog `fsync()`, before Stage 3 `innobase_commit()` | `TRX_STATE_PREPARED` | **Yes** | **Roll forward (Commit)** in InnoDB via Redo Log; primary and replicas match. |
| After Stage 3 `innobase_commit()` | Committed | Yes | Already committed; standard Redo replay only. |

Because durability is already established by the Redo flush in Stage 1 and the single batched Binlog `fsync()` in Stage 2, Stage 3 (`innobase_commit()`) performs **no disk I/O**: it flips `trx->state` to committed in memory, releases all held InnoDB record and gap locks (`lock_trx_release_locks()`), and links undo segments to the purge history list.

## 8.3 Table Recycling, Scoped MDL Release, & `MEM_ROOT` Reclamation

At the conclusion of `mysql_execute_command()` and `dispatch_command()`, per-statement state is torn down in strict reverse order:

```cpp
// Tail of mysql_execute_command(THD *thd) & dispatch_command(THD *thd, ...)
trans_commit_stmt(thd);               // Finalize STMT (and SESSION if autocommit)
close_thread_tables(thd);             // ha_external_lock(F_UNLCK) + return TABLEs to Table_cache
thd->mdl_context.release_transactional_locks(); // Only if SESSION trx ended; else release_statement_locks()

thd->lex->cleanup(true);              // Reset Query_expression / Query_block execution flags
thd->end_statement();
thd->cleanup_after_query();           // Calls thd->free_items() for heap-owning Items
thd->mem_root->ClearForReuse();       // O(1) arena reset reclaiming AST, Items, AccessPaths, RowIterators
```

1. **Returning `TABLE` Handles (`close_thread_tables`)**: Invokes `mysql_unlock_tables()` ($\rightarrow$ `ha_innobase::external_lock(thd, F_UNLCK)`, decrementing `trx->n_mysql_tables_in_use`), clears `table->in_use = nullptr`, and pushes each `TABLE` back onto `free_tables_slim` or `free_tables_full_triggers` inside the thread's `Table_cache` shard.
2. **Scoped MDL Retention**: If an explicit multi-statement transaction (`BEGIN`) remains open, only `MDL_STATEMENT` tickets are released while `MDL_TRANSACTION` tickets (`MDL_SHARED_READ` / `MDL_SHARED_WRITE`) remain attached to `thd->mdl_context`—explaining why an uncommitted idle transaction after `BEGIN; SELECT * FROM t;` blocks concurrent `ALTER TABLE t` in `Waiting for table metadata lock` (`performance_schema.metadata_locks`).
3. **Constant-Time Arena Reclamation (`MEM_ROOT::ClearForReuse`)**: `thd->free_items()` walks the intrusive `thd->m_item_list` chain to run destructors solely for `Item`s holding external heap allocations (such as dynamic `String` buffers), after which `thd->mem_root->ClearForReuse()` rewinds the arena allocation cursor in $O(1)$ time—ready for `do_command()` to block on the session's next packet.

---

# 9. References

* [MySQL Server Doxygen Source Documentation](https://dev.mysql.com/doc/dev/mysql-server/latest/)
* [MySQL Source Code Analysis on Cnblogs](https://www.cnblogs.com/jkin)
* [Alibaba Cloud DB Team: MySQL Kernel Monthly Reports](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MzIzOTU0NTQ0MA==)
* [MySQL Startup and Parser Lifecycle Course](https://github.com/Jeanhwea/mysql-source-course)
* [Jeremy Cole's InnoDB Internals Series](https://blog.jcole.us/innodb/)
* [Understanding MySQL Internals (O'Reilly)](https://www.oreilly.com/library/view/understanding-mysql-internals/0596009577/)
