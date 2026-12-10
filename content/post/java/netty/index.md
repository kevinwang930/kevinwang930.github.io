---
title: "Apache Netty Internals"
date: 2024-08-02T13:54:59+08:00
categories:
- java
- network
- netty
tags:
- network
- netty
keywords:
- netty
#thumbnailImage: //example.com/image.jpg
---
Netty is an asynchronous, event-driven network application framework for building high-performance protocol servers and clients. This post introduces Netty's event model and walks through the core internal implementation of its transport layer (`EventLoop`, `Channel`, `ChannelPipeline`, and `ServerBootstrap`) in Netty 4.2.

<!--more-->

# 1. Overview

## Event Model

Netty is built on non-blocking I/O and the **Reactor pattern**: instead of dedicating one blocking thread per connection, a small pool of threads multiplexes I/O events across thousands of connections.

![EventLoopGroup, EventLoop, and Channel relationship](images/event.png)

Four concepts define the model:

* **`EventLoopGroup`**: Manages a pool of `EventLoop`s and assigns each new `Channel` to one of them (round-robin).
* **`EventLoop`**: Powered by a single dedicated `Thread`. It runs an infinite loop that polls OS I/O readiness, dispatches events to its registered `Channel`s, and executes queued/scheduled tasks.
* **`Channel`**: Represents an open socket/connection. Once registered, a `Channel` stays bound to the **same `EventLoop` thread for its entire lifetime**—eliminating lock contention inside handlers and guaranteeing event ordering.
* **`ChannelPipeline` & `ChannelHandler`**: Each `Channel` owns a pipeline of handlers that processes inbound events (data read, connection active) and outbound operations (write, flush, close).

In a typical server, Netty splits responsibilities across two groups (the **Boss/Worker** Reactor pattern):
* **Boss `EventLoopGroup`**: listens on the `ServerChannel` for incoming connections (`OP_ACCEPT`) and hands each accepted socket to the worker group.
* **Worker `EventLoopGroup`**: handles all read/write I/O and pipeline execution for accepted client `Channel`s.

Because one `EventLoop` thread serves many connections, handlers must never block on the `EventLoop` thread.

---

# 2. Transport Implementation

Network data always moves as bytes; the **Transport** layer hides the underlying OS I/O mechanism (`NIO`, `epoll`, `kqueue`, `io_uring`, or in-VM `Local`) behind one API.

In **Netty 4.2**, all transports share `MultiThreadIoEventLoopGroup` and `SingleThreadIoEventLoop`, delegating OS-specific polling to a pluggable **`IoHandler`** (e.g., `NioIoHandler`, `EpollIoHandler`, `KQueueIoHandler`, `IoUringIoHandler`).

## 2.1 EventLoop

Netty's event loop builds on Java's `ScheduledExecutorService` and adds thread-affinity checks (`inEventLoop()`), channel/handle registration, and `IoHandler` polling:

* `EventExecutorGroup` / `EventExecutor`: manages executor lifecycle, picks children via `next()`, and checks `inEventLoop(Thread)`.
* `EventLoopGroup` / `EventLoop`: registers `Channel`s (and `IoHandle`s via `IoEventLoop`) so their I/O is driven by the loop.
* `IoHandler`: encapsulates the OS polling mechanism (`Selector`, `epoll`, `kqueue`, `io_uring`) used inside `SingleThreadIoEventLoop`.

