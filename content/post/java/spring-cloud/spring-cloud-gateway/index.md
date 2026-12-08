---
title: "Spring Cloud Gateway"
date: 2024-05-29T18:17:39+08:00
categories:
- java
- spring-cloud
tags:
- spring-cloud
- spring-cloud-gateway
keywords:
- spring-cloud-gateway
#thumbnailImage: //example.com/image.jpg
---

In a Spring Cloud cluster, Spring Cloud Gateway serves as the entry point for external traffic. Built on Spring WebFlux and Reactor Netty, it accepts incoming connections, matches each request to a route, runs a chain of filters, and proxies the call to a downstream service inside the cluster.

<!--more-->

---

## 1. Overview

In the reactive gateway (`spring-cloud-gateway-server-webflux`), every request travels through five stages, and the response returns along the same path:

1. **Netty Server** — accepts incoming client connections on Reactor Netty's `HttpServer` (handling HTTP, HTTPS, and WebSocket upgrade handshakes) and hands each request to Spring WebFlux.
2. **Gateway Handler Mapping** — evaluates configured route predicates in order (`RoutePredicateHandlerMapping`) and picks the first matching `Route`, which determines the target URI and route-specific filters.
3. **Gateway Web Handler** — merges `GlobalFilter` beans with the matched route's `GatewayFilter` list (`FilteringWebHandler`), sorts them by order, and kicks off the filter chain.
4. **Filters** — execute in two phases around the downstream call: *pre* logic transforms the request and resolves the outbound URL (including load balancing for `lb://` routes), while *post* logic runs after the inner chain completes to inspect or stream the response.
5. **Netty Client** — forwards the request over pooled connections using Reactor Netty's `HttpClient` (`NettyRoutingFilter` for `http`/`https`, and `WebsocketRoutingFilter` via `ReactorNettyWebSocketClient` for `ws`/`wss`).

Reactor Netty runs on both ends over non-blocking event-loop threads and streams `ByteBuf` chunks with reactive backpressure, the gateway can proxy high-concurrency HTTP and WebSocket traffic without dedicating a thread per connection.

![Client connects through the gateway Netty server to Gateway Handler Mapping, Gateway Web Handler, and the filter chain. The Netty client calls the service, and the response returns along the same path](images/gateway-request-path.svg)

---

## 2. Netty Server and Client

The inbound server is Spring Boot's reactive `WebServer`. The outbound client is the gateway's Reactor Netty `HttpClient`, created in `GatewayAutoConfiguration.NettyConfiguration`.

### 2.1 Netty Server

A gateway application is a reactive web application, so its context is an `AnnotationConfigReactiveWebServerApplicationContext`. That context starts the server defined by `spring-boot-web-server` and implemented by `spring-boot-reactor-netty`. Startup registers the factory, creates the `WebServer` during refresh, and binds the socket from a lifecycle bean. HTTP and WebSocket share that server.

```plantuml
@startuml
top to bottom direction

package "spring-boot-web-server" as BootWebServer {
  interface WebServer {
    + start(): void
    + stop(): void
    + getPort(): int
    + shutDownGracefully(callback): void
    + destroy(): void
  }
  interface WebServerFactory
  interface ReactiveWebServerFactory {
    + getWebServer(httpHandler): WebServer
  }
  interface ConfigurableWebServerFactory {
    + setPort(port): void
    + setAddress(address): void
    + setSsl(ssl): void
    + setHttp2(http2): void
    + setCompression(compression): void
    + setShutdown(shutdown): void
  }
  interface ConfigurableReactiveWebServerFactory
  abstract class AbstractConfigurableWebServerFactory {
    - port: int = 8080
    - address: InetAddress
    - ssl: Ssl
    - http2: Http2
    - compression: Compression
    - shutdown: Shutdown
    + getPort(): int
    + getAddress(): InetAddress
    + getSsl(): Ssl
    + getShutdown(): Shutdown
  }
  abstract class AbstractReactiveWebServerFactory

  class ReactiveWebServerApplicationContextFactory {
    + create(webApplicationType): ConfigurableApplicationContext
  }
  class AnnotationConfigReactiveWebServerApplicationContext
  class ReactiveWebServerApplicationContext {
    - serverManager: WebServerManager
    # onRefresh(): void
    - createWebServer(): void
  }
  class WebServerManager {
    - webServer: WebServer
    - handler: DelayedInitializationHttpHandler
    + start(): void
  }
  class WebServerStartStopLifecycle {
    - weServerManager: WebServerManager
    + start(): void
    + getPhase(): int
  }
}

package "spring-boot-reactor-netty" as BootReactorNetty {
  class NettyReactiveWebServerAutoConfiguration {
    + nettyReactiveWebServerFactory(resourceFactory, routes, customizers): NettyReactiveWebServerFactory
    + nettyWebServerFactoryCustomizer(environment, serverProperties, nettyProperties): NettyReactiveWebServerFactoryCustomizer
  }
  class ReactorResourceFactoryConfiguration {
    + reactorResourceFactory(properties): ReactorResourceFactory
  }
  class ReactorNettyProperties {
    - shutdownQuietPeriod: Duration
  }
  class NettyReactiveWebServerFactory {
    - serverCustomizers: Set<NettyServerCustomizer>
    - routeProviders: List<NettyRouteProvider>
    - lifecycleTimeout: Duration
    - resourceFactory: ReactorResourceFactory
    + getWebServer(httpHandler): WebServer
    - createHttpServer(): HttpServer
    + addServerCustomizers(customizers): void
  }
  class NettyWebServer {
    - httpServer: HttpServer
    - handler: ReactorHttpHandlerAdapter
    - lifecycleTimeout: Duration
    - gracefulShutdown: GracefulShutdown
    - resourceFactory: ReactorResourceFactory
    - disposableServer: DisposableServer
    + start(): void
    + stop(): void
    + getPort(): int
    + shutDownGracefully(callback): void
    ~ startHttpServer(): DisposableServer
  }
  interface NettyServerCustomizer {
    + apply(httpServer): HttpServer
  }
}

BootWebServer -[hidden]down- BootReactorNetty

class ReactorHttpHandlerAdapter {
  - httpHandler: HttpHandler
  + apply(request, response): Mono<Void>
}

package "spring-web" {
  interface HttpHandler {
    + handle(request, response): Mono<Void>
  }
  interface WebHandler {
    + handle(exchange): Mono<Void>
  }
  class WebHandlerDecorator {
    - delegate: WebHandler
    + getDelegate(): WebHandler
    + handle(exchange): Mono<Void>
  }
  class HttpWebHandlerAdapter {
    - sessionManager: WebSessionManager
    - codecConfigurer: ServerCodecConfigurer
    - forwardedHeaderTransformer: ForwardedHeaderTransformer
    + handle(request, response): Mono<Void>
    # createExchange(request, response): ServerWebExchange
  }
  class ReactorResourceFactory {
    - useGlobalResources: boolean = true
    - shutdownQuietPeriod: Duration
    - loopResources: LoopResources
    - connectionProvider: ConnectionProvider
    + start(): void
    + getLoopResources(): LoopResources
  }
}

package "reactor-netty" {
  class ReactorNetty {
    + {static} IO_WORKER_COUNT = "reactor.netty.ioWorkerCount"
    + {static} IO_SELECT_COUNT = "reactor.netty.ioSelectCount"
  }
  interface LoopResources {
    + {static} DEFAULT_IO_WORKER_COUNT
    + {static} DEFAULT_IO_SELECT_COUNT = -1
    + {static} create(prefix): LoopResources
    + onServer(useNative): EventLoopGroup
    + onClient(useNative): EventLoopGroup
  }
  interface ConnectionProvider
  class DefaultLoopResources {
    - selectCount: int
    - workerCount: int
    - serverLoops: EventLoopGroup
    - clientLoops: EventLoopGroup
    + onServer(useNative): EventLoopGroup
    + onClient(useNative): EventLoopGroup
    - cacheNioServerLoops(): EventLoopGroup
  }
  class TcpResources {
    - defaultLoops: LoopResources
  }
  class HttpResources {
    + {static} get(): HttpResources
  }
  class HttpServer {
    + {static} create(): HttpServer
    + handle(handler): HttpServer
    + childObserve(observer): HttpServer
    + configuration(): HttpServerConfig
  }
  class HttpServerBind {
    - {static} INSTANCE: HttpServerBind
    - config: HttpServerConfig
    + bind(): Mono<DisposableServer>
    + configuration(): HttpServerConfig
    # duplicate(): HttpServer
  }
  class TransportConfig {
    - bindAddress: Supplier<SocketAddress>
    - doOnChannelInit: ChannelPipelineConfigurer
    - loopResources: LoopResources
    - observer: ConnectionObserver
    - options: Map
    - preferNative: boolean
    + loopResources(): LoopResources
    + channelInitializer(observer, remote, onServer): ChannelInitializer
    # eventLoopGroup(): EventLoopGroup
    # defaultLoopResources(): LoopResources
    # defaultOnChannelInit(): ChannelPipelineConfigurer
  }
  class ServerTransportConfig {
    - childObserver: ConnectionObserver
    - childOptions: Map
    - maxConnections: int = -1
    + childObserver(): ConnectionObserver
    + childEventLoopGroup(): EventLoopGroup
    # eventLoopGroup(): EventLoopGroup
  }
  class HttpServerConfig {
    - protocols: HttpProtocol[] = HTTP11
    - sslProvider: SslProvider
    - forwardedHeaderHandler: BiFunction
    - http2Settings: Http2SettingsSpec
    - minCompressionSize: int = -1
    # defaultLoopResources(): LoopResources
    # defaultOnChannelInit(): ChannelPipelineConfigurer
  }
  class HttpServerHandle {
    - handler: BiFunction
    + onStateChange(connection, state): void
  }
}

WebServerFactory <|-- ReactiveWebServerFactory
WebServerFactory <|-- ConfigurableWebServerFactory
ConfigurableWebServerFactory <|-- ConfigurableReactiveWebServerFactory
ReactiveWebServerFactory <|-- ConfigurableReactiveWebServerFactory
ConfigurableWebServerFactory <|.. AbstractConfigurableWebServerFactory
AbstractConfigurableWebServerFactory <|-- AbstractReactiveWebServerFactory
ConfigurableReactiveWebServerFactory <|.. AbstractReactiveWebServerFactory
AbstractReactiveWebServerFactory <|--- NettyReactiveWebServerFactory
AnnotationConfigReactiveWebServerApplicationContext --|> ReactiveWebServerApplicationContext
ReactiveWebServerApplicationContextFactory --> AnnotationConfigReactiveWebServerApplicationContext : REACTIVE
NettyReactiveWebServerAutoConfiguration --> NettyReactiveWebServerFactory : 1 register
WebServer <|.. NettyWebServer
ReactiveWebServerApplicationContext --> WebServerManager : 2 createWebServer
WebServerManager --> ReactiveWebServerFactory : 2 getWebServer
WebServerStartStopLifecycle --> WebServerManager : 3 start
WebServerManager --> WebServer : 3 start
NettyReactiveWebServerFactory --> NettyWebServer
NettyReactiveWebServerFactory --> NettyServerCustomizer
NettyReactiveWebServerAutoConfiguration --> ReactorResourceFactoryConfiguration : import
ReactorResourceFactoryConfiguration --> ReactorNettyProperties
ReactorResourceFactoryConfiguration --> ReactorResourceFactory : create
TcpResources ..|> LoopResources
TcpResources ..|> ConnectionProvider
HttpResources --|> TcpResources
LoopResources <|.. DefaultLoopResources
ReactorNetty --> LoopResources : System.getProperty
LoopResources ..> DefaultLoopResources : create(workerCount, selectCount)
DefaultLoopResources --> EventLoopGroup : new MultiThreadIoEventLoopGroup(workerCount)
TcpResources --> DefaultLoopResources : defaultLoops
ReactorResourceFactory --> HttpResources : useGlobalResources
ReactorResourceFactory --> LoopResources : loopResources
ReactorResourceFactory --> ConnectionProvider : connectionProvider
NettyWebServer --> ReactorResourceFactory : runOn(getLoopResources)
NettyWebServer --> ReactorHttpHandlerAdapter
NettyWebServer --> HttpServer : startHttpServer handle()
HttpServer <|-- HttpServerBind
HttpServerBind --> HttpServerConfig
TransportConfig <|-- ServerTransportConfig
ServerTransportConfig <|-- HttpServerConfig
HttpServer --> HttpServerHandle : childObserve
HttpServerHandle ..> ReactorHttpHandlerAdapter : onStateChange subscribes apply()
ReactorHttpHandlerAdapter --> HttpHandler
HttpHandler <|.. HttpWebHandlerAdapter
WebHandler <|.. WebHandlerDecorator
WebHandlerDecorator <|-- HttpWebHandlerAdapter
HttpWebHandlerAdapter --> WebHandler : delegate
@enduml
```

