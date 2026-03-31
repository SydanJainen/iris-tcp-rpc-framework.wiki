# DI Container

## Dependency Injection

Dependency Injection means that an object does not create its own dependencies. Instead, it receives them from the outside. This makes the object easier to test and easier to change.


## Dependency Injection Container

A Dependency Injection Container is a centralized registry that knows how to create and connect all objects. Instead of manually passing dependencies through constructors, you register factories in the container and let it resolve everything.

The container lives in one place: the Composition Root (`main.cpp` / `main.py`). No other file in the project knows about the container or about concrete types.

---

## C++ Dependency Injection Container

### Design

```
Container
├── register<T>(name, factory, singleton?)
├── resolve<T>(name) → T&
│
│  internals:
├── providers_    : map<string, function<any()>>
├── singletons_   : map<string, any>
└── is_singleton_  : map<string, bool>
```

### How it works

1. **Register**: you provide a name, a factory lambda, and bool. True if singleton else False.
2. **Resolve**: you ask for a name and a type. The container calls the factory (or returns the cached singleton) and casts the result to the requested type

### Two levels of type safety

in C++ i can use:

**Abstract classes**

Used by the container to store and resolve objects through a common pointer:

```
IApiFunction
    ├── AddFunc
    ├── ReverseFunc
    ├── MultiplyFunc
    ├── FibonacciFunc
    ├── ToBaseFunc
    └── TfidfFunc
```

The Dispatcher holds `std::unique_ptr<IApiFunction>` pointers. It doesn't know which concrete function it's calling.

**Concepts**

A Concept is a  new feature of C++ 20 and it is a rule that a type must satisfy to be accepted by the compiler. If a type doesn't match, the code doesn't compile raising an error.

Without Concepts, registering a wrong type in the container produces a logical errors. 
With Concepts, the error says: "type X does not satisfy Concept Y".

### Why both?

| Mechanism | When it acts | Purpose |
|-----------|-------------|---------|
| Abstract class | Runtime | Container stores polymorphic objects via pointers |
| Concept | Compile-time | Compiler verifies type compatibility before building |

---

## Python DI Container

### Design

```
Container
├── register(name, factory, singleton=False)
├── resolve(name) → Any
│
│  internals:
├── _providers  : dict[str, tuple[Callable, bool]]
└── _singletons : dict[str, Any]
```

### How it works

1. **Register**: name + factory callable + singleton flag
2. **Resolve**: call the factory (or return cached singleton)

### Protocol classes as ports

Python uses `Protocol` to define structural interfaces. A Protocol says "any object with these methods is accepted".

---

## Side-by-side Comparison

| Aspect | C++ | Python |
|--------|-------|--------|
| Port definition | Abstract class with `virtual ... = 0` | `Protocol` class |
| Container storage | `std::map<std::string, std::any>` | `dict[str, Any]` |
| Factory | `std::function<std::any()>` | `Callable[[], Any]` |
| Resolve | `container.resolve<IType>("name")` | `container.resolve("name")` |

---

## Testability using DI

The DI Container makes unit testing straightforward. Instead of real adapters, you register mocks:

### Why this works

Because every dependency is injected through the container, you can replace any piece with a mock. The class under test doesn't know (and doesn't care) whether it's talking to a real TCP socket or a mock that returns hardcoded data.