```plantuml
@startuml
top to bottom direction

interface Executor {
  void execute(Runnable command)
}
interface ThreadAwareExecutor extends Executor {
  boolean isExecutorThread(Thread thread)
}
interface ScheduledExecutorService extends Executor {
  ScheduledFuture<?> schedule(Runnable command, long delay, TimeUnit unit)
}
interface EventExecutorGroup extends ScheduledExecutorService {
  EventExecutor next()
  Future<?> shutdownGracefully()
}
interface EventExecutor extends EventExecutorGroup, ThreadAwareExecutor {
  boolean inEventLoop(Thread thread)
}
interface EventLoopGroup extends EventExecutorGroup {
  EventLoop next()
  ChannelFuture register(Channel channel)
}
interface EventLoop extends EventLoopGroup, EventExecutor
interface IoEventLoopGroup extends EventLoopGroup {
  IoEventLoop next()
  Future<IoRegistration> register(IoHandle handle)
}
interface IoEventLoop extends EventLoop, IoEventLoopGroup

class MultithreadEventExecutorGroup implements EventExecutorGroup {
  EventExecutor[] children
  EventExecutorChooser chooser
  EventExecutor next()
  {abstract} EventExecutor newChild(Executor executor, Object... args)
}
class MultithreadEventLoopGroup extends MultithreadEventExecutorGroup implements EventLoopGroup
class MultiThreadIoEventLoopGroup extends MultithreadEventLoopGroup implements IoEventLoopGroup {
  IoEventLoop newChild(Executor executor, IoHandlerFactory ioHandlerFactory, Object... args)
}

abstract class SingleThreadEventExecutor implements EventExecutor {
  Queue<Runnable> taskQueue
  Thread thread
  Executor executor
  void execute(Runnable task)
  -void startThread()
  {abstract} void run()
}
class ThreadPerTaskExecutor implements Executor {
  ThreadFactory threadFactory
}
abstract class SingleThreadEventLoop extends SingleThreadEventExecutor implements EventLoop {
  Queue<Runnable> tailTasks
}
class SingleThreadIoEventLoop extends SingleThreadEventLoop implements IoEventLoop {
  IoHandler ioHandler
  IoHandlerContext context
  void run()
  int runIo()
  Future<IoRegistration> register(IoHandle handle)
}

interface IoHandler {
  IoRegistration register(IoHandle handle)
  int run(IoHandlerContext context)
  void wakeup()
}
class NioIoHandler implements IoHandler {
  Selector selector
  SelectedSelectionKeySet selectedKeys
}
class EpollIoHandler implements IoHandler {
  FileDescriptor epollFd
  FileDescriptor eventFd
}
class KQueueIoHandler implements IoHandler {
  FileDescriptor kqueueFd
}
class IoUringIoHandler implements IoHandler {
  RingBuffer ringBuffer
}
class LocalIoHandler implements IoHandler {
  Set<LocalIoHandle> registeredChannels
}

MultiThreadIoEventLoopGroup o-- SingleThreadIoEventLoop : children[]
SingleThreadIoEventLoop *-- IoHandler
SingleThreadEventExecutor *-left- ThreadPerTaskExecutor
@enduml
```

### EventLoop Creation, Init, Start, and Dispatch

```plantuml
@startuml
participant "MultiThreadIoEventLoopGroup" as Group
participant "SingleThreadIoEventLoop" as Loop
participant "ThreadPerTaskExecutor" as Exec
participant "NioIoHandler" as IO
participant "Selector" as Sel
participant "AbstractNioUnsafe" as Unsafe

== Creation & Init ==
Group -> Group ++ #D5D8DC : new MultiThreadIoEventLoopGroup()
Group -> Exec ++ #F9E79F : new ThreadPerTaskExecutor()
deactivate Exec
Group -> Group ++ #D6EAF8 : newChild()
Group -> Loop ++ #85C1E9 : new SingleThreadIoEventLoop()
Loop -> IO ++ #D5F5E3 : newHandler()
IO -> Sel ++ #ABEBC6 : openSelector()
deactivate Sel
deactivate IO
deactivate Loop
deactivate Group
Group -> Group ++ #D2B4DE : newChooser(children)
deactivate Group
deactivate Group

== Lazy Start ==
Loop -> Loop ++ #FAD7A0 : execute(task)
Loop -> Loop ++ #F5CBA7 : startThread()
Loop -> Exec ++ #F9E79F : doStartThread()
deactivate Exec
deactivate Loop
deactivate Loop

== Poll & Dispatch (EventLoop Thread) ==
Exec -> Loop ++ #85C1E9 : run()
Loop -> IO ++ #D5F5E3 : initialize()
deactivate IO
Loop -> Loop ++ #5DADE2 : runIo()
Loop -> IO ++ #58D68D : run(context)
IO -> Sel ++ #76D7C4 : select() / selectNow()
deactivate Sel
IO -> IO ++ #ABEBC6 : processSelectedKeys()
IO -> Unsafe ++ #F5B7B1 : handle(reg, event)
Unsafe -> Unsafe ++ #E74C3C : read() / forceFlush()
deactivate Unsafe
deactivate Unsafe
deactivate IO
deactivate IO
deactivate Loop
Loop -> Loop ++ #D7BDE2 : runAllTasks()
deactivate Loop
deactivate Loop
@enduml
```

Constructing `MultiThreadIoEventLoopGroup` creates the `SingleThreadIoEventLoop` children without starting threads. The first external `execute(task)` call starts the single thread lazily and enters `SingleThreadIoEventLoop.run()`:

```java
// SingleThreadIoEventLoop.java
@Override
protected void run() {
    ioHandler.initialize();
    do {
        // 1. Poll OS for ready I/O and dispatch ready handles
        runIo(); // delegates to ioHandler.run(context)

        // 2. Drain due scheduled tasks, MPSC taskQueue, and tailTasks within time budget
        runAllTasks(taskQuantumNs);
    } while (!confirmShutdown() && !canSuspend());
}
```

Inside `NioIoHandler.run()`, Netty decides whether to block in `Selector.select(...)` or poll non-blockingly via `selectNow()`, then dispatches every ready `SelectionKey`:

```java
// NioIoHandler.java
@Override
public int run(IoHandlerContext context) {
    // 1. Poll: if tasks are already waiting (!canBlock()), call selectNow();
    //    otherwise block in select(context) until I/O is ready, next scheduled task is due,
    //    or another thread calls execute() -> ioHandler.wakeup().
    switch (selectStrategy.calculateStrategy(selectNowSupplier, !context.canBlock())) {
        case SelectStrategy.CONTINUE:
            return 0;
        case SelectStrategy.BUSY_WAIT:
        case SelectStrategy.SELECT:
            select(context);
        default:
    }

    // 2. Dispatch all ready SelectionKeys
    return processSelectedKeys();
}

private int processSelectedKeysOptimized() {
    int handled = 0;
    // Iterates Netty's array-backed SelectedSelectionKeySet directly (no HashSet Iterator allocation)
    for (int i = 0; i < selectedKeys.size; ++i) {
        final SelectionKey k = selectedKeys.keys[i];
        selectedKeys.keys[i] = null; // allow GC after channel close

        processSelectedKey(k);
        ++handled;
    }
    return handled;
}

private void processSelectedKey(SelectionKey k) {
    // Attachment was set to DefaultNioRegistration during channel registration
    final DefaultNioRegistration registration = (DefaultNioRegistration) k.attachment();
    if (!registration.isValid()) {
        registration.handle.close();
        return;
    }
    // Calls handle.handle(this, NioIoOps.eventOf(readyOps)) -> AbstractNioUnsafe.handle(...)
    registration.handle(k.readyOps());
}
```

Finally, `AbstractNioUnsafe.handle()` (which implements `NioIoHandle`) dispatches the ready ops into the `Channel` and its `ChannelPipeline`:

```java
// AbstractNioChannel.java (AbstractNioUnsafe)
@Override
public void handle(IoRegistration registration, IoEvent event) {
    NioIoOps nioReadyOps = ((NioIoEvent) event).ops();

    // 1. Finish pending outbound connect before any read/write
    if (nioReadyOps.contains(NioIoOps.CONNECT)) {
        removeAndSubmit(NioIoOps.CONNECT);
        unsafe().finishConnect();
    }

    // 2. Flush queued outbound buffers first to free memory
    if (nioReadyOps.contains(NioIoOps.WRITE)) {
        forceFlush();
    }

    // 3. Accept child connections (OP_ACCEPT) or read bytes (OP_READ) -> pipeline.fireChannelRead(...)
    if (nioReadyOps.contains(NioIoOps.READ_AND_ACCEPT) || nioReadyOps.equals(NioIoOps.NONE)) {
        read();
    }
}
```

