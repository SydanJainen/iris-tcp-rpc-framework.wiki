# Diagrams

All diagrams are available as Mermaid source files in the `docs/diagrams/` folder. They can be:
- Rendered in the [Mermaid Live Editor](https://mermaid.live)
- Imported into DrawIO (with the Mermaid plugin)
- Used as a reference to redraw in Excalidraw

This page embeds the Mermaid diagrams directly. GitHub wiki renders them natively.

---

## 1. System Component Diagram

High-level view of all components and their relationships.

```mermaid
graph TB
    subgraph Docker["docker-compose"]
        subgraph Server["C++ Server"]
            main_cpp["main.cpp<br/>(Composition Root)"]
            container_cpp["DI Container"]
            listener["TcpListener<br/>(IListener)"]
            handler["RequestHandler"]
            dispatcher["Dispatcher"]
            add["AddFunc"]
            reverse["ReverseFunc"]
            multiply["MultiplyFunc"]
            fibonacci["FibonacciFunc"]
            tobase["ToBaseFunc"]
            tfidf["TfidfFunc"]
            corpus["FileCorpus<br/>(ICorpus)"]
        end

        subgraph Client["Python Client"]
            main_py["main.py<br/>(Composition Root)"]
            container_py["DI Container"]
            transport["TcpTransport<br/>(ITransport)"]
            api_client["ApiClient"]
            presenter["RichPresenter<br/>(IPresenter)"]
        end
    end

    main_cpp --> container_cpp
    container_cpp --> handler
    handler --> dispatcher
    dispatcher --> add
    dispatcher --> reverse
    dispatcher --> multiply
    dispatcher --> fibonacci
    dispatcher --> tobase
    dispatcher --> tfidf
    tfidf --> corpus

    main_py --> container_py
    container_py --> api_client
    api_client --> transport
    api_client --> presenter

    listener <-->|TCP length-prefixed JSON| transport
```

---

## 2. Server Class Diagram (UML)

Ports (interfaces) and adapters (concrete implementations) on the server side.

```mermaid
classDiagram
    direction TB

    class IListener {
        <<interface>>
        +accept() Connection
        +close() void
    }
    class TcpListener {
        +accept() Connection
        +close() void
    }

    class IFramer {
        <<interface>>
        +pack(bytes) bytes
        +unpack(stream) bytes
    }
    class LengthPrefixedFramer {
        +pack(bytes) bytes
        +unpack(stream) bytes
    }

    class ISerializer {
        <<interface>>
        +serialize(obj) bytes
        +deserialize(bytes) obj
    }
    class JsonSerializer {
        +serialize(obj) bytes
        +deserialize(bytes) obj
    }

    class IApiFunction {
        <<interface>>
        +name() string
        +execute(args) any
    }
    class AddFunc {
        +name() string
        +execute(args) any
    }
    class ReverseFunc {
        +name() string
        +execute(args) any
    }
    class MultiplyFunc {
        +name() string
        +execute(args) any
    }
    class FibonacciFunc {
        +name() string
        +execute(args) any
    }
    class ToBaseFunc {
        +name() string
        +execute(args) any
    }
    class TfidfFunc {
        +name() string
        +execute(args) any
    }

    class ICorpus {
        <<interface>>
        +get_documents() map~string, vector~
        +document_count() int
    }
    class FileCorpus {
        +get_documents() map~string, vector~
        +document_count() int
    }

    class Dispatcher {
        +register_function(IApiFunction)
        +dispatch(cmd, args) any
    }

    class RequestHandler {
        +handle_connection(Connection)
    }

    class IMetrics {
        <<interface>>
        +record(cmd, duration, success)
        +get_summary() MetricsSummary
    }
    class MetricsCollector {
        +record(cmd, duration, success)
        +get_summary() MetricsSummary
    }

    class ITransactionLog {
        <<interface>>
        +log(record)
        +get_history(limit) list
        +get_by_id(uuid) record
    }
    class InMemoryTransactionLog {
        +log(record)
        +get_history(limit) list
        +get_by_id(uuid) record
    }

    IListener <|.. TcpListener
    IFramer <|.. LengthPrefixedFramer
    ISerializer <|.. JsonSerializer
    IApiFunction <|.. AddFunc
    IApiFunction <|.. ReverseFunc
    IApiFunction <|.. MultiplyFunc
    IApiFunction <|.. FibonacciFunc
    IApiFunction <|.. ToBaseFunc
    IApiFunction <|.. TfidfFunc
    ICorpus <|.. FileCorpus
    TfidfFunc --> ICorpus
    IMetrics <|.. MetricsCollector
    ITransactionLog <|.. InMemoryTransactionLog

    RequestHandler --> IFramer
    RequestHandler --> ISerializer
    RequestHandler --> Dispatcher
    RequestHandler --> IMetrics
    RequestHandler --> ITransactionLog
    Dispatcher --> IApiFunction
```

---

## 3. Client Class Diagram (UML)

Ports (Protocol classes) and adapters on the client side.

```mermaid
classDiagram
    direction TB

    class ITransport {
        <<Protocol>>
        +connect()
        +send(bytes)
        +receive() bytes
        +close()
    }
    class TcpTransport {
        +connect()
        +send(bytes)
        +receive() bytes
        +close()
    }

    class IPresenter {
        <<Protocol>>
        +show_result(cmd, result, rt_ms)
        +show_error(cmd, error_code, msg)
        +show_history(records)
        +show_metrics(summary)
    }
    class RichPresenter {
        +show_result(cmd, result, rt_ms)
        +show_error(cmd, error_code, msg)
        +show_history(records)
        +show_metrics(summary)
    }

    class ApiClient {
        +__getattr__(name) Callable
    }

    ITransport <|.. TcpTransport
    IPresenter <|.. RichPresenter

    ApiClient --> ITransport
    ApiClient --> IPresenter
    ApiClient --> IMetrics
    ApiClient --> ITransactionLog
```

---

## 4. Sequence Diagram: Successful Function Call (UC-01)

```mermaid
sequenceDiagram
    actor User
    participant TUI as RichPresenter
    participant Client as ApiClient
    participant Serializer as JsonSerializer
    participant Framer as Framer
    participant TCP as TCP Transport
    participant Handler as RequestHandler
    participant Dispatcher as Dispatcher
    participant Func as AddFunc
    participant MetricsS as Metrics (server)
    participant TxLogS as TxLog (server)

    User->>TUI: "add 10 32"
    TUI->>Client: add(10, 32)
    Client->>Client: generate UUID + start timer
    Client->>Serializer: serialize request
    Client->>Framer: pack
    Client->>TCP: send

    TCP-->>Handler: receive
    Handler->>Framer: unpack
    Handler->>Serializer: deserialize
    Handler->>Dispatcher: dispatch("add", [10, 32])
    Dispatcher->>Func: execute([10, 32])
    Func-->>Dispatcher: 42
    Handler->>MetricsS: record
    Handler->>TxLogS: log
    Handler->>Serializer: serialize response
    Handler->>Framer: pack
    Handler->>TCP: send

    TCP-->>Client: receive
    Client->>Framer: unpack
    Client->>Serializer: deserialize
    Client->>Client: stop timer
    Client->>TUI: show_result("add", 42, 1.2ms)
    TUI-->>User: "Result: 42 (1.2ms)"
```

---

## 5. Sequence Diagram: Error Flows

```mermaid
sequenceDiagram
    actor User
    participant TUI as RichPresenter
    participant Client as ApiClient
    participant TCP as TCP
    participant Handler as RequestHandler
    participant Dispatcher as Dispatcher

    Note over User, Dispatcher: Unknown command
    User->>TUI: "foo 1 2"
    TUI->>Client: foo(1, 2)
    Client->>TCP: send
    TCP-->>Handler: receive
    Handler->>Dispatcher: dispatch("foo")
    Dispatcher-->>Handler: UNKNOWN_COMMAND
    Handler->>TCP: send error
    TCP-->>Client: receive
    Client->>TUI: show_error
    TUI-->>User: "Error: Command 'foo' not found"

    Note over User, Dispatcher: Bad arguments (client-side)
    User->>TUI: "add 10"
    TUI->>Client: add(10)
    Client->>Client: validate vs spec → fail
    Client->>TUI: show_error
    TUI-->>User: "Error: expected 2 args, got 1"

    Note over User, Dispatcher: Timeout
    User->>TUI: "multiply 3.14 2.0"
    TUI->>Client: multiply(3.14, 2.0)
    Client->>TCP: send
    Note over TCP: no response...
    TCP-->>Client: TimeoutError
    Client->>TUI: show_error
    TUI-->>User: "Error: Timeout (2.0s)"
```


## 6. System Startup Sequence

```mermaid
sequenceDiagram
    actor Operator
    participant Docker as docker-compose
    participant ServerMain as main.cpp
    participant ContainerS as Container (server)
    participant Listener as TcpListener
    participant ClientMain as main.py
    participant ContainerC as Container (client)
    participant Transport as TcpTransport
    participant TUI as RichPresenter

    Operator->>Docker: docker-compose up

    Docker->>ServerMain: start process
    ServerMain->>ContainerS: create + register all
    ServerMain->>ContainerS: resolve RequestHandler
    ServerMain->>Listener: listen(5555)

    Docker->>ClientMain: start process
    ClientMain->>ContainerC: create + register all
    ClientMain->>ContainerC: resolve ApiClient
    ClientMain->>Transport: connect(server, 5555)
    Transport-->>Listener: TCP handshake
    ClientMain->>Transport: send get_spec
    Transport-->>ClientMain: spec received
    ClientMain->>TUI: show prompt
    TUI-->>Operator: (ready)
```