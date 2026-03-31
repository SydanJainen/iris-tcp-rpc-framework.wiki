Iris is a  TCP RPC framework that exposes C++ functions to a Python client over a JSON protocol.
Both sides share the same hexagonal architecture with DI containers, making every component testable and swappable.

---

## Quick Start

```bash
docker-compose up
```

The server starts listening on port 5555.

```
> add 10 32
Result: 42

> reverse hello
Result: "olleh"

> history
> metrics
```

---

## Wiki Pages

| Page | Content |
|------|---------|
| [Architecture Overview](Architecture-Overview) | System structure, layers, hexagonal, SOLID principles |
| [DI Container](DI-Container) | Custom DI Containers for C++20 and Python, Concepts, testability |
| [Protocol](Protocol) | Length-prefixed JSON framing, message format, error codes, system commands |
| [Metrics and Transaction Log](Metrics-and-Transaction-Log) | Performance metrics, transaction history, UUID tracking |
| [Use Cases](Use-Cases) | All use cases with main and alternative flows |
| [Diagrams](Diagrams) | UML class diagrams, sequence diagrams, flowcharts, use case diagrams |

---

## Project Structure

```
iris-tcp-rpc-framework/
├── docker-compose.yml
├── server/                     C++20 TCP server
│   ├── CMakeLists.txt
│   ├── Dockerfile
│   └── src/
│       ├── main.cpp            Composition Root
│       ├── container.h         DI Container
│       ├── ports/              Abstract interfaces
│       ├── adapters/           Concrete implementations
│       └── domain/             API functions
│
└── client/                     Python client
    ├── pyproject.toml
    ├── Dockerfile
    └── src/
        ├── main.py             Composition Root
        ├── container.py        DI Container
        ├── ports/              Protocol classes
        ├── adapters/           Concrete implementations
        └── presentation/       TUI (rich)
```

---

## Key Design Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Architecture | Ports & Adapters | Every component is testable and replaceable |
| DI Container | Custom, no libraries | Full control, same pattern on both sides |
| Protocol | Length-prefixed JSON | Robust framing, human-readable, zero dependencies |
| Transaction IDs | UUID v4 | Unique across clients, ready for multi-client |
| TUI | `rich` library | Professional output with a single dependency |

---

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Server | C++20 (gcc), CMake |
| Client | Python 3.11+, rich |
| Containerization | Docker, docker-compose |
| Version control | Git, GitHub |