Startup registers the factory, builds an unbound `HttpServer` in `onRefresh`, then binds it from `WebServerStartStopLifecycle` after the event-loop resources exist.

```plantuml
@startuml
participant "SpringApplication" as App
participant "ReactiveWebServerApplicationContext" as Ctx
participant "NettyReactiveWebServerFactory" as Factory
participant "DefaultLifecycleProcessor" as Life
participant "ReactorResourceFactory" as Res
participant "WebServerStartStopLifecycle" as StartStop
participant "WebServerManager" as Manager
participant "NettyWebServer" as Server
participant "HttpServer" as Http

App -> App ++ #D5D8DC : refreshContext()
App -> App ++ #F8C471 : refresh()
App -> Ctx ++ #D6EAF8 : refresh()
Ctx -> Ctx ++ #85C1E9 : onRefresh()
Ctx -> Ctx ++ #5DADE2 : createWebServer()
Ctx -> Ctx ++ #A9CCE3 : getWebServerFactory()
deactivate Ctx
Ctx -> Manager ++ #D2B4DE : WebServerManager()
Manager -> Factory ++ #F9E79F : getWebServer()
Factory -> Http ++ #D5F5E3 : createHttpServer()
deactivate Http
Factory -> Server ++ #F5C6AA : createNettyWebServer()
deactivate Server
deactivate Factory
deactivate Manager
Ctx -> StartStop ++ #FAD7A0 : registerSingleton()
deactivate StartStop
deactivate Ctx
deactivate Ctx
Ctx -> Ctx ++ #ABEBC6 : finishRefresh()
Ctx -> Life ++ #58D68D : onRefresh()
Life -> Life ++ #1E8449 : startBeans()
Life -> Res ++ #F5CBA7 : start()
note over Res : phase 0, HttpResources.get()
deactivate Res
Life -> StartStop ++ #D7BDE2 : start()
StartStop -> Manager ++ #BB8FCE : start()
Manager -> Server ++ #F5B7B1 : start()
Server -> Http ++ #76D7C4 : runOn()
deactivate Http
Server -> Http ++ #E74C3C : bindNow()
deactivate Http
deactivate Server
deactivate Manager
deactivate StartStop
deactivate Life
deactivate Life
deactivate Ctx
deactivate Ctx
deactivate App
deactivate App
@enduml
```

```java
// WebServerManager
// Constructor calls the factory. bindNow is still later, in start().
WebServerManager(ReactiveWebServerApplicationContext applicationContext, ReactiveWebServerFactory factory,
        Supplier<HttpHandler> handlerSupplier, boolean lazyInit) {
    this.applicationContext = applicationContext;
    this.handler = new DelayedInitializationHttpHandler(handlerSupplier, lazyInit);
    this.webServer = factory.getWebServer(this.handler);
}
```

```java
// NettyReactiveWebServerFactory
// Creates the HttpServer and the NettyWebServer. The event loop is not created here.
public WebServer getWebServer(HttpHandler httpHandler) {
    HttpServer httpServer = createHttpServer();
    ReactorHttpHandlerAdapter handlerAdapter = new ReactorHttpHandlerAdapter(httpHandler);
    NettyWebServer webServer = createNettyWebServer(httpServer, handlerAdapter, this.lifecycleTimeout,
            getShutdown());
    webServer.setRouteProviders(this.routeProviders);
    return webServer;
}

private HttpServer createHttpServer() {
    HttpServer server = HttpServer.create().bindAddress(this::getListenAddress);
    Ssl ssl = getSsl();
    if (Ssl.isEnabled(ssl)) {
        server = customizeSslConfiguration(server, ssl);
    }
    if (getCompression() != null && getCompression().getEnabled()) {
        CompressionCustomizer compressionCustomizer = new CompressionCustomizer(getCompression());
        server = compressionCustomizer.apply(server);
    }
    server = configureForwardedHeaders(server.protocol(listProtocols()));
    return applyCustomizers(server);
}

NettyWebServer createNettyWebServer(HttpServer httpServer, ReactorHttpHandlerAdapter handlerAdapter,
        Duration lifecycleTimeout, Shutdown shutdown) {
    return new NettyWebServer(httpServer, handlerAdapter, lifecycleTimeout, shutdown, this.resourceFactory);
}
```

```java
// WebServerManager
void start() {
    this.handler.initializeHandler();
    this.webServer.start();
    this.applicationContext
        .publishEvent(new ReactiveWebServerInitializedEvent(this.webServer, this.applicationContext));
}
```

```java
// NettyWebServer
// handle() stores the handler. runOn() stores LoopResources. bindNow() is the call that creates the event loops and binds.
public void start() {
    if (this.disposableServer == null) {
        this.disposableServer = startHttpServer();
        logger.info(getStartedOnMessage(this.disposableServer));
        startDaemonAwaitThread(this.disposableServer);
    }
}

DisposableServer startHttpServer() {
    HttpServer server = this.httpServer;
    if (this.routeProviders.isEmpty()) {
        server = server.handle(this.handler);
    }
    else {
        server = server.route(this::applyRouteProviders);
    }
    if (this.resourceFactory != null) {
        server = server.runOn(this.resourceFactory.getLoopResources());
    }
    if (this.lifecycleTimeout != null) {
        return server.bindNow(this.lifecycleTimeout);
    }
    return server.bindNow();
}
```

```java
// HttpServer
// Called from startHttpServer before runOn() and bindNow(). Stores HttpServerHandle. No event loop yet.
public final HttpServer handle(
        BiFunction<? super HttpServerRequest, ? super HttpServerResponse, ? extends Publisher<Void>> handler) {
    return childObserve(new HttpServerHandle(handler));
}
```

```java
// ServerTransport
// Called from startHttpServer after handle() and runOn(). bind().block() is what runs ServerTransport.bind().
public final DisposableServer bindNow(Duration timeout) {
    Objects.requireNonNull(timeout, "timeout");
    try {
        return Objects.requireNonNull(bind().block(timeout), "aborted");
    }
    catch (IllegalStateException e) {
        String message = e.getMessage();
        if (message != null && message.contains("blocking read")) {
            throw new IllegalStateException(getClass().getSimpleName() + " couldn't be started within " + timeout.toMillis() + "ms");
        }
        throw e;
    }
}
```

```java
// HttpServerBind
// HttpServer.create() returns this class. bindNow() calls bind(), which checks the protocol and then ServerTransport.bind().
@Override
public Mono<? extends DisposableServer> bind() {
    if (config.sslProvider != null) {
        if ((config._protocols & HttpServerConfig.h2c) == HttpServerConfig.h2c) {
            return Mono.error(new IllegalArgumentException(
                    "Configured H2 Clear-Text protocol with TLS. " +
                            "Use the non Clear-Text H2 protocol via " +
                            "HttpServer#protocol or disable TLS via HttpServer#noSSL())"));
        }
    }
    else if ((config._protocols & HttpServerConfig.h2) == HttpServerConfig.h2) {
        return Mono.error(new IllegalArgumentException(
                "Configured H2 protocol without TLS. " +
                        "Use a Clear-Text H2 protocol via HttpServer#protocol or configure TLS " +
                        "via HttpServer#secure"));
    }
    else if ((config._protocols & HttpServerConfig.h3) == HttpServerConfig.h3) {
        return Mono.error(new IllegalArgumentException(
                "Configured HTTP/3 protocol without TLS. Configure TLS via HttpServer#secure"));
    }
    if ((config._protocols & HttpServerConfig.h3) == HttpServerConfig.h3 && config.maxConnections() > 0) {
        return Mono.error(new UnsupportedOperationException(
                "maxConnections is not supported for HTTP/3 protocol. " +
                        "Connection limiting is only supported for TCP-based protocols (HTTP/1.1 and HTTP/2)."));
    }
    return super.bind();
}
```

```java
// ServerTransport
// childEventLoopGroup() is reached from here, not from handle(). The accept loop is chosen later, in TransportConnector.bind().
public Mono<? extends DisposableServer> bind() {
    CONF config = configuration();
    Supplier<? extends SocketAddress> bindAddress = config.bindAddress();
    Mono<? extends DisposableServer> mono = Mono.create(sink -> {
        SocketAddress local = Objects.requireNonNull(bindAddress.get(), "Bind Address supplier returned null");
        // domain-socket bind is omitted; an HTTP server uses the TCP acceptor below
        boolean isDomainSocket = false;
        DisposableBind disposableServer = new InetDisposableBind(sink, config, local);
        ConnectionObserver childObs =
                new ChildObserver(config.defaultChildObserver().then(config.childObserver()));
        ChannelInitializer<Channel> channelInitializer = config.channelInitializer(childObs, null, true);
        Acceptor acceptor = new Acceptor(config.childEventLoopGroup(), channelInitializer,
                config.childOptions, config.childAttrs, isDomainSocket, config.maxConnections);
        channelInitializer = new AcceptorInitializer(acceptor);
        TransportConnector.bind(config, channelInitializer, local, isDomainSocket)
                .subscribe(disposableServer);
    });
    return mono;
}
```

```java
// ServerTransportConfig
// Called from ServerTransport.bind(). childEventLoopGroup() is the worker group. eventLoopGroup() is the accept loop.
final EventLoopGroup childEventLoopGroup() {
    return loopResources().onServer(isPreferNative());
}

protected final EventLoopGroup eventLoopGroup() {
    return loopResources().onServerSelect(isPreferNative());
}
```

```java
// DefaultLoopResources
// First bindNow() creates the EventLoopGroup. The constructor only stored empty references.
public EventLoopGroup onServer(boolean useNative) {
    if (useNative && LoopResources.hasNativeSupport()) {
        return cacheNativeServerLoops();
    }
    return cacheNioServerLoops();
}

public EventLoopGroup onServerSelect(boolean useNative) {
    if (useNative && LoopResources.hasNativeSupport()) {
        return cacheNativeSelectLoops();
    }
    return cacheNioSelectLoops();
}

// selectCount -1 aliases serverSelectLoops to serverLoops, so the selector reuses the worker group.
EventLoopGroup cacheNioSelectLoops() {
    if (serverSelectLoops == serverLoops) {
        return cacheNioServerLoops();
    }
    EventLoopGroup eventLoopGroup = serverSelectLoops.get();
    if (eventLoopGroup == null) {
        EventLoopGroup newEventLoopGroup = new MultiThreadIoEventLoopGroup(selectCount,
                threadFactory(this, "select-nio"), NioIoHandler.newFactory());
        serverSelectLoops.compareAndSet(null, newEventLoopGroup);
        eventLoopGroup = serverSelectLoops.get();
    }
    return eventLoopGroup;
}

EventLoopGroup cacheNioServerLoops() {
    EventLoopGroup eventLoopGroup = serverLoops.get();
    if (eventLoopGroup == null) {
        EventLoopGroup newEventLoopGroup = new MultiThreadIoEventLoopGroup(workerCount,
                threadFactory(this, "nio"), NioIoHandler.newFactory());
        serverLoops.compareAndSet(null, newEventLoopGroup);
        eventLoopGroup = serverLoops.get();
    }
    return eventLoopGroup;
}
```

```java
// TransportConnector
// eventLoopGroup() is onServerSelect(). next() picks the accept loop. Register first, then channel.bind().
public static Mono<Channel> bind(TransportConfig config, ChannelInitializer<Channel> channelInitializer,
        SocketAddress bindAddress, boolean isDomainSocket) {
    return doInitAndRegister(config, channelInitializer, isDomainSocket, config.eventLoopGroup().next())
        .flatMap(channel -> {
            MonoChannelPromise promise = new MonoChannelPromise(channel);
            channel.eventLoop().execute(() -> channel.bind(bindAddress, promise.unvoid()));
            return promise;
        });
}

// Registers the server channel on that event loop.
static Mono<Channel> doInitAndRegister(TransportConfig config, ChannelInitializer<Channel> channelInitializer,
        boolean isDomainSocket, EventLoop eventLoop) {
    ChannelFactory<? extends Channel> channelFactory = config.connectionFactory(config.eventLoopGroup(), isDomainSocket);
    Channel channel = channelFactory.newChannel();
    channel.pipeline().addLast(channelInitializer);
    setChannelOptions(channel, config.options, isDomainSocket);
    setAttributes(channel, config.attrs);
    MonoChannelPromise monoChannelPromise = new MonoChannelPromise(channel);
    channel.unsafe().register(eventLoop, monoChannelPromise);
    return monoChannelPromise;
}
```

```java
// AbstractChannel.AbstractUnsafe
// Stores the accept loop on the channel, then runs register0 on that loop.
public final void register(EventLoop eventLoop, final ChannelPromise promise) {
    if (isRegistered()) {
        promise.setFailure(new IllegalStateException("registered to an event loop already"));
        return;
    }
    if (!isCompatible(eventLoop)) {
        promise.setFailure(
                new IllegalStateException("incompatible event loop type: " + eventLoop.getClass().getName()));
        return;
    }
    AbstractChannel.this.eventLoop = eventLoop;
    if (eventLoop.inEventLoop()) {
        register0(promise);
    } else {
        eventLoop.execute(() -> register0(promise));
    }
}

// doRegister(registerPromise) is the hook that adds the channel to the selector.
private void register0(ChannelPromise promise) {
    if (!promise.setUncancellable() || !ensureOpen(promise)) {
        return;
    }
    ChannelPromise registerPromise = newPromise();
    boolean firstRegistration = neverRegistered;
    registerPromise.addListener(future -> {
        if (future.isSuccess()) {
            neverRegistered = false;
            registered = true;
            pipeline.invokeHandlerAddedIfNeeded();
            safeSetSuccess(promise);
            pipeline.fireChannelRegistered();
            if (isActive() && firstRegistration) {
                pipeline.fireChannelActive();
            }
        }
    });
    doRegister(registerPromise);
}
```

```java
// AbstractChannel
// Deprecated no-arg hook. It is empty. NIO does not use it.
@Deprecated
protected void doRegister() throws Exception {
    // NOOP
}

// Default implementation only calls the empty hook. AbstractNioChannel overrides this.
protected void doRegister(ChannelPromise promise) {
    try {
        doRegister();
    } catch (Throwable cause) {
        promise.setFailure(cause);
        return;
    }
    promise.setSuccess();
}
```

```java
// AbstractNioChannel
// unsafe() is AbstractNioUnsafe, which implements NioIoHandle. selectableChannel() is the ServerSocketChannel.
protected void doRegister(ChannelPromise promise) {
    assert registration == null;
    ((IoEventLoop) eventLoop()).register((AbstractNioUnsafe) unsafe()).addListener(f -> {
        if (f.isSuccess()) {
            registration = (IoRegistration) f.getNow();
            promise.setSuccess();
        } else {
            promise.setFailure(f.cause());
        }
    });
}
```

```java
// SingleThreadIoEventLoop
// NioEventLoop is this class. registerForIo0 runs on the event-loop thread.
public final Future<IoRegistration> register(final IoHandle handle) {
    Promise<IoRegistration> promise = newPromise();
    if (inEventLoop()) {
        registerForIo0(handle, promise);
    } else {
        execute(() -> registerForIo0(handle, promise));
    }
    return promise;
}

private void registerForIo0(final IoHandle handle, Promise<IoRegistration> promise) {
    assert inEventLoop();
    final IoRegistration registration;
    try {
        registration = ioHandler.register(handle);
    } catch (Exception e) {
        promise.setFailure(e);
        return;
    }
    numRegistrations.incrementAndGet();
    promise.setSuccess(new IoRegistrationWrapper(registration));
}
```

```java
// NioIoHandler
// Interest is NioIoOps.NONE here. OP_ACCEPT is added later by doBeginRead after the channel is active.
// The source retries once if Selector.register throws CancelledKeyException.
public IoRegistration register(IoHandle handle) throws Exception {
    NioIoHandle nioHandle = nioHandle(handle);
    NioIoOps ops = NioIoOps.NONE;
    IoRegistration registration = new DefaultNioRegistration(executor, nioHandle, ops, unwrappedSelector());
    handle.registered();
    return registration;
}

// This register call is java.nio.channels.SelectableChannel.register. The channel is now on this loop's Selector.
DefaultNioRegistration(ThreadAwareExecutor executor, NioIoHandle handle, NioIoOps initialOps, Selector selector)
        throws IOException {
    this.handle = handle;
    key = handle.selectableChannel().register(selector, initialOps.value, this);
}
```

### 2.2 Netty Client

`GatewayAutoConfiguration.NettyConfiguration` builds one outbound `HttpClient` for HTTP and WebSocket. Startup creates `HttpClientFactory`, and `afterPropertiesSet()` calls `createInstance()`, which builds the connection pool and `HttpClientConnect`. No client event loop and no channel exist yet. A later request subscribes this client, which is request handling.

```plantuml
@startuml
top to bottom direction

class GatewayAutoConfiguration

class NettyConfiguration {
  + gatewayHttpClientFactory(...): HttpClientFactory
  + httpClientProperties(): HttpClientProperties
  + httpClientSslConfigurer(...): HttpClientSslConfigurer
}

class HttpClientFactory {
  # properties: HttpClientProperties
  # sslConfigurer: HttpClientSslConfigurer
  # customizers: List<HttpClientCustomizer>
  + afterPropertiesSet(): void
  # createInstance(): HttpClient
  # buildConnectionProvider(properties): ConnectionProvider
}

class HttpClientProperties {
  - connectTimeout: Integer
  - responseTimeout: Duration
  - pool: Pool = ELASTIC
  - ssl: Ssl
  - wiretap: boolean
  - compression: boolean
}

class HttpClientSslConfigurer {
  + configureSsl(client): HttpClient
}

interface HttpClientCustomizer {
  + customize(httpClient): HttpClient
}

class ConnectionProvider {
  + {static} newConnection(): ConnectionProvider
  + {static} builder(name): Builder
}

class HttpClient {
  + {static} create(connectionProvider): HttpClient
}

class HttpClientConnect {
  - config: HttpClientConfig
}

class HttpClientConfig {
  - protocols: HttpProtocol[]
  - sslProvider: SslProvider
  - responseTimeout: Duration
  - connectionProvider: ConnectionProvider
}

GatewayAutoConfiguration +-- NettyConfiguration
GatewayAutoConfiguration -[hidden]down- NettyConfiguration
NettyConfiguration --> HttpClientFactory : gatewayHttpClientFactory()
NettyConfiguration --> HttpClientProperties
NettyConfiguration --> HttpClientSslConfigurer
HttpClientFactory --> HttpClientProperties
HttpClientFactory --> HttpClientSslConfigurer
HttpClientFactory --> HttpClientCustomizer
HttpClientFactory --> ConnectionProvider : buildConnectionProvider()
HttpClientFactory --> HttpClient : createInstance()
HttpClient <|-- HttpClientConnect
HttpClient -[hidden]down- HttpClientConnect
HttpClientConnect --> HttpClientConfig
HttpClientConfig --> ConnectionProvider
@enduml
```

`gatewayHttpClientFactory()` only returns the factory. Because the factory is a singleton, `afterPropertiesSet()` calls `createInstance()` during bean initialization. That method builds the pool, then `HttpClient.create()` returns `HttpClientConnect`. `onClient()` is not called, so the client event loop is still absent.

```plantuml
@startuml
participant "NettyConfiguration" as Cfg
participant "HttpClientFactory" as Factory
participant "ConnectionProvider" as Pool
participant "HttpClientConnect" as Client

Cfg -> Factory ++ #F9E79F : gatewayHttpClientFactory()
deactivate Factory
Factory -> Factory ++ #FDEBD0 : afterPropertiesSet()
Factory -> Factory ++ #F8C471 : createInstance()
Factory -> Pool ++ #F5CBA7 : buildConnectionProvider()
deactivate Pool
Factory -> Client ++ #D5F5E3 : HttpClient.create()
note over Client : HttpClientConnect. No event loop, no channel.
deactivate Client
deactivate Factory
deactivate Factory
@enduml
```

```java
// GatewayAutoConfiguration.NettyConfiguration
// The bean object is HttpClientFactory. createInstance() is not called in this method.
@Bean
@ConditionalOnMissingBean({ HttpClient.class, HttpClientFactory.class })
public HttpClientFactory gatewayHttpClientFactory(HttpClientProperties properties,
        ServerProperties serverProperties, List<HttpClientCustomizer> customizers,
        HttpClientSslConfigurer sslConfigurer) {
    return new HttpClientFactory(properties, serverProperties, sslConfigurer, customizers);
}
```

```java
// AbstractFactoryBean
// singleton defaults to true, so afterPropertiesSet calls createInstance during factory initialization.
// Later getObject() returns that instance and does not call createInstance again.
public void afterPropertiesSet() {
    if (isSingleton()) {
        this.initialized = true;
        this.singletonInstance = createInstance();
    }
}

public final T getObject() {
    if (isSingleton()) {
        return (this.initialized ? this.singletonInstance : getEarlySingletonInstance());
    }
    else {
        return createInstance();
    }
}
```

```java
// HttpClientFactory
// First line builds the pool. HttpClient.create returns HttpClientConnect. No channel yet.
protected HttpClient createInstance() {
    ConnectionProvider connectionProvider = buildConnectionProvider(properties);

    HttpClient httpClient = HttpClient.create(connectionProvider)
        .httpResponseDecoder(this::httpResponseDecoder);

    if (serverProperties.getHttp2().isEnabled()) {
        httpClient = httpClient.protocol(HttpProtocol.HTTP11, HttpProtocol.H2);
    }

    if (properties.getConnectTimeout() != null) {
        httpClient = httpClient.option(ChannelOption.CONNECT_TIMEOUT_MILLIS, properties.getConnectTimeout());
    }

    httpClient = configureProxy(httpClient);
    httpClient = configureSsl(httpClient);

    if (properties.isWiretap()) {
        httpClient = httpClient.wiretap(true);
    }

    if (properties.isCompression()) {
        httpClient = httpClient.compress(true);
    }

    httpClient = applyCustomizers(httpClient);
    return httpClient;
}
```