---

## 2.2 Channel

A `Channel` abstracts a socket and its asynchronous I/O operations (`bind`, `connect`, `read`, `write`, `flush`, `close`). Every operation returns a **`ChannelFuture`** (backed internally by a writable **`ChannelPromise`**), allowing callers to attach non-blocking `ChannelFutureListener` callbacks.

Two internal pieces connect a `Channel` to the rest of Netty:
* **`ChannelInboundInvoker` / `ChannelOutboundInvoker`**: inbound methods notify the application from the transport (`fireChannelRead`); outbound methods send requests from the application to the transport (`write`, `flush`, `bind`).
* **`Channel.Unsafe`**: an internal helper owned by each `Channel` that performs the actual low-level socket and buffer operations. In Netty 4.2, **`AbstractNioUnsafe` implements `NioIoHandle`**, serving as the direct callback target for `NioIoHandler`.

```plantuml
@startuml
top to bottom direction

interface ChannelOutboundInvoker {
  ChannelFuture bind(SocketAddress)
  ChannelFuture connect(SocketAddress)
  Channel read()
  ChannelFuture write(Object)
  Channel flush()
  ChannelFuture close()
}
interface Channel extends AttributeMap, ChannelOutboundInvoker {
  EventLoop eventLoop()
  Channel parent()
  boolean isRegistered()
  boolean isActive()
  ChannelPipeline pipeline()
  Unsafe unsafe()
}
interface ServerChannel extends Channel
interface SocketChannel extends Channel

abstract class AbstractChannel implements Channel {
  - Unsafe unsafe
  - DefaultChannelPipeline pipeline
  - volatile EventLoop eventLoop
}
abstract class AbstractNioChannel extends AbstractChannel {
  - SelectableChannel ch
  # NioIoOps readOps
  ~ volatile IoRegistration registration
  void doRegister(ChannelPromise)
  void doBeginRead()
}
abstract class AbstractNioByteChannel extends AbstractNioChannel {
  int doReadBytes(ByteBuf)
  int doWriteBytes(ByteBuf)
}
abstract class AbstractNioMessageChannel extends AbstractNioChannel {
  int doReadMessages(List<Object>)
}
class NioSocketChannel extends AbstractNioByteChannel implements SocketChannel
class NioServerSocketChannel extends AbstractNioMessageChannel implements ServerChannel

interface NioIoHandle {
  SelectableChannel selectableChannel()
  void handle(IoRegistration, IoEvent)
}
abstract class "AbstractChannel.AbstractUnsafe" as AbstractUnsafe {
  - ChannelOutboundBuffer outboundBuffer
}
abstract class "AbstractNioChannel.AbstractNioUnsafe" as AbstractNioUnsafe extends AbstractUnsafe implements NioIoHandle

AbstractChannel *-- AbstractUnsafe : unsafe
AbstractNioChannel *-- AbstractNioUnsafe
@enduml
```

### How a Channel Registers to One EventLoop

**1. Pick one `EventLoop` from the group and delegate to `channel.unsafe().register(...)`:**

```java
// MultithreadEventLoopGroup.java
@Override
public ChannelFuture register(Channel channel) {
    // Picks one SingleThreadIoEventLoop from children[] (round-robin via chooser)
    return next().register(channel);
}

// SingleThreadEventLoop.java
@Override
public ChannelFuture register(Channel channel) {
    return register(new DefaultChannelPromise(channel, this));
}

@Override
public ChannelFuture register(final ChannelPromise promise) {
    promise.channel().unsafe().register(this, promise);
    return promise;
}
```

