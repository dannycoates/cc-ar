# Advanced Rust Type Patterns

Detailed type design patterns beyond the essentials covered in SKILL.md. Consult when designing complex APIs, modeling domain types, or choosing between abstraction strategies.

## Generic Newtypes

Wrap generic types to add domain meaning while preserving generic flexibility:

```rust
struct Id<T>(u64, std::marker::PhantomData<T>);

impl<T> Id<T> {
    fn new(id: u64) -> Self { Self(id, std::marker::PhantomData) }
    fn as_u64(&self) -> u64 { self.0 }
}

// Now Id<User> and Id<Order> are incompatible types
fn get_user(id: Id<User>) -> Result<User> { /* ... */ }
fn get_order(id: Id<Order>) -> Result<Order> { /* ... */ }
```

Derive `Clone`, `Copy`, `Debug`, `PartialEq`, `Eq`, `Hash` as needed. Implement `Display` and `FromStr` for serialization boundaries.

## Typestate with Enums

For typestate where states carry different data, use an enum instead of phantom types:

```rust
enum Pipeline {
    Idle,
    Fetching { url: String, started: Instant },
    Processing { data: Vec<u8>, stage: usize },
    Complete { result: Output },
    Failed { error: PipelineError },
}

impl Pipeline {
    fn start_fetch(self, url: String) -> Result<Self, PipelineError> {
        match self {
            Pipeline::Idle => Ok(Pipeline::Fetching {
                url,
                started: Instant::now(),
            }),
            other => Err(PipelineError::InvalidTransition {
                from: format!("{other:?}"),
                action: "start_fetch",
            }),
        }
    }
}
```

This trades compile-time state enforcement for runtime checks, but is simpler when the number of states is large or state data varies significantly. Use phantom-type typestates when the invalid transitions are dangerous; use enum typestates when you need runtime flexibility or serialization.

## Sealed Trait Implementations

### Basic Sealed Trait

```rust
mod private {
    pub trait Sealed {}
}

pub trait Plugin: private::Sealed {
    fn name(&self) -> &str;
    fn execute(&self, ctx: &mut Context) -> Result<()>;
}

// Only types in this crate can implement Plugin
pub struct BuiltinPlugin;
impl private::Sealed for BuiltinPlugin {}
impl Plugin for BuiltinPlugin {
    fn name(&self) -> &str { "builtin" }
    fn execute(&self, ctx: &mut Context) -> Result<()> { /* ... */ }
}
```

### Sealed Method Pattern

Seal individual methods rather than the entire trait using a private type in the method signature:

```rust
mod private {
    pub struct Token;
}

pub trait Codec {
    // Public, implementable
    fn encode(&self, data: &[u8]) -> Vec<u8>;

    // Sealed — cannot be overridden outside this crate
    fn internal_validate(&self, _token: private::Token) -> bool {
        true
    }
}
```

## Builder with Validation

Combine the builder pattern with compile-time guarantees for required fields:

```rust
struct NoHost;
struct HasHost(String);

struct ServerConfigBuilder<H> {
    host: H,
    port: u16,
    timeout: Option<Duration>,
}

impl ServerConfigBuilder<NoHost> {
    fn new(port: u16) -> Self {
        Self { host: NoHost, port, timeout: None }
    }

    fn host(self, host: impl Into<String>) -> ServerConfigBuilder<HasHost> {
        ServerConfigBuilder {
            host: HasHost(host.into()),
            port: self.port,
            timeout: self.timeout,
        }
    }
}

impl ServerConfigBuilder<HasHost> {
    fn build(self) -> ServerConfig {
        ServerConfig {
            host: self.host.0,
            port: self.port,
            timeout: self.timeout,
        }
    }
}

// Shared methods available in any state
impl<H> ServerConfigBuilder<H> {
    fn timeout(mut self, duration: Duration) -> Self {
        self.timeout = Some(duration);
        self
    }
}
```

`build()` only exists on `ServerConfigBuilder<HasHost>`, so forgetting to set `host` is a compile error. This scales well with 2-3 required fields but becomes verbose with more — consider `derive_builder` or `bon` crates for complex cases.

## `Cow` Patterns

`Cow<'_, T>` (Clone on Write) avoids unnecessary allocations when data might be borrowed or owned:

```rust
use std::borrow::Cow;

fn normalize_path(path: &str) -> Cow<'_, str> {
    if path.contains("//") {
        // Allocation needed — return owned
        Cow::Owned(path.replace("//", "/"))
    } else {
        // No allocation — return borrowed
        Cow::Borrowed(path)
    }
}
```

Use `Cow` in function return types when the common case avoids allocation. Accept `impl Into<Cow<'_, str>>` in parameters when the caller may have either borrowed or owned data.

### `Cow` in Structs

```rust
struct LogEntry<'a> {
    message: Cow<'a, str>,
    level: Level,
}

impl<'a> LogEntry<'a> {
    fn into_owned(self) -> LogEntry<'static> {
        LogEntry {
            message: Cow::Owned(self.message.into_owned()),
            level: self.level,
        }
    }
}
```

## Zero-Cost Abstraction Techniques

### Monomorphization via Generics

```rust
fn process<R: Read>(reader: R) -> Result<Data> {
    // Compiler generates a specialized version for each concrete R
    // No dynamic dispatch overhead
}
```

### Trait Objects for Dynamic Dispatch

```rust
fn process(reader: &mut dyn Read) -> Result<Data> {
    // Single compiled function, virtual dispatch per method call
    // Smaller binary, slower per-call
}
```

**When to choose which:**

| Criterion | Generics (static) | Trait objects (dynamic) |
|-----------|-------------------|------------------------|
| Performance | Zero-cost, inlined | vtable indirection |
| Binary size | Larger (monomorphized) | Smaller (one copy) |
| Flexibility | Type known at compile time | Type chosen at runtime |
| Object safety | Not required | Trait must be object-safe |

Use generics by default. Switch to `dyn Trait` when you need heterogeneous collections, plugin architectures, or when monomorphization bloat is a measured problem.

## Smart Pointer Patterns

### `Arc<T>` + `Mutex<T>` for Shared Mutable State

```rust
use std::sync::{Arc, Mutex};

let state = Arc::new(Mutex::new(AppState::new()));
let state_clone = Arc::clone(&state);

tokio::spawn(async move {
    let mut guard = state_clone.lock().unwrap();
    guard.update();
    // guard drops here, releasing the lock
});
```

Prefer `parking_lot::Mutex` for better performance in contended scenarios. Prefer message passing (`mpsc` channels) over shared state when possible.

### `Arc<RwLock<T>>` for Read-Heavy Workloads

```rust
use std::sync::{Arc, RwLock};

let cache = Arc::new(RwLock::new(HashMap::new()));

// Multiple concurrent readers
let value = cache.read().unwrap().get("key").cloned();

// Exclusive writer
cache.write().unwrap().insert("key".into(), value);
```

## Conversion Traits

Implement the standard conversion traits for interoperability:

| Trait | Purpose | Example |
|-------|---------|---------|
| `From<T>` / `Into<T>` | Infallible conversion | `impl From<u32> for UserId` |
| `TryFrom<T>` / `TryInto<T>` | Fallible conversion | `impl TryFrom<String> for Email` |
| `AsRef<T>` / `AsMut<T>` | Cheap reference conversion | `impl AsRef<str> for Username` |
| `Deref` / `DerefMut` | Smart pointer behavior | `impl Deref for Username { type Target = str; }` |

Implement `From` rather than `Into` — the `Into` impl is derived automatically. Use `TryFrom` for conversions that can fail (e.g., validating an email string). Avoid `Deref` for newtypes unless the wrapper genuinely acts as a smart pointer; prefer explicit `AsRef` or named accessor methods.

## Derive Macro Guidelines

Common derive combinations by use case:

| Use Case | Derives |
|----------|---------|
| Value type (ID, amount) | `Clone, Copy, Debug, PartialEq, Eq, Hash` |
| Data struct | `Clone, Debug, PartialEq` |
| Error type | `Debug, thiserror::Error` |
| Serializable data | `Clone, Debug, serde::Serialize, serde::Deserialize` |
| Enum variants | `Clone, Debug, PartialEq, Eq` |

Always derive `Debug`. Add `PartialEq` / `Eq` when equality comparison is meaningful. Add `Hash` when the type will be used as a map key or set element. Add `Copy` only for small, stack-allocated types.