```java
// HttpClientFactory
// Called from createInstance. ELASTIC is the default. FIXED caps the pool. DISABLED opens a connection per call.
protected ConnectionProvider buildConnectionProvider(HttpClientProperties properties) {
    HttpClientProperties.Pool pool = properties.getPool();

    ConnectionProvider connectionProvider;
    if (pool.getType() == DISABLED) {
        connectionProvider = ConnectionProvider.newConnection();
    }
    else {
        ConnectionProvider.Builder builder = ConnectionProvider.builder(pool.getName());
        if (pool.getType() == FIXED) {
            builder.maxConnections(pool.getMaxConnections())
                .pendingAcquireMaxCount(-1)
                .pendingAcquireTimeout(Duration.ofMillis(pool.getAcquireTimeout()));
        }
        else {
            builder.maxConnections(Integer.MAX_VALUE)
                .pendingAcquireTimeout(Duration.ofMillis(0))
                .pendingAcquireMaxCount(-1);
        }

        if (pool.getMaxIdleTime() != null) {
            builder.maxIdleTime(pool.getMaxIdleTime());
        }
        if (pool.getMaxLifeTime() != null) {
            builder.maxLifeTime(pool.getMaxLifeTime());
        }
        builder.evictInBackground(pool.getEvictionInterval());
        builder.metrics(pool.isMetrics());

        if (pool.getLeasingStrategy() == FIFO) {
            builder.fifo();
        }
        else {
            builder.lifo();
        }

        connectionProvider = builder.build();
    }
    return connectionProvider;
}
```

```java
// HttpClient
// Called from createInstance. The pool is wrapped. onClient() is not called, so the client event loop does not exist yet.
public static HttpClient create(ConnectionProvider connectionProvider) {
    return new HttpClientConnect(new HttpConnectionProvider(connectionProvider));
}
```

---

## 3. Request handling

Handling a request spans the full path from the inbound server handle to the outbound client connection and back:

1. **Server handle entry**: when the Netty server receives an HTTP request, its registered server handle invokes the WebFlux handler pipeline to build a reactive `Mono` for the request.
2. **Lazy assembly (no eager execution)**: building that `Mono` does not execute any web filter, route predicate, gateway filter, or downstream client connection in advance. Each layer wraps the next step in a deferred `Mono` (`Mono.defer`) or an unsubscribed publisher, so pre-processing, post-processing (`.then(...)`), and outbound forwarding are composed as a description only.
3. **Single subscription drives the pipeline**: once the server handle calls `subscribe()` on that top-level `Mono`, execution flows through the pipeline on demand:
   - **Route mapping** evaluates configured route predicates in order and selects the first matching route.
   - **Filter chain execution** merges global filters and route-specific filters by order and steps through them lazily, one deferred hop at a time.
   - **Client connection and response write**: pre-filters run on the way down until the routing filter subscribes the outbound client call, acquiring a client channel and sending the request; once downstream status and headers arrive, the inner chain completes and post-filters unwind to stream the response body back onto the server channel.

The subsections below trace each stage in detail: server handle registration, route mapping, and filter chain execution.

### 3.1 Server Handle Register

`HttpServer.handle()` does not put the handler on an event loop. `childObserve(new HttpServerHandle(handler))` only stores that observer on the server configuration.

`bindNow()` is what ties it to the loops. `ServerTransport.bind()` wraps the stored observer in a `ChildObserver` and builds a child `ChannelInitializer` that closes over it. An `Acceptor` is created with `childEventLoopGroup()`, which is `LoopResources.onServer()` (the worker group). The server channel itself is registered on `eventLoopGroup()`, which is `LoopResources.onServerSelect()` (the accept loop). Once that registration runs, `AcceptorInitializer` does `eventLoop().execute(() -> pipeline.addLast(acceptor))`, so new connections are accepted on the select loop.

The handler reaches a worker event loop when a connection is accepted. `Acceptor.channelRead`, still on the select loop, adds the child initializer and calls `childGroup.register(child)`. That `register` runs on one worker event loop, and Netty then calls `TransportChannelInitializer.initChannel` on that same loop. `initChannel` adds `ChannelOperationsHandler` (`ReactiveBridge`) with `HttpServerHandle` as its `listener`, and the HTTP codec (`HttpTrafficHandler`) keeps the same listener. From then on, inbound events for that connection, including `REQUEST_RECEIVED`, are delivered by that worker event loop. `onStateChange` calls `apply()`, which returns a `Mono` that has not run. `mono.subscribe()` is the entry that runs it.

```plantuml
@startuml
top to bottom direction

class HttpHandlerAutoConfiguration

class AnnotationConfig {
  - applicationContext: ApplicationContext
  + httpHandler(props, customizers): HttpHandler
}

class WebServerManager {
  - applicationContext: ReactiveWebServerApplicationContext
  - handler: DelayedInitializationHttpHandler
  - webServer: WebServer
  ~ start(): void
}

class DelayedInitializationHttpHandler {
  - handlerSupplier: Supplier<HttpHandler>
  - lazyInit: boolean
  - delegate: HttpHandler
  + handle(request, response): Mono<Void>
  ~ initializeHandler(): void
  ~ getHandler(): HttpHandler
}

class NettyWebServer {
  - httpServer: HttpServer
  - handler: ReactorHttpHandlerAdapter
  - resourceFactory: ReactorResourceFactory
  - disposableServer: DisposableServer
  - routeProviders: List<NettyRouteProvider>
  + start(): void
  ~ startHttpServer(): DisposableServer
}

class ServerTransport {
  + configuration(): ServerTransportConfig
  + childObserve(observer): T
  + bind(): Mono<DisposableServer>
  + bindNow(): DisposableServer
}

class HttpServer {
  + {static} create(): HttpServer
  + handle(handler): HttpServer
  + configuration(): HttpServerConfig
}

class HttpServerBind {
  - {static} INSTANCE: HttpServerBind
  - config: HttpServerConfig
  + bind(): Mono<DisposableServer>
  + configuration(): HttpServerConfig
  # duplicate(): HttpServer
}

class TransportConfig {
  - bindAddress: Supplier<SocketAddress>
  - doOnChannelInit: ChannelPipelineConfigurer
  - loopResources: LoopResources
  - observer: ConnectionObserver
  - options: Map
  - preferNative: boolean
  + loopResources(): LoopResources
  + channelInitializer(observer, remote, onServer): ChannelInitializer
  # eventLoopGroup(): EventLoopGroup
  # defaultLoopResources(): LoopResources
  # defaultOnChannelInit(): ChannelPipelineConfigurer
}

class ServerTransportConfig {
  - childObserver: ConnectionObserver
  - childOptions: Map
  - maxConnections: int = -1
  + childObserver(): ConnectionObserver
  + childEventLoopGroup(): EventLoopGroup
  # eventLoopGroup(): EventLoopGroup
}

class HttpServerConfig {
  - protocols: HttpProtocol[] = HTTP11
  - sslProvider: SslProvider
  - forwardedHeaderHandler: BiFunction
  - http2Settings: Http2SettingsSpec
  - minCompressionSize: int = -1
  # defaultLoopResources(): LoopResources
  # defaultOnChannelInit(): ChannelPipelineConfigurer
}

interface LoopResources {
  + onServer(useNative): EventLoopGroup
  + onServerSelect(useNative): EventLoopGroup
}

interface ConnectionObserver {
  + {static} emptyListener(): ConnectionObserver
  + onStateChange(connection, newState): void
  + onUncaughtException(connection, error): void
  + then(other): ConnectionObserver
}

class ChildObserver {
  - childObs: ConnectionObserver
  + onStateChange(connection, newState): void
  + onUncaughtException(connection, error): void
}

class Acceptor {
  - childGroup: EventLoopGroup
  - childHandler: ChannelHandler
  - maxConnections: int
  + channelRead(ctx, msg): void
}

class AcceptorInitializer {
  - acceptor: Acceptor
  + initChannel(ch): void
}

class TransportConnector {
  + {static} bind(config, initializer, address, isDomainSocket): Mono<Channel>
  + {static} doInitAndRegister(config, initializer, isDomainSocket, eventLoop): Mono<Channel>
}

class TransportChannelInitializer {
  - config: TransportConfig
  - connectionObserver: ConnectionObserver
  - onServer: boolean
  # initChannel(channel): void
}

class ChannelOperations {
  - listener: ConnectionObserver
  + listener(): ConnectionObserver
  + onInboundNext(ctx, msg): void
  + {static} addReactiveBridge(ch, opsFactory, listener): void
}

class ChannelOperationsHandler {
  - listener: ConnectionObserver
  - opsFactory: OnSetup
  + channelActive(ctx): void
  + channelRead(ctx, msg): void
}

class EventLoopGroup {
  + next(): EventLoop
  + register(channel): ChannelFuture
}

class HttpServerHandle {
  - handler: BiFunction
  + onStateChange(connection, newState): void
}

class HttpServerOperations {
  + onInboundNext(ctx, msg): void
  ~ handleDefaultHttpRequest(ctx): void
}

class ReactorHttpHandlerAdapter {
  - httpHandler: HttpHandler
  + apply(request, response): Mono<Void>
}

interface HttpHandler {
  + handle(request, response): Mono<Void>
}

HttpHandlerAutoConfiguration +-- AnnotationConfig
AnnotationConfig ..> HttpHandler
WebServerManager +-- DelayedInitializationHttpHandler
HttpHandler <|.. DelayedInitializationHttpHandler
WebServerManager --> NettyWebServer
NettyWebServer --> ReactorHttpHandlerAdapter
ReactorHttpHandlerAdapter --> DelayedInitializationHttpHandler
NettyWebServer --> HttpServer

ServerTransport <|-- HttpServer
HttpServer <|-- HttpServerBind
HttpServerBind --> HttpServerConfig
ServerTransportConfig <|-- HttpServerConfig
TransportConfig <|-- ServerTransportConfig
ServerTransportConfig --> ConnectionObserver : childObserver
ServerTransportConfig --> LoopResources
LoopResources --> EventLoopGroup

ConnectionObserver <|.. ChildObserver
ConnectionObserver <|.. HttpServerHandle
ConnectionObserver -[hidden]down- ChildObserver
ConnectionObserver -[hidden]down- HttpServerHandle
ServerTransport --> ChildObserver
ChildObserver --> HttpServerHandle
ServerTransport --> Acceptor
Acceptor --> AcceptorInitializer
Acceptor --> TransportChannelInitializer
Acceptor --> EventLoopGroup : register(child)
TransportConnector --> EventLoopGroup : register(server channel)
TransportChannelInitializer --> ChannelOperationsHandler
ChannelOperations <|-- HttpServerOperations
ChannelOperationsHandler --> ChildObserver

HttpServerOperations ..> HttpServerHandle : REQUEST_RECEIVED
HttpServerHandle --> ReactorHttpHandlerAdapter
@enduml
```

```plantuml
@startuml
participant "WebServerManager" as Manager
participant "NettyWebServer" as Server
participant "HttpServer" as Http
participant "ServerTransport" as Bind
participant "Select event loop\nonServerSelect()" as SelectLoop
participant "Acceptor" as Acceptor
participant "Worker event loop\nonServer()" as Worker
participant "TransportChannelInitializer" as Init
participant "ChannelOperationsHandler" as Bridge
participant "HttpServerHandle" as Handle
participant "HttpServerOperations" as Ops
participant "ReactorHttpHandlerAdapter" as Adapter

== handler register ==
Manager -> Server ++ #F5B7B1 : start()
Server -> Http ++ #76D7C4 : handle(ReactorHttpHandlerAdapter)
Http -> Http : childObserve(new HttpServerHandle)
note right of Http : stored on the server config\nnot on an event loop yet
deactivate Http
Server -> Http ++ #A3E4D7 : bindNow()
Http -> Bind ++ #85C1E9 : bind()
note right of Bind
  ChildObserver(HttpServerHandle)
  Acceptor(childEventLoopGroup = onServer())
end note
Bind -> SelectLoop ++ #F5CBA7 : doInitAndRegister()\nregister(server channel)
SelectLoop -> Acceptor ++ #D7BDE2 : eventLoop.execute(addLast(acceptor))
deactivate Acceptor
deactivate SelectLoop
deactivate Bind
deactivate Http
deactivate Server

Acceptor -> Worker ++ #E74C3C : channelRead()\nchildGroup.register(child)
Worker -> Init ++ #48C9B0 : channelRegistered()\ninitChannel()
Init -> Bridge ++ #1ABC9C : addReactiveBridge(child, listener)
note over Bridge : listener is HttpServerHandle\ninstalled on this worker loop
deactivate Bridge
note over Init : HttpTrafficHandler keeps the same listener
deactivate Init
deactivate Worker

== handler call ==
Ops -> Handle ++ #5DADE2 : onStateChange(REQUEST_RECEIVED)
note right of Handle : delivered by the worker event loop
Handle -> Adapter ++ #F4D03F : apply(ops, ops)
note over Adapter : returns Mono\nhandler is not run
deactivate Adapter
Handle -> Handle ++ #AF7AC5 : mono.subscribe(disposeSubscriber())
note over Handle : subscribe is the entry that runs the handler
deactivate Handle
deactivate Handle
@enduml
```