**2. Bind `channel.eventLoop` and switch execution onto that `EventLoop`'s thread:**

```java
// AbstractChannel.java (AbstractUnsafe)
@Override
public final void register(EventLoop eventLoop, final ChannelPromise promise) {
    // Permanently bind this channel to the chosen EventLoop
    AbstractChannel.this.eventLoop = eventLoop;

    if (eventLoop.inEventLoop()) {
        register0(promise);
    } else {
        // Enqueue onto the EventLoop's MPSC taskQueue; lazily starts the EventLoop thread if needed
        eventLoop.execute(() -> register0(promise));
    }
}

private void register0(ChannelPromise promise) {
    ChannelPromise registerPromise = newPromise();
    boolean firstRegistration = neverRegistered;

    registerPromise.addListener(future -> {
        if (future.isSuccess()) {
            neverRegistered = false;
            registered = true;

            // 1. Run deferred handlerAdded() callbacks (e.g., ChannelInitializer.initChannel())
            pipeline.invokeHandlerAddedIfNeeded();
            // 2. Notify the caller's register future
            safeSetSuccess(promise);
            // 3. Fire channelRegistered inbound through the pipeline
            pipeline.fireChannelRegistered();
            // 4. If already active (e.g., accepted child socket), fire channelActive (arms OP_READ)
            if (isActive() && firstRegistration) {
                pipeline.fireChannelActive();
            }
        }
    });

    // Register the underlying socket with the EventLoop's IoHandler
    doRegister(registerPromise);
}
```

**3. Register the JDK socket with the `Selector` (`interestOps = 0` initially):**

```java
// AbstractNioChannel.java
@Override
protected void doRegister(ChannelPromise promise) {
    // AbstractNioUnsafe implements NioIoHandle
    ((IoEventLoop) eventLoop()).register((AbstractNioUnsafe) unsafe()).addListener(f -> {
        if (f.isSuccess()) {
            // Save IoRegistration so we can submit interestOps (OP_READ / OP_ACCEPT / OP_WRITE) later
            registration = (IoRegistration) f.getNow();
            promise.setSuccess();
        } else {
            promise.setFailure(f.cause());
        }
    });
}

// SingleThreadIoEventLoop.java -> NioIoHandler.java
private void registerForIo0(final IoHandle handle, Promise<IoRegistration> promise) {
    IoRegistration registration = ioHandler.register(handle);
    numRegistrations.incrementAndGet();
    promise.setSuccess(new IoRegistrationWrapper(registration));
}

// NioIoHandler.java
@Override
public IoRegistration register(IoHandle handle) throws Exception {
    NioIoHandle nioHandle = (NioIoHandle) handle;
    // Register with interestOps = 0 (NioIoOps.NONE) and attach DefaultNioRegistration to the SelectionKey
    return new DefaultNioRegistration(executor, nioHandle, NioIoOps.NONE, unwrappedSelector());
}

// DefaultNioRegistration constructor:
// key = handle.selectableChannel().register(selector, initialOps.value /* 0 */, this);
```

**4. Arm `OP_ACCEPT` / `OP_READ` once the channel becomes active:**

```java
// DefaultChannelPipeline.java (HeadContext)
@Override
public void channelActive(ChannelHandlerContext ctx) {
    ctx.fireChannelActive();
    if (channel.config().isAutoRead()) {
        // Flows outbound -> HeadContext.read() -> unsafe.beginRead() -> doBeginRead()
        channel.read();
    }
}

// AbstractNioChannel.java
@Override
protected void doBeginRead() throws Exception {
    readPending = true;
    // Updates selectionKey.interestOps(...) to include OP_ACCEPT (server) or OP_READ (client)
    addAndSubmit(readOps);
}
```

### Read, Write, and Flush Paths

* **Inbound Read**:
  * **Server (`NioMessageUnsafe.read()`)**: calls `javaChannel().accept()`, wraps each accepted JDK `SocketChannel` in a `new NioSocketChannel(this, ch)`, and fires `pipeline.fireChannelRead(child)`.
  * **Client/Child (`NioByteUnsafe.read()`)**: allocates a `ByteBuf`, reads bytes via `doReadBytes()`, and fires `pipeline.fireChannelRead(byteBuf)` in a bounded loop (default max 16 reads per cycle so one busy socket cannot starve others), ending with `fireChannelReadComplete()`.
* **Outbound Write & Flush**:
  * **`write(msg)`**: travels outbound to `HeadContext` -> `AbstractUnsafe.write()`, which appends the message to the channel's **`ChannelOutboundBuffer`** linked list without a syscall.
  * **`flush()`**: marks buffered entries as flushed (`outboundBuffer.addFlush()`) and calls `NioSocketChannel.doWrite()`, performing a gathering write (`SocketChannel.write(ByteBuffer[])`).
  * **Backpressure**: if the OS send buffer is full (`writtenBytes <= 0`), Netty enables `OP_WRITE` on the `SelectionKey` and returns without blocking; when writable again, the `EventLoop` calls `forceFlush()` and clears `OP_WRITE` once drained. If pending bytes exceed `WRITE_BUFFER_WATER_MARK` (default 64 KB), `channel.isWritable()` turns `false`.

---

## 2.3 ChannelPipeline and ChannelHandler

Every `Channel` owns a `DefaultChannelPipeline`: a **doubly-linked list** of `AbstractChannelHandlerContext` nodes permanently bookended by two built-in nodes: **`HeadContext`** and **`TailContext`**.

* **Inbound events** (`channelActive`, `channelRead`, `exceptionCaught`) travel **Head -> Tail** along `ctx.next`. `TailContext` catches unhandled messages (releasing `ByteBuf`s to prevent memory leaks) and unhandled exceptions.
* **Outbound operations** (`bind`, `connect`, `read`, `write`, `flush`, `close`) travel **Tail -> Head** along `ctx.prev`. `HeadContext` is the transport boundary—it delegates every outbound operation directly to `channel.unsafe()`.
  * Note: `channel.writeAndFlush(msg)` starts at `TailContext` (runs all outbound handlers), while `ctx.writeAndFlush(msg)` starts at `ctx.prev` (skips outbound handlers placed after the current handler).

```plantuml
@startuml
top to bottom direction

interface ChannelPipeline extends ChannelInboundInvoker, ChannelOutboundInvoker {
  ChannelPipeline addFirst(String name, ChannelHandler handler)
  ChannelPipeline addLast(String name, ChannelHandler handler)
}
interface ChannelHandlerContext extends ChannelInboundInvoker, ChannelOutboundInvoker {
  Channel channel()
  EventExecutor executor()
  ChannelHandler handler()
}
class DefaultChannelPipeline implements ChannelPipeline {
  ~ HeadContext head
  ~ TailContext tail
  - Channel channel
}
abstract class AbstractChannelHandlerContext implements ChannelHandlerContext {
  ~ AbstractChannelHandlerContext next
  ~ AbstractChannelHandlerContext prev
  - DefaultChannelPipeline pipeline
  - EventExecutor executor
}
class DefaultChannelHandlerContext extends AbstractChannelHandlerContext {
  - ChannelHandler handler
}
class HeadContext extends AbstractChannelHandlerContext {
  - Channel.Unsafe unsafe
}
class TailContext extends AbstractChannelHandlerContext

interface ChannelHandler
interface ChannelInboundHandler extends ChannelHandler
interface ChannelOutboundHandler extends ChannelHandler
class ChannelInboundHandlerAdapter implements ChannelInboundHandler
class ChannelOutboundHandlerAdapter implements ChannelOutboundHandler

DefaultChannelPipeline *-- HeadContext : head
DefaultChannelPipeline *-- TailContext : tail
DefaultChannelPipeline o-right- DefaultChannelHandlerContext
DefaultChannelHandlerContext --> ChannelHandler
@enduml
```

---

# 3. ServerBootstrap: Putting It Together

