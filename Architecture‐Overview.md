# Architecture Overview

## System Overview

Iris is composed of two independent projects that communicate over TCP. They share no code, no libraries, and no files at runtime. The only coupling is the protocol format and the API spec, which the server serves to the client on demand.



---

## Architectural Style: Ports & Adapters

This system follows the Ports & Adapters pattern (aka Hexagonal Architecture). The core idea is simple: business logic sits in the center, isolated from external concerns.


### Why Hexagonal Architecture matters

Swapping an adapter requires zero changes to the domain. If tomorrow i need TLS, i write a `TlsListener` that implements the port `IListener` and register it in the DI Container. The Dispatcher, RequestHandler, and all API functions remain untouched.

---

## SOLID Principles in Practice

### Single Responsibility

Each class has one job:

| Class | Single responsibility |
|-------|---------------------|
| `LengthPrefixedFramer` | Pack and unpack messages with length prefix |
| `JsonSerializer` | Convert between objects and JSON bytes |
| `Dispatcher` | Map command names to function implementations |
| `RequestHandler` | Orchestrate the request-response cycle |
| `MetricsCollector` | Record and aggregate timing data |
| `InMemoryTransactionLog` | Store and retrieve transaction records |

### Open/Closed

The system is open for extension, closed for modification:

| Extension | What you add | What you change |
|-----------|-------------|----------------|
| New API function | New class implementing `IApiFunction` | Register in Container |
| New data source | New adapter implementing `ICorpus` (e.g., `DatabaseCorpus`) | Register in Container |
| TLS support | `TlsListener` adapter | Register in Container |
| New wire format | New `ISerializer` adapter | Register in Container |
| Persistent log | `FileTransactionLog` adapter | Register in Container |

### Liskov Substitution

Every adapter is substitutable. Any `IApiFunction` can replace any other in the Dispatcher. Any `ISerializer` can replace `JsonSerializer`. The system behavior is defined by the port contract, not by the specific adapter.

### Interface Segregation

Ports are small and focused:
- `IFramer` knows nothing about metrics
- `IMetrics` knows nothing about serialization
- `IApiFunction` knows nothing about TCP

No class is forced to depend on methods it doesn't use.

### Dependency Inversion

All layers depend on ports (abstractions), never on concrete implementations:

```
RequestHandler depends on:
  ├── IFramer   
  ├── ISerializer 
  ├── IDispatcher  
  ├── IMetrics  
  └── ITransactionLog  
```

The only place that knows about concrete types is the Composition Root (`main.cpp` / `main.py`).

---


### Request flow through the server

1. `TcpListener` accepts a connection
2. `LengthPrefixedFramer` reads 4 bytes (length), then N bytes (payload)
3. `JsonSerializer` deserializes the payload into a request object
4. `RequestHandler` checks if the command is a system command (`get_spec`)
5. If not, `Dispatcher` looks up the `IApiFunction` by command name
6. The function executes and returns a result
7. `MetricsCollector` records the processing time
8. `InMemoryTransactionLog` stores the transaction
9. `JsonSerializer` serializes the response
10. `LengthPrefixedFramer` packs it with length prefix
11. Response is sent back over TCP

---



### Request flow through the client

1. User types a command in the TUI
2. `ApiClient` validates arguments against the spec
3. Generates a UUID for the transaction
4. `JsonSerializer` serializes the request
5. `LengthPrefixedFramer` packs it with length prefix
6. `TcpTransport` sends the bytes and waits for a response (with timeout)
7. `LengthPrefixedFramer` unpacks the response
8. `JsonSerializer` deserializes it
9. `MetricsCollector` records the round-trip time
10. `InMemoryTransactionLog` stores the transaction
11. `RichPresenter` displays the result

---

## Symmetry Between Server and Client

Both sides follow the same architectural pattern. This is intentional:

| Concept | Server (C++) | Client (Python) |
|---------|---------------|-----------------|
| Ports | Abstract classes with pure virtual methods | Protocol classes |
| Adapters | Concrete classes | Concrete classes |
| DI Container | Custom with `std::any` + Concepts | Custom with `dict[str, Any]` |
| Composition Root | `main.cpp` | `main.py` |
| Framer | `LengthPrefixedFramer` | `LengthPrefixedFramer` |
| Serializer | `JsonSerializer` | `JsonSerializer` |
| Metrics | `MetricsCollector` | `MetricsCollector` |
| Transaction Log | `InMemoryTransactionLog` | `InMemoryTransactionLog` |