```java
// WebServerManager
// Resolves the HttpHandler, then starts the server that registers it.
void start() {
    this.handler.initializeHandler();
    this.webServer.start();
    this.applicationContext
        .publishEvent(new ReactiveWebServerInitializedEvent(this.webServer, this.applicationContext));
}

// WebServerManager.DelayedInitializationHttpHandler
void initializeHandler() {
    this.delegate = this.lazyInit ? new LazyHttpHandler(this.handlerSupplier) : this.handlerSupplier.get();
}
```

```java
// NettyWebServer
// handle() registers HttpServerHandle. The channel is bound after that.
DisposableServer startHttpServer() {
    HttpServer server = this.httpServer;
    if (this.routeProviders.isEmpty()) {
        server = server.handle(this.handler);
    }
    else {
        server = server.route(this::applyRouteProviders);
    }
    if (this.lifecycleTimeout != null) {
        return server.bindNow(this.lifecycleTimeout);
    }
    return server.bindNow();
}

// HttpServer
// Stores HttpServerHandle as the child ConnectionObserver. This does not touch an event loop.
public final HttpServer handle(
        BiFunction<? super HttpServerRequest, ? super HttpServerResponse, ? extends Publisher<Void>> handler) {
    Objects.requireNonNull(handler, "handler");
    return childObserve(new HttpServerHandle(handler));
}
```

```java
// ServerTransport
// bind() closes the stored observer into the child initializer and the acceptor.
// The server channel is registered on the select loop; accepted channels use the worker group.
public Mono<? extends DisposableServer> bind() {
    CONF config = configuration();
    // bind address resolution omitted
    ConnectionObserver childObs =
            new ChildObserver(config.defaultChildObserver().then(config.childObserver()));
    ChannelInitializer<Channel> channelInitializer = config.channelInitializer(childObs, null, true);
    if (!config.channelType(isDomainSocket).equals(DatagramChannel.class)) {
        Acceptor acceptor = new Acceptor(config.childEventLoopGroup(), channelInitializer,
                config.childOptions, config.childAttrs, isDomainSocket,
                config.maxConnections);
        channelInitializer = new AcceptorInitializer(acceptor);
    }
    TransportConnector.bind(config, channelInitializer, local, isDomainSocket)
                      .subscribe(disposableServer);
}

// ServerTransportConfig
// Accept loop vs worker group. Both come from the same LoopResources.
final EventLoopGroup eventLoopGroup() {
    return loopResources().onServerSelect(isPreferNative());
}

final EventLoopGroup childEventLoopGroup() {
    return loopResources().onServer(isPreferNative());
}
```

```java
// TransportConnector
// eventLoop is config.eventLoopGroup().next(): one select loop.
static Mono<Channel> doInitAndRegister(
        TransportConfig config,
        ChannelInitializer<Channel> channelInitializer,
        boolean isDomainSocket,
        EventLoop eventLoop) {
    ChannelFactory<? extends Channel> channelFactory = config.connectionFactory(config.eventLoopGroup(), isDomainSocket);
    Channel channel = null;
    try {
        channel = channelFactory.newChannel();
        if (channelInitializer instanceof ServerTransport.AcceptorInitializer) {
            ((ServerTransport.AcceptorInitializer) channelInitializer).acceptor.enableAutoReadTask(channel);
        }
        channel.pipeline().addLast(channelInitializer);
        setChannelOptions(channel, config.options, isDomainSocket);
        setAttributes(channel, config.attrs);
    }
    catch (Throwable t) {
        if (channel != null) {
            channel.unsafe().closeForcibly();
        }
        return Mono.error(t);
    }
    MonoChannelPromise monoChannelPromise = new MonoChannelPromise(channel);
    channel.unsafe().register(eventLoop, monoChannelPromise);
    return monoChannelPromise;
}

// ServerTransport.AcceptorInitializer
// Registration of the server channel runs this on the select event loop.
public void initChannel(final Channel ch) {
    ch.eventLoop().execute(() -> ch.pipeline().addLast(acceptor));
}
```

```java
// ServerTransport.Acceptor
// channelRead runs on the select loop. register(child) moves the connection onto a worker loop.
public void channelRead(ChannelHandlerContext ctx, Object msg) {
    final Channel child = (Channel) msg;
    // max-connection accounting omitted
    child.pipeline().addLast(childHandler);
    TransportConnector.setChannelOptions(child, childOptions, isDomainSocket);
    TransportConnector.setAttributes(child, childAttrs);
    try {
        childGroup.register(child).addListener((ChannelFutureListener) future -> {
            if (!future.isSuccess()) {
                forceClose(child, future.cause());
            }
        });
    }
    catch (Throwable t) {
        forceClose(child, t);
    }
}
```

```java
// TransportConfig.TransportChannelInitializer
// Called on the worker event loop from ChannelInitializer.channelRegistered.
// connectionObserver is the ChildObserver that holds HttpServerHandle.
protected void initChannel(Channel channel) {
    ChannelPipeline pipeline = channel.pipeline();
    // metrics and logging handlers omitted
    ChannelOperations.addReactiveBridge(channel, config.channelOperationsProvider(), connectionObserver);
    config.defaultOnChannelInit()
          .then(config.doOnChannelInit)
          .onChannelInit(connectionObserver, channel, remoteAddress);
    pipeline.remove(this);
}

// ChannelOperations
// The listener stays on this channel. Later I/O for the channel is dispatched by its event loop.
public static void addReactiveBridge(Channel ch, OnSetup opsFactory, ConnectionObserver listener) {
    ch.pipeline()
      .addLast(NettyPipeline.ReactiveBridge, new ChannelOperationsHandler(opsFactory, listener));
}
```

```java
// HttpServerOperations
// Request entry. The listener registered above is HttpServerHandle.
void handleDefaultHttpRequest(ChannelHandlerContext ctx) {
    startReadTimeout(ctx);
    try {
        listener().onStateChange(this, HttpServerState.REQUEST_RECEIVED);
    }
    catch (Exception e) {
        onInboundError(e);
    }
}

// HttpServer.HttpServerHandle
// apply() only returns the Mono. subscribe() is the entry that runs it.
public void onStateChange(Connection connection, State newState) {
    if (newState == HttpServerState.REQUEST_RECEIVED) {
        HttpServerOperations ops = (HttpServerOperations) connection;
        Publisher<Void> publisher = handler.apply(ops, ops);
        Mono<Void> mono = Mono.deferContextual(ctx -> {
            ops.currentContext = Context.of(ctx);
            return Mono.fromDirect(publisher);
        });
        mono.subscribe(ops.disposeSubscriber());
    }
}
```

```java
// ReactorHttpHandlerAdapter
// Entry from the server handle into HttpHandler. Returns the Mono and does not subscribe it.
public Mono<Void> apply(HttpServerRequest reactorRequest, HttpServerResponse reactorResponse) {
    NettyDataBufferFactory bufferFactory = new NettyDataBufferFactory(reactorResponse.alloc());
    try {
        ReactorServerHttpRequest request = new ReactorServerHttpRequest(reactorRequest, bufferFactory);
        ServerHttpResponse response = new ReactorServerHttpResponse(reactorResponse, bufferFactory);

        if (request.getMethod() == HttpMethod.HEAD) {
            response = new HttpHeadResponseDecorator(response);
        }

        return this.httpHandler.handle(request, response)
                .doOnError(ex -> logger.trace(request.getLogPrefix() + "Failed to complete: " + ex.getMessage()))
                .doOnSuccess(aVoid -> logger.trace(request.getLogPrefix() + "Handling completed"));
    }
    catch (URISyntaxException ex) {
        if (logger.isDebugEnabled()) {
            logger.debug("Failed to get request URI: " + ex.getMessage());
        }
        reactorResponse.status(HttpResponseStatus.BAD_REQUEST);
        return Mono.empty();
    }
}
```

### 3.2 Route Map

Once `HttpServerHandle` subscribes and `DefaultWebFilterChain` finishes running `WebFilter`s, `DispatcherHandler.handle` queries each `HandlerMapping` in order and keeps the first match. `RoutePredicateHandlerMapping` runs at default order `1` (`spring.cloud.gateway.server.webflux.handler-mapping.order`, so mappings with lower order take precedence). It reads routes sorted by `Route.order` from `CachingRouteLocator` / `RouteDefinitionRouteLocator`, tests each route's combined `AsyncPredicate` (short-circuiting on the first `false`), saves the winning `Route` under `GATEWAY_ROUTE_ATTR`, and returns the gateway `FilteringWebHandler`.

```plantuml
@startuml
top to bottom direction

class DispatcherHandler {
  - handlerMappings: List<HandlerMapping>
  + handle(exchange): Mono<Void>
}

interface HandlerMapping {
  + getHandler(exchange): Mono<Object>
}

abstract class AbstractHandlerMapping {
  + getHandler(exchange): Mono<Object>
  # getHandlerInternal(exchange): Mono<?>
}

class RoutePredicateHandlerMapping {
  - webHandler: FilteringWebHandler
  - routeLocator: RouteLocator
  # getHandlerInternal(exchange): Mono<?>
  # lookupRoute(exchange): Mono<Route>
}

interface RouteLocator {
  + getRoutes(): Flux<Route>
}

class CachingRouteLocator {
  - delegate: RouteLocator
  - routes: Flux<Route>
  + getRoutes(): Flux<Route>
}

class RouteDefinitionRouteLocator {
  - predicates: Map<String, RoutePredicateFactory>
  - combinePredicates(def): AsyncPredicate
  + getRoutes(): Flux<Route>
}

class Route {
  - id: String
  - uri: URI
  - order: int
  - predicate: AsyncPredicate
  - gatewayFilters: List<GatewayFilter>
}

interface AsyncPredicate {
  + apply(exchange): Publisher<Boolean>
  + and(other): AsyncPredicate
}

class "FilteringWebHandler\n(gateway)" as GwFilteringWebHandler {
  + handle(exchange): Mono<Void>
}

DispatcherHandler --> HandlerMapping
HandlerMapping <|.. AbstractHandlerMapping
HandlerMapping -[hidden]down- AbstractHandlerMapping
AbstractHandlerMapping <|-- RoutePredicateHandlerMapping
AbstractHandlerMapping -[hidden]down- RoutePredicateHandlerMapping

RoutePredicateHandlerMapping --> RouteLocator
RoutePredicateHandlerMapping --> GwFilteringWebHandler : returns matched handler
RouteLocator <|.. CachingRouteLocator
RouteLocator <|.. RouteDefinitionRouteLocator
RouteLocator -[hidden]down- CachingRouteLocator
RouteLocator -[hidden]down- RouteDefinitionRouteLocator
CachingRouteLocator --> RouteLocator : delegate
RouteDefinitionRouteLocator ..> Route : builds
Route --> AsyncPredicate
@enduml
```