`ServerBootstrap` wires the Boss/Worker `EventLoopGroup`s, `ServerChannel`, and child `ChannelPipeline` together:

```plantuml
@startuml
top to bottom direction

abstract class AbstractBootstrap<B extends AbstractBootstrap<B, C>, C extends Channel> {
  EventLoopGroup group
  ChannelFactory<? extends C> channelFactory
  SocketAddress localAddress
  ChannelHandler handler
  ChannelFuture bind(int inetPort)
  ChannelFuture initAndRegister()
  {abstract} void init(Channel channel)
}
class ServerBootstrap extends AbstractBootstrap {
  EventLoopGroup childGroup
  ChannelHandler childHandler
  void init(Channel channel)
}
class "ServerBootstrap.ServerBootstrapAcceptor" as Acceptor extends ChannelInboundHandlerAdapter {
  EventLoopGroup childGroup
  ChannelHandler childHandler
  void channelRead(ChannelHandlerContext ctx, Object msg)
}

ServerBootstrap ..> Acceptor : installs on ServerChannel pipeline
@enduml
```

Here is the end-to-end flow from `bootstrap.bind(8080)` to reading client bytes:

```plantuml
@startuml
participant "ServerBootstrap" as Boot
participant "Boss EventLoop\n(NioIoHandler)" as Boss
participant "NioServerSocketChannel" as SrvCh
participant "ServerBootstrapAcceptor" as Acceptor
participant "Worker EventLoop\n(NioIoHandler)" as Worker
participant "NioSocketChannel" as ChildCh

== 1. Bind ==
Boot -> SrvCh : newChannel() + init() (adds ChannelInitializer)
Boot -> Boss : bossGroup.register(SrvCh)
Boss -> SrvCh : doRegister() -> Selector.register(ch, ops=0)\nadds ServerBootstrapAcceptor to pipeline
Boot -> Boss : doBind0() -> SrvCh.bind(:8080)
Boss -> SrvCh : unsafe.bind() -> fireChannelActive()
SrvCh -> Boss : HeadContext -> doBeginRead() -> submit(OP_ACCEPT)

== 2. Accept & Register Child ==
Boss -> SrvCh : OP_ACCEPT -> NioMessageUnsafe.read() -> accept()
SrvCh -> Acceptor : pipeline.fireChannelRead(ChildCh)
Acceptor -> ChildCh : addLast(childHandler) + apply child options
Acceptor -> Worker : childGroup.register(ChildCh)
Worker -> ChildCh : doRegister() -> Selector.register(ch, ops=0)\nruns user ChannelInitializer -> fireChannelActive()
ChildCh -> Worker : HeadContext -> doBeginRead() -> submit(OP_READ)

== 3. Read Data ==
Worker -> ChildCh : OP_READ -> NioByteUnsafe.read() -> ByteBuf\npipeline.fireChannelRead(byteBuf)
@enduml
```

1. **Create & Register**: `ServerBootstrap.bind()` calls `initAndRegister()`, instantiating `NioServerSocketChannel`, adding a `ChannelInitializer` that installs `ServerBootstrapAcceptor`, and registering the channel onto the Boss `EventLoop` with `interestOps = 0`.
2. **Bind & Arm `OP_ACCEPT`**: Once registered, `doBind0()` binds the port on the Boss thread, fires `channelActive()`, and `HeadContext` arms `OP_ACCEPT`.
3. **Accept & Handoff**: When a client connects, Boss's `NioIoHandler` invokes `NioMessageUnsafe.read()`, wraps the accepted socket in a `NioSocketChannel`, and fires it to `ServerBootstrapAcceptor.channelRead()`, which attaches `childHandler` and registers the child onto the Worker `EventLoopGroup`.
4. **Worker I/O**: The chosen Worker `EventLoop` registers the child with its own `Selector`, runs the user's `ChannelInitializer`, fires `channelActive()`, arms `OP_READ`, and handles all future reads and writes for that connection on its single thread.