```java
// DispatcherHandler
// Evaluates HandlerMappings lazily via concatMap and keeps the first non-empty handler.
public Mono<Void> handle(ServerWebExchange exchange) {
    if (this.handlerMappings == null) {
        return createNotFoundError();
    }
    if (CorsUtils.isPreFlightRequest(exchange.getRequest())) {
        return handlePreFlight(exchange);
    }
    return Flux.fromIterable(this.handlerMappings)
        .concatMap(mapping -> mapping.getHandler(exchange))
        .next()
        .switchIfEmpty(createNotFoundError())
        .onErrorResume(ex -> handleResultMono(exchange, Mono.error(ex)))
        .flatMap(handler -> handleRequestWith(exchange, handler));
}
```

```java
// AbstractHandlerMapping
// Delegates to getHandlerInternal() and applies CORS configuration if present.
public Mono<Object> getHandler(ServerWebExchange exchange) {
    return getHandlerInternal(exchange).map(handler -> {
        ServerHttpRequest request = exchange.getRequest();
        if (hasCorsConfigurationSource(handler) || CorsUtils.isPreFlightRequest(request)) {
            CorsConfiguration config = (this.corsConfigurationSource != null ?
                    this.corsConfigurationSource.getCorsConfiguration(exchange) : null);
            CorsConfiguration handlerConfig = getCorsConfiguration(handler, exchange);
            config = (config != null ? config.combine(handlerConfig) : handlerConfig);
            if (!this.corsProcessor.process(config, exchange) || CorsUtils.isPreFlightRequest(request)) {
                return NO_OP_HANDLER;
            }
        }
        return handler;
    });
}
```

```java
// RoutePredicateHandlerMapping
// Skips a separate management port, looks up the first matching Route, stores GATEWAY_ROUTE_ATTR,
// and returns the gateway FilteringWebHandler. Returns empty if no route matches so the next mapping can try.
protected Mono<?> getHandlerInternal(ServerWebExchange exchange) {
    if (this.managementPortType == DIFFERENT && this.managementPort != null
            && exchange.getRequest().getLocalAddress() != null
            && exchange.getRequest().getLocalAddress().getPort() == this.managementPort) {
        return Mono.empty();
    }
    exchange.getAttributes().put(GATEWAY_HANDLER_MAPPER_ATTR, getSimpleName());

    return Mono.deferContextual(contextView -> {
        exchange.getAttributes().put(GATEWAY_REACTOR_CONTEXT_ATTR, contextView);
        return lookupRoute(exchange)
            .map((Function<Route, ?>) r -> {
                exchange.getAttributes().remove(GATEWAY_PREDICATE_ROUTE_ATTR);
                if (logger.isDebugEnabled()) {
                    logger.debug("Mapping [" + getExchangeDesc(exchange) + "] to " + r);
                }
                exchange.getAttributes().put(GATEWAY_ROUTE_ATTR, r);
                return webHandler;
            })
            .switchIfEmpty(Mono.empty().then(Mono.fromRunnable(() -> {
                exchange.getAttributes().remove(GATEWAY_PREDICATE_ROUTE_ATTR);
                ServerWebExchangeUtils.clearCachedRequestBody(exchange);
                if (logger.isTraceEnabled()) {
                    logger.trace("No RouteDefinition found for [" + getExchangeDesc(exchange) + "]");
                }
            })));
    });
}
```

```java
// RoutePredicateHandlerMapping
// Tests routes from RouteLocator (CachingRouteLocator keeps them sorted by Route.order) via filterWhen.
// A predicate exception is logged and treated as false so evaluation continues with the next route.
protected Mono<Route> lookupRoute(ServerWebExchange exchange) {
    return this.routeLocator.getRoutes().filterWhen(route -> {
        exchange.getAttributes().put(GATEWAY_PREDICATE_ROUTE_ATTR, route.getId());
        try {
            return route.getPredicate().apply(exchange);
        }
        catch (Exception e) {
            logger.error("Error applying predicate for route: " + route.getId(), e);
        }
        return Mono.just(false);
    })
        .next()
        .map(route -> {
            if (logger.isDebugEnabled()) {
                logger.debug("Route matched: " + route.getId());
            }
            validateRoute(route, exchange);
            return route;
        });
}
```

```java
// RouteDefinitionRouteLocator
// Chains all PredicateDefinitions with AsyncPredicate::and; synchronous predicates are wrapped via AsyncPredicate.from.
private AsyncPredicate<ServerWebExchange> combinePredicates(RouteDefinition routeDefinition) {
    List<PredicateDefinition> predicates = routeDefinition.getPredicates();
    if (predicates == null || predicates.isEmpty()) {
        return AsyncPredicate.from(exchange -> true);
    }
    return predicates.stream()
        .map(nextPredicate -> lookup(routeDefinition, nextPredicate))
        .reduce(AsyncPredicate.from(exchange -> true), AsyncPredicate::and);
}
```

### 3.3 Filter Chain Call

After route mapping returns the gateway `FilteringWebHandler`, `DispatcherHandler.handleRequestWith` dispatches through `SimpleHandlerAdapter`. `FilteringWebHandler` adapts every `GlobalFilter` bean once at construction (`GatewayFilterAdapter`, plus `OrderedGatewayFilter` when `Ordered` or `@Order` is present), merges those with the matched route's `GatewayFilter`s, and sorts them by order (re-sorted per request unless `spring.cloud.gateway.server.webflux.route-filter-cache-enabled` is `true`, which caches per `Route` and clears on `RefreshRoutesEvent`). `DefaultGatewayFilterChain` then walks the list lazily with `Mono.defer`: pre-logic updates the exchange and returns `chain.filter(exchange)`, `NettyRoutingFilter` triggers the outbound client connection when subscribed, and post-logic runs inside `chain.filter(exchange).then(...)` as the chain unwinds.

```plantuml
@startuml
top to bottom direction

class DispatcherHandler {
  - handlerAdapters: List<HandlerAdapter>
  - handleRequestWith(exchange, handler): Mono<Void>
}

interface HandlerAdapter {
  + supports(handler): boolean
  + handle(exchange, handler): Mono<HandlerResult>
}

class SimpleHandlerAdapter {
  + supports(handler): boolean
  + handle(exchange, handler): Mono<HandlerResult>
}

interface WebHandler {
  + handle(exchange): Mono<Void>
}

class FilteringWebHandler {
  - globalFilters: List<GatewayFilter>
  - routeFilterMap: ConcurrentHashMap
  - routeFilterCacheEnabled: boolean
  + handle(exchange): Mono<Void>
  # getCombinedFilters(route): List<GatewayFilter>
  # getAllFilters(route): List<GatewayFilter>
}

interface GatewayFilterChain {
  + filter(exchange): Mono<Void>
}

class DefaultGatewayFilterChain {
  - index: int
  - filters: List<GatewayFilter>
  + filter(exchange): Mono<Void>
}

interface GatewayFilter {
  + filter(exchange, chain): Mono<Void>
}

class GatewayFilterAdapter {
  - delegate: GlobalFilter
  + filter(exchange, chain): Mono<Void>
}

class OrderedGatewayFilter {
  - delegate: GatewayFilter
  - order: int
  + filter(exchange, chain): Mono<Void>
}

interface GlobalFilter {
  + filter(exchange, chain): Mono<Void>
}

class NettyWriteResponseFilter {
  + order = -1
}

class RouteToRequestUrlFilter {
  + order = 10000
}

class NettyRoutingFilter {
  + order = Integer.MAX_VALUE
}

DispatcherHandler --> HandlerAdapter
HandlerAdapter <|.. SimpleHandlerAdapter
HandlerAdapter -[hidden]down- SimpleHandlerAdapter
SimpleHandlerAdapter ..> WebHandler : invokes handle()

WebHandler <|.. FilteringWebHandler
WebHandler -[hidden]down- FilteringWebHandler
FilteringWebHandler --> DefaultGatewayFilterChain : creates
GatewayFilterChain <|.. DefaultGatewayFilterChain
GatewayFilterChain -[hidden]down- DefaultGatewayFilterChain
DefaultGatewayFilterChain --> GatewayFilter

GatewayFilter <|.. GatewayFilterAdapter
GatewayFilter <|.. OrderedGatewayFilter
GatewayFilter -[hidden]down- GatewayFilterAdapter
GatewayFilter -[hidden]down- OrderedGatewayFilter
OrderedGatewayFilter --> GatewayFilter : delegate
GatewayFilterAdapter --> GlobalFilter : delegate

GlobalFilter <|.. NettyWriteResponseFilter
GlobalFilter <|.. RouteToRequestUrlFilter
GlobalFilter <|.. NettyRoutingFilter
GlobalFilter -[hidden]down- NettyWriteResponseFilter
GlobalFilter -[hidden]down- RouteToRequestUrlFilter
GlobalFilter -[hidden]down- NettyRoutingFilter
@enduml
```

```java
// DispatcherHandler
// Picks SimpleHandlerAdapter because FilteringWebHandler implements WebHandler.
private Mono<Void> handleRequestWith(ServerWebExchange exchange, Object handler) {
    if (ObjectUtils.nullSafeEquals(exchange.getResponse().getStatusCode(), HttpStatus.FORBIDDEN)) {
        return Mono.empty();
    }
    if (this.handlerAdapters != null) {
        for (HandlerAdapter adapter : this.handlerAdapters) {
            if (adapter.supports(handler)) {
                Mono<HandlerResult> resultMono = adapter.handle(exchange, handler);
                return handleResultMono(exchange, resultMono);
            }
        }
    }
    return Mono.error(new IllegalStateException("No HandlerAdapter: " + handler));
}

// SimpleHandlerAdapter
public Mono<HandlerResult> handle(ServerWebExchange exchange, Object handler) {
    WebHandler webHandler = (WebHandler) handler;
    Mono<Void> mono = webHandler.handle(exchange);
    return mono.then(Mono.empty());
}
```

```java
// FilteringWebHandler
// Adapts GlobalFilter beans once in the constructor so they sort alongside route GatewayFilters.
private static List<GatewayFilter> loadFilters(List<GlobalFilter> filters) {
    return filters.stream().map(filter -> {
        GatewayFilterAdapter gatewayFilter = new GatewayFilterAdapter(filter);
        if (filter instanceof Ordered ordered) {
            int order = ordered.getOrder();
            return new OrderedGatewayFilter(gatewayFilter, order);
        }
        else {
            Order order = AnnotationUtils.findAnnotation(filter.getClass(), Order.class);
            if (order != null) {
                return new OrderedGatewayFilter(gatewayFilter, order.value());
            }
        }
        return gatewayFilter;
    }).collect(Collectors.toList());
}

// Reads GATEWAY_ROUTE_ATTR, obtains the sorted filter list, and returns the lazy chain Mono.
public Mono<Void> handle(ServerWebExchange exchange) {
    Route route = exchange.getRequiredAttribute(GATEWAY_ROUTE_ATTR);
    List<GatewayFilter> combined = getCombinedFilters(route);
    if (logger.isDebugEnabled()) {
        logger.debug("Sorted gatewayFilterFactories: " + combined);
    }
    return new DefaultGatewayFilterChain(combined).filter(exchange);
}

protected List<GatewayFilter> getCombinedFilters(Route route) {
    if (this.routeFilterCacheEnabled) {
        return routeFilterMap.computeIfAbsent(route, this::getAllFilters);
    }
    else {
        return getAllFilters(route);
    }
}

protected List<GatewayFilter> getAllFilters(Route route) {
    List<GatewayFilter> gatewayFilters = route.getFilters();
    List<GatewayFilter> combined = new ArrayList<>(this.globalFilters);
    combined.addAll(gatewayFilters);
    AnnotationAwareOrderComparator.sort(combined);
    return combined;
}
```

```java
// FilteringWebHandler.DefaultGatewayFilterChain
// Mono.defer keeps each next filter untriggered until subscribed.
// Pre-filters mutate exchange and return chain.filter(exchange);
// post-filters wrap chain.filter(exchange).then(...) so their body runs after inner filters finish.
public Mono<Void> filter(ServerWebExchange exchange) {
    return Mono.defer(() -> {
        if (this.index < filters.size()) {
            GatewayFilter filter = filters.get(this.index);
            DefaultGatewayFilterChain chain = new DefaultGatewayFilterChain(this, this.index + 1);
            return filter.filter(exchange, chain);
        }
        else {
            return Mono.empty();
        }
    });
}
```

```plantuml
@startuml
participant "FilteringWebHandler" as Handler
participant "NettyWriteResponseFilter\n(order = -1)" as Write
participant "Route GatewayFilter" as RouteFilter
participant "RouteToRequestUrlFilter\n(order = 10000)" as Url
participant "NettyRoutingFilter\n(order = MAX_VALUE)" as Netty
participant "Downstream" as Downstream

Handler -> Write : DefaultGatewayFilterChain(0).filter()
activate Write #FDEBD0
Write -> RouteFilter : chain.filter() (wrapped in .then(...))
activate RouteFilter #E8F8F5
RouteFilter -> Url : chain.filter()
activate Url #FCF3CF
Url -> Netty : chain.filter() (GATEWAY_REQUEST_URL_ATTR set)
activate Netty #EBF5FB
Netty -> Downstream : HttpClient responseConnection() subscribed
activate Downstream #D6EAF8
note over Downstream : status & headers returned\nCLIENT_RESPONSE_CONN_ATTR saved
deactivate Downstream
deactivate Netty
deactivate Url
deactivate RouteFilter
note over Write : inner chain completes -> .then(...) runs\nresponse.writeWith(connection.inbound().receive())
deactivate Write
@enduml
```

---

## 4. Filters

### GatewayFilter and GlobalFilter

`GatewayFilter` and `GlobalFilter` share the same functional contract—`filter(ServerWebExchange exchange, GatewayFilterChain chain)`—where calling `chain.filter(exchange)` hands control to the next filter in the pipeline.

The difference is scope. A `GatewayFilter` is attached to a single route (produced by a `GatewayFilterFactory` from configuration or registered via the Java DSL), whereas a `GlobalFilter` is a Spring bean injected into `FilteringWebHandler` and applied to every route. `GatewayFilterAdapter` bridges global beans onto the chain and exposes the underlying bean class through `getDecoratedClass`, preserving ordering and log output.

Filters coordinate across the chain through `ServerWebExchange` attributes:

| Attribute | Written by | Read by |
| --- | --- | --- |
| `GATEWAY_ROUTE_ATTR` | `RoutePredicateHandlerMapping` | filters that need the matched `Route` |
| `GATEWAY_REQUEST_URL_ATTR` | `RouteToRequestUrlFilter`, then later filters that rewrite the URL | routing filters |
| `GATEWAY_ALREADY_ROUTED_ATTR` | the routing filter that sends the call | every other routing filter |
| `CLIENT_RESPONSE_ATTR` | `NettyRoutingFilter` | `NettyWriteResponseFilter` |
| `CLIENT_RESPONSE_CONN_ATTR` | `NettyRoutingFilter` | `NettyWriteResponseFilter` |

Once a routing filter claims the request, it marks `GATEWAY_ALREADY_ROUTED_ATTR` so subsequent routing filters see `isAlreadyRouted(exchange)` and pass through immediately.

### Order

`AnnotationAwareOrderComparator` orders filters from smallest value to largest: smaller orders enter first (outermost in the chain) and finish their post-processing last. For a typical HTTP route, the chain runs in this sequence:

```mermaid
flowchart LR
    Body["AdaptCachedBodyGlobalFilter<br/>HIGHEST + 1000"] --> Modify["ModifyResponseBody<br/>-2"]
    Modify --> Write["NettyWriteResponseFilter<br/>-1"]
    Write --> Metrics["GatewayMetricsFilter<br/>0"]
    Metrics --> RouteF["Route filters<br/>1, 2, 3, ..."]
    RouteF --> Url["RouteToRequestUrlFilter<br/>10000"]
    Url --> Lb["ReactiveLoadBalancerClientFilter<br/>10150"]
    Lb --> Netty["NettyRoutingFilter<br/>LOWEST_PRECEDENCE"]
```

Each built-in filter declares its order constant directly:

| Filter | Order | Role in the chain |
| --- | --- | --- |
| `AdaptCachedBodyGlobalFilter` | `Ordered.HIGHEST_PRECEDENCE + 1000` | caches the request body when the route needs it |
| `ModifyResponseBodyGatewayFilterFactory` | `NettyWriteResponseFilter.WRITE_RESPONSE_FILTER_ORDER - 1` (`-2`) | wraps the response before the body is written |
| `NettyWriteResponseFilter` | `-1` | writes the response body after the inner chain finishes |
| `GatewayMetricsFilter` | `WRITE_RESPONSE_FILTER_ORDER + 1` (`0`) | starts a timer and stops it before the body is written |
| route `GatewayFilter`s that are not `Ordered` | `1`, `2`, `3`, ... in definition order | changes headers, path, or status for that route |
| `RouteToRequestUrlFilter` | `10000` | sets `GATEWAY_REQUEST_URL_ATTR` |
| `ReactiveLoadBalancerClientFilter` | `10150` | replaces an `lb` URL with one service instance |
| `WebsocketRoutingFilter` | `Ordered.LOWEST_PRECEDENCE - 1` | forwards `ws` and `wss` |
| `NettyRoutingFilter`, `ForwardRoutingFilter` | `Ordered.LOWEST_PRECEDENCE` | forwards `http` and `https`, or dispatches a `forward:` URL |

When `loadGatewayFilters` instantiates filters from definitions, any filter that already implements `Ordered` keeps its order; all others are wrapped in `OrderedGatewayFilter` with order `i + 1` based on their position in the list. Default filters from `GatewayProperties` are appended before route-specific filters, and because `List.sort` is stable, a default filter with the same order runs ahead of a route filter.

One notable exception is `WeightCalculatorWebFilter`: it implements WebFlux's `WebFilter` (order `10001`) rather than `GatewayFilter`, so it executes *before* `RoutePredicateHandlerMapping`. For each weight group it picks a weighted route id and stores it in `WEIGHT_ATTR`, which `WeightRoutePredicateFactory` reads during route matching.

```java
// RouteDefinitionRouteLocator
List<GatewayFilter> loadGatewayFilters(String id, List<FilterDefinition> filterDefinitions) {
    ArrayList<GatewayFilter> ordered = new ArrayList<>(filterDefinitions.size());
    for (int i = 0; i < filterDefinitions.size(); i++) {
        FilterDefinition definition = filterDefinitions.get(i);
        GatewayFilterFactory factory = this.gatewayFilterFactories.get(definition.getName());
        if (factory == null) {
            throw new IllegalArgumentException(
                    "Unable to find GatewayFilterFactory with name " + definition.getName());
        }
        Object configuration = this.configurationService.with(factory)
            .name(definition.getName())
            .properties(definition.getArgs())
            .bind();
        if (configuration instanceof HasRouteId hasRouteId) {
            hasRouteId.setRouteId(id);
        }
        GatewayFilter gatewayFilter = factory.apply(configuration);
        if (gatewayFilter instanceof Ordered) {
            ordered.add(gatewayFilter);
        }
        else {
            ordered.add(new OrderedGatewayFilter(gatewayFilter, i + 1));
        }
    }
    return ordered;
}
```

`ModifyResponseBody` sits at order `-2`—one step before `NettyWriteResponseFilter`—so it can wrap the exchange's response in a `ModifiedServerHttpResponse`. When the write filter later invokes `response.writeWith(...)`, the decorator intercepts and transforms the response body.

```java
// ModifyResponseBodyGatewayFilterFactory
public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
    return chain.filter(exchange.mutate().response(new ModifiedServerHttpResponse(exchange, config)).build());
}

@Override
public int getOrder() {
    return NettyWriteResponseFilter.WRITE_RESPONSE_FILTER_ORDER - 1;
}
```

### From a route definition to a filter

When turning configuration into runtime objects, `RouteDefinitionRouteLocator.convertToRoute` combines the route's predicates, instantiates its filters, and builds the immutable `Route`.

```java
// RouteDefinitionRouteLocator
private Route convertToRoute(RouteDefinition routeDefinition) {
    AsyncPredicate<ServerWebExchange> predicate = combinePredicates(routeDefinition);
    List<GatewayFilter> gatewayFilters = getFilters(routeDefinition);
    return Route.async(routeDefinition).asyncPredicate(predicate).replaceFilters(gatewayFilters).build();
}
```

`getFilters` loads `GatewayProperties.defaultFilters` followed by the route's own filter definitions. For each definition, `ConfigurationService` looks up the matching `GatewayFilterFactory` by name, binds shortcut or named arguments into its config object (injecting the route id when the config implements `HasRouteId`), and calls `factory.apply(configuration)`.

Take `StripPrefix=1` as a concrete example. Its shortcut field is `parts`; at request time the filter records the original URL, drops the leading `parts` path segments, and forwards a mutated request down the chain.

```java
// StripPrefixGatewayFilterFactory
public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
    ServerHttpRequest request = exchange.getRequest();
    addOriginalRequestUrl(exchange, request.getURI());
    String path = request.getURI().getRawPath();
    String[] originalParts = StringUtils.tokenizeToStringArray(path, "/");
    StringBuilder newPath = new StringBuilder("/");
    for (int i = 0; i < originalParts.length; i++) {
        if (i >= config.getParts()) {
            if (newPath.length() > 1) {
                newPath.append('/');
            }
            newPath.append(originalParts[i]);
        }
    }
    if (newPath.length() > 1 && path.endsWith("/")) {
        newPath.append('/');
    }
    ServerHttpRequest newRequest = request.mutate().path(newPath.toString()).build();
    exchange.getAttributes().put(GATEWAY_REQUEST_URL_ATTR, newRequest.getURI());
    return chain.filter(exchange.mutate().request(newRequest).build());
}
```

That write to `GATEWAY_REQUEST_URL_ATTR` is temporary: `RouteToRequestUrlFilter` runs later at order `10000` and overwrites it, preserving the stripped path because it reads `exchange.getRequest().getURI()` from the mutated request.

The remaining factories under `filter/factory`—such as `PrefixPath`, `RewritePath`, `SetPath`, header filters, `Retry`, `RequestRateLimiter`, and `SpringCloudCircuitBreaker`—follow the same pattern: each bean is resolved by name and returns a `GatewayFilter` that transforms the exchange and delegates to the chain.

### Building the outbound URL

`RouteToRequestUrlFilter` (order `10000`) merges the route URI's scheme, host, and port with the incoming request's path and query, writing the target address into `GATEWAY_REQUEST_URL_ATTR`.

```java
// RouteToRequestUrlFilter
public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
    Route route = exchange.getAttribute(GATEWAY_ROUTE_ATTR);
    if (route == null) {
        return chain.filter(exchange);
    }
    URI uri = exchange.getRequest().getURI();
    boolean encoded = containsEncodedParts(uri);
    URI routeUri = route.getUri();
    if (hasAnotherScheme(routeUri)) {
        exchange.getAttributes().put(GATEWAY_SCHEME_PREFIX_ATTR, routeUri.getScheme());
        routeUri = URI.create(routeUri.getSchemeSpecificPart());
    }
    if ("lb".equalsIgnoreCase(routeUri.getScheme()) && routeUri.getHost() == null) {
        throw new IllegalStateException("Invalid host: " + routeUri.toString());
    }
    URI mergedUrl = UriComponentsBuilder.fromUri(uri)
        .scheme(routeUri.getScheme())
        .host(routeUri.getHost())
        .port(routeUri.getPort())
        .build(encoded)
        .toUri();
    exchange.getAttributes().put(GATEWAY_REQUEST_URL_ATTR, mergedUrl);
    return chain.filter(exchange);
}
```

Nested schemes such as `lb:ws://order-service` trigger `hasAnotherScheme`, which stashes `lb` in `GATEWAY_SCHEME_PREFIX_ATTR` and leaves `ws://order-service` as the route URI. For plain `lb://order-service`, the scheme stays `lb` with host `order-service`.

Next, `ReactiveLoadBalancerClientFilter` (order `10150`) resolves `lb` URIs: it queries `LoadBalancerClientFactory` for a service instance, reconstructs an `http`, `https`, `ws`, or `wss` URI via `reconstructURI`, and updates `GATEWAY_REQUEST_URL_ATTR`. If Spring Cloud LoadBalancer is absent from the classpath, `NoLoadBalancerClientFilter` occupies the same order and throws `NotFoundException` for any `lb` target.

### Routing filters

Once `GATEWAY_REQUEST_URL_ATTR` holds a concrete target, the matching routing filter sends the request—provided its scheme matches and `GATEWAY_ALREADY_ROUTED_ATTR` is still unset. Every other routing filter sees the flag and calls `chain.filter(exchange)`.

| Filter | Scheme | Order |
| --- | --- | --- |
| `WebsocketRoutingFilter` | `ws`, `wss` | `LOWEST_PRECEDENCE - 1` |
| `NettyRoutingFilter` | `http`, `https` | `LOWEST_PRECEDENCE` |
| `ForwardRoutingFilter` | `forward` | `LOWEST_PRECEDENCE` |
| `FunctionRoutingFilter` | `fn` | `ROUTE_TO_URL_FILTER_ORDER + 10` |
| `StreamRoutingFilter` | `stream` | `ROUTE_TO_URL_FILTER_ORDER + 10` |

`FunctionRoutingFilter` and `StreamRoutingFilter` run at `10010` (`ROUTE_TO_URL_FILTER_ORDER + 10`), between URL merging and load balancing. `WebsocketRoutingFilter` runs at `LOWEST_PRECEDENCE - 1`—just ahead of `NettyRoutingFilter`—because an incoming `http`/`https` request with an `Upgrade: websocket` header has its scheme rewritten to `ws`/`wss` before the HTTP proxy filter executes.

`NettyRoutingFilter` (order `Ordered.LOWEST_PRECEDENCE`) proxies `http` and `https` calls using the Reactor Netty `HttpClient` configured in Section 2.

```java
// NettyRoutingFilter
// send() forwards the request. responseConnection() copies status and headers and leaves the body on the connection.
public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
    URI requestUrl = exchange.getRequiredAttribute(GATEWAY_REQUEST_URL_ATTR);
    String scheme = requestUrl.getScheme();
    // Only http and https. A websocket upgrade was already routed.
    if (isAlreadyRouted(exchange) || (!"http".equalsIgnoreCase(scheme) && !"https".equalsIgnoreCase(scheme))) {
        return chain.filter(exchange);
    }
    setAlreadyRouted(exchange);

    ServerHttpRequest request = exchange.getRequest();
    // Request line and headers, taken from the exchange after earlier filters.
    final HttpMethod method = HttpMethod.valueOf(request.getMethod().name());
    final String url = requestUrl.toASCIIString();
    HttpHeaders filtered = filterRequest(getHeadersFilters(), exchange);
    final DefaultHttpHeaders httpHeaders = new DefaultHttpHeaders();
    filtered.forEach(httpHeaders::set);
    boolean preserveHost = exchange.getAttributeOrDefault(PRESERVE_HOST_HEADER_ATTRIBUTE, false);
    Route route = exchange.getAttribute(GATEWAY_ROUTE_ATTR);
    Objects.requireNonNull(route, "route must not be null");
    Flux<HttpClientResponse> responseFlux = getHttpClientMono(route, exchange)
        .flatMapMany(httpClient -> httpClient.headers(headers -> {
            // Drop Host unless the route set PRESERVE_HOST_HEADER_ATTRIBUTE.
            headers.add(httpHeaders);
            headers.remove(HttpHeaders.HOST);
            if (preserveHost) {
                String host = request.getHeaders().getFirst(HttpHeaders.HOST);
                headers.add(HttpHeaders.HOST, host);
            }
        }).request(method).uri(url).send((req, nettyOutbound) -> {
            // Request body. This subscribe is what opens the Netty client connection.
            return nettyOutbound.send(request.getBody().map(this::getByteBuf));
        }).responseConnection((res, connection) -> {
            // Response metadata only. The body stays on the connection for NettyWriteResponseFilter.
            exchange.getAttributes().put(CLIENT_RESPONSE_ATTR, res);
            exchange.getAttributes().put(CLIENT_RESPONSE_CONN_ATTR, connection);
            ServerHttpResponse response = exchange.getResponse();
            HttpHeaders headers = new HttpHeaders();
            res.responseHeaders().forEach(entry -> headers.add(entry.getKey(), entry.getValue()));
            String contentTypeValue = headers.getFirst(HttpHeaders.CONTENT_TYPE);
            if (StringUtils.hasLength(contentTypeValue)) {
                exchange.getAttributes().put(ORIGINAL_RESPONSE_CONTENT_TYPE_ATTR, contentTypeValue);
            }
            setResponseStatus(res, response);
            HttpHeaders filteredResponseHeaders = HttpHeadersFilter.filter(getHeadersFilters(), headers, exchange, Type.RESPONSE);
            if (!filteredResponseHeaders.containsHeader(HttpHeaders.TRANSFER_ENCODING)
                    && filteredResponseHeaders.containsHeader(HttpHeaders.CONTENT_LENGTH)) {
                response.getHeaders().remove(HttpHeaders.TRANSFER_ENCODING);
            }
            exchange.getAttributes().put(CLIENT_RESPONSE_HEADER_NAMES, filteredResponseHeaders.headerNames());
            response.getHeaders().addAll(filteredResponseHeaders);
            return Mono.just(res);
        }).doOnDiscard(Connection.class, Connection::dispose));

    Duration responseTimeout = getResponseTimeout(route);
    if (responseTimeout != null) {
        responseFlux = responseFlux
            .timeout(responseTimeout,
                    Mono.defer(() -> Mono.error(new TimeoutException(
                            "Response took longer than timeout: " + responseTimeout))))
            .onErrorMap(TimeoutException.class,
                    th -> new ResponseStatusException(HttpStatus.GATEWAY_TIMEOUT, th.getMessage(), th));
    }
    // Post-filters run here. The response body is still unread on CLIENT_RESPONSE_CONN_ATTR.
    return responseFlux.then(chain.filter(exchange));
}
```

Before sending, request headers pass through `HttpHeadersFilter.filterRequest` and the original `Host` header is stripped unless `PRESERVE_HOST_HEADER_ATTRIBUTE` is set. The request body streams as a `Flux<ByteBuf>` via `getByteBuf`, which unwraps `NettyDataBuffer` directly or wraps `DefaultDataBuffer` with `Unpooled.wrappedBuffer`:

```java
// NettyRoutingFilter
protected ByteBuf getByteBuf(DataBuffer dataBuffer) {
    if (dataBuffer instanceof NettyDataBuffer) {
        NettyDataBuffer buffer = (NettyDataBuffer) dataBuffer;
        return buffer.getNativeBuffer();
    }
    else if (dataBuffer instanceof DefaultDataBuffer) {
        DefaultDataBuffer buffer = (DefaultDataBuffer) dataBuffer;
        return Unpooled.wrappedBuffer(buffer.getNativeBuffer());
    }
    throw new IllegalArgumentException("Unable to handle DataBuffer of type " + dataBuffer.getClass());
}
```

Inside `responseConnection`, `NettyRoutingFilter` intentionally stops after storing the `HttpClientResponse` and `Connection` attributes and copying the status code and filtered response headers—leaving the response body unconsumed on the connection. Deferring body writes to `NettyWriteResponseFilter` lets other post-filters inspect or modify status codes and headers before the response commits. If a route or global `response-timeout` is active, it wraps `responseFlux` and maps timeouts to `504 Gateway Timeout`, then continues with `chain.filter(exchange)`.

`NettyWriteResponseFilter` (order `-1`) sits near the outside of the chain: it runs `chain.filter(exchange)` first and streams the response body inside `.then(...)` once `NettyRoutingFilter` has populated `CLIENT_RESPONSE_CONN_ATTR`.

```java
// NettyWriteResponseFilter
public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
    return chain.filter(exchange)
        .then(Mono.defer(() -> {
            Connection connection = exchange.getAttribute(CLIENT_RESPONSE_CONN_ATTR);
            if (connection == null) {
                return Mono.empty();
            }
            ServerHttpResponse response = exchange.getResponse();
            if (response.isCommitted()) {
                cleanup(exchange);
                return Mono.empty();
            }
            final Flux<DataBuffer> body = connection
                .inbound()
                .receive()
                .retain()
                .map(byteBuf -> wrap(byteBuf, response));
            MediaType contentType = response.getHeaders().getContentType();
            HttpClientResponse httpClientResponse = exchange.getAttribute(CLIENT_RESPONSE_ATTR);
            Mono<Void> write = (isStreamingMediaType(contentType)
                    ? response.writeAndFlushWith(body.map(Flux::just))
                    : response.writeWith(body));
            return write.then(TrailerHeadersFilter.filter(getHeadersFilters(), exchange, httpClientResponse)).then();
        }))
        .doFinally(signalType -> {
            if (signalType == SignalType.CANCEL || signalType == SignalType.ON_ERROR) {
                cleanup(exchange);
            }
        });
}
```

Each downstream `ByteBuf` is converted back to a Spring `DataBuffer` by `wrap`—zero-copy through `NettyDataBufferFactory.wrap`, or copied when backed by `DefaultDataBufferFactory`:

```java
// NettyWriteResponseFilter
protected DataBuffer wrap(ByteBuf byteBuf, ServerHttpResponse response) {
    DataBufferFactory bufferFactory = response.bufferFactory();
    if (bufferFactory instanceof NettyDataBufferFactory) {
        NettyDataBufferFactory factory = (NettyDataBufferFactory) bufferFactory;
        return factory.wrap(byteBuf);
    }
    else if (bufferFactory instanceof DefaultDataBufferFactory) {
        DataBuffer buffer = ((DefaultDataBufferFactory) bufferFactory).allocateBuffer(byteBuf.readableBytes());
        buffer.write(byteBuf.nioBuffer());
        byteBuf.release();
        return buffer;
    }
    throw new IllegalArgumentException("Unknown DataBufferFactory type " + bufferFactory.getClass());
}
```

For streaming media types configured in `GatewayProperties` (`text/event-stream`, `application/stream+json`, and `application/grpc` variants), the filter calls `writeAndFlushWith` so chunks flush immediately; all other content types use `writeWith`. On cancellation or error, `doFinally` disposes the downstream connection.

For local in-process dispatch, `ForwardRoutingFilter` (also `LOWEST_PRECEDENCE`) intercepts `forward:` URIs and delegates to `DispatcherHandler`. Because `CLIENT_RESPONSE_CONN_ATTR` remains unset, `NettyWriteResponseFilter` becomes a no-op and the forwarded handler writes the response directly.

```mermaid
sequenceDiagram
    autonumber
    participant Chain as Filter chain
    participant Netty as NettyRoutingFilter
    participant Http as Reactor Netty HttpClient
    participant Down as Downstream service
    participant Write as NettyWriteResponseFilter
    participant Server as Server response

    Chain->>Netty: filter
    Netty->>Http: headers, method, uri, send body
    Http->>Down: request stream
    Down-->>Http: status and headers
    Http-->>Netty: responseConnection
    Note over Netty: CLIENT_RESPONSE_ATTR<br/>CLIENT_RESPONSE_CONN_ATTR<br/>copy status and headers
    Netty->>Chain: then chain.filter
    Chain-->>Write: inner Mono completes
    Write->>Server: writeWith or writeAndFlushWith
    Note over Write,Server: body from connection.inbound.receive
```

In both directions, payloads stay reactive streams: `nettyOutbound.send` pipes the request `Flux` to the downstream service, and `connection.inbound().receive()` pipes the response `Flux` back to the client, propagating backpressure naturally when either side reads more slowly.

