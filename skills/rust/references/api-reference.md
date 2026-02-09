# Rust API Quick Reference

Quick reference for recently stabilized std library APIs, common crate patterns, and 2024 edition specifics.

## Standard Library — Recent Additions

### `LazyCell` / `LazyLock` (1.80+)

Replaces `lazy_static!` and `once_cell` crates for lazy initialization:

```rust
use std::sync::LazyLock;

static CONFIG: LazyLock<Config> = LazyLock::new(|| {
    Config::from_env().expect("failed to load config")
});

// Thread-safe, initialized on first access
fn get_config() -> &'static Config {
    &CONFIG
}
```

Use `LazyCell` for single-threaded contexts (no `Sync` requirement). Use `LazyLock` for `static` items and shared-across-threads scenarios.

### `#[expect(lint)]` (1.81+)

Better alternative to `#[allow(lint)]` — warns when the lint suppression becomes unnecessary:

```rust
#[expect(unused_variables)]
let x = compute_value();  // If x later gets used, the #[expect] warns

// vs. #[allow(unused_variables)] which silently stays forever
```

### Inline `const` Blocks (1.79+)

Evaluate const expressions inline, even with generic parameters:

```rust
fn needs_alignment<T>() {
    let alignment = const { std::mem::align_of::<T>() };
    assert!(alignment >= 4);
}
```

### Exclusive Range Patterns (1.80+)

```rust
match status_code {
    200..300 => println!("success"),
    300..400 => println!("redirect"),
    400..500 => println!("client error"),
    500..600 => println!("server error"),
    _ => println!("unknown"),
}
```

### Error in `core` (1.81+)

`std::error::Error` is now available as `core::error::Error`, enabling error handling in `no_std` environments.

### Strict Pointer Provenance (1.84+)

APIs for pointer provenance tracking — `addr()`, `with_addr()`, `map_addr()` on raw pointers. Enables tools like Miri to detect pointer misuse.

## 2024 Edition Patterns

### RPIT Lifetime Capture

In the 2024 edition, `impl Trait` return types capture all in-scope lifetimes by default:

```rust
// 2024 edition: &self lifetime is captured automatically by impl Trait
fn get_items(&self) -> impl Iterator<Item = &str> {
    self.items.iter().map(|s| s.as_str())
}

// Problem: caller cannot store the returned iterator beyond the borrow of &self
// because the impl Trait captures the lifetime from &self.
// Fix with use<> to opt out of capturing the self lifetime:
fn make_counter(&self) -> impl Iterator<Item = usize> + use<> {
    let start = self.start;
    (start..).take(self.count)
}
```

The `use<..>` syntax explicitly lists which generic parameters are captured. `use<>` captures nothing. `use<'a, T>` captures only `'a` and `T`. Use `use<>` when the returned type does not actually borrow from any input — without it, the 2024 edition captures all in-scope lifetimes by default, which may unnecessarily restrict callers.

### Unsafe Extern Blocks

```rust
// 2024 edition: explicit unsafe on the block
unsafe extern "C" {
    fn external_function(x: i32) -> i32;

    // Mark specific items as safe if they truly are
    safe fn safe_external(x: i32) -> i32;
}
```

### Unsafe Operations in Unsafe Functions

```rust
// 2024 edition: inner unsafe block required (warning without it)
unsafe fn dangerous_operation(ptr: *const u8) -> u8 {
    unsafe { *ptr }  // explicit unsafe block for the dereference
}
```

This separates "this function has unsafe preconditions" from "these specific operations are unsafe."

### Future in Prelude

```rust
// No import needed in 2024 edition
fn returns_future() -> impl Future<Output = String> {
    async { String::from("hello") }
}
```

## Common Crate Patterns

### `serde` — Serialization

```rust
use serde::{Serialize, Deserialize};

#[derive(Debug, Serialize, Deserialize)]
struct Config {
    name: String,
    #[serde(default = "default_port")]
    port: u16,
    #[serde(skip_serializing_if = "Option::is_none")]
    description: Option<String>,
    #[serde(rename = "type")]
    kind: String,
}

fn default_port() -> u16 { 8080 }
```

Common serde attributes:

| Attribute | Purpose |
|-----------|---------|
| `#[serde(rename = "...")]` | Change field name in serialized form |
| `#[serde(default)]` | Use `Default::default()` for missing fields |
| `#[serde(skip)]` | Exclude field from serialization/deserialization |
| `#[serde(skip_serializing_if = "...")]` | Conditionally skip serialization |
| `#[serde(flatten)]` | Flatten nested struct into parent |
| `#[serde(untagged)]` | Enum without tag field (tries each variant) |
| `#[serde(tag = "type")]` | Internally tagged enum |
| `#[serde(deny_unknown_fields)]` | Error on unexpected fields |

### `tokio` — Async Runtime

#### Task Management

```rust
// Spawn a concurrent task
let handle = tokio::spawn(async move {
    process_data(data).await
});
let result = handle.await?;

// Offload blocking work
let result = tokio::task::spawn_blocking(move || {
    expensive_computation()
}).await?;

// Run on current thread (non-Send futures)
let local = tokio::task::LocalSet::new();
local.run_until(async {
    tokio::task::spawn_local(non_send_future()).await
}).await;
```

#### Channels

```rust
use tokio::sync::{mpsc, oneshot, broadcast, watch};

// mpsc: multiple producers, single consumer
let (tx, mut rx) = mpsc::channel(100);
tx.send(message).await?;
let msg = rx.recv().await;

// oneshot: single value, single use
let (tx, rx) = oneshot::channel();
tx.send(result).ok();
let value = rx.await?;

// broadcast: all receivers see every message
let (tx, _) = broadcast::channel(16);
let mut rx1 = tx.subscribe();
tx.send(event)?;

// watch: latest value only, all receivers see updates
let (tx, rx) = watch::channel(initial_value);
tx.send(new_value)?;
let current = rx.borrow().clone();
```

#### Select

```rust
tokio::select! {
    result = async_operation_1() => {
        handle_result_1(result);
    }
    result = async_operation_2() => {
        handle_result_2(result);
    }
    _ = tokio::time::sleep(Duration::from_secs(5)) => {
        handle_timeout();
    }
}
```

`select!` cancels the losing branches. Two distinct concerns: (1) ensure futures are **cancel-safe** — meaning partial progress is not lost when a branch is dropped mid-await; (2) use `tokio::pin!` to **pin** futures for reuse across loop iterations, since `select!` consumes unpinned futures.

### `clap` — CLI Argument Parsing

```rust
use clap::Parser;

/// A tool for processing data files
#[derive(Parser, Debug)]
#[command(version, about)]
struct Args {
    /// Input file path
    #[arg(short, long)]
    input: PathBuf,

    /// Output format
    #[arg(short, long, default_value = "json")]
    format: String,

    /// Verbose output
    #[arg(short, long, action = clap::ArgAction::Count)]
    verbose: u8,
}

fn main() {
    let args = Args::parse();
}
```

### `tracing` — Structured Logging

```rust
use tracing::{info, warn, error, instrument};

#[instrument(skip(password))]
fn login(username: &str, password: &str) -> Result<Session> {
    info!(username, "login attempt");

    match authenticate(username, password) {
        Ok(session) => {
            info!(session_id = %session.id, "login successful");
            Ok(session)
        }
        Err(e) => {
            warn!(username, error = %e, "login failed");
            Err(e)
        }
    }
}
```

`#[instrument]` automatically creates a span with function arguments. Use `skip` for sensitive data. Use `%` for `Display` formatting and `?` for `Debug` formatting in field values.

## Iterator Patterns

### Chaining and Collecting

```rust
let results: Vec<_> = items.iter()
    .filter(|item| item.is_active())
    .map(|item| item.transform())
    .collect();

// Collect into Result — short-circuits on first Err
let all_parsed: Result<Vec<_>, _> = strings.iter()
    .map(|s| s.parse::<i64>())
    .collect();
```

### Useful Iterator Adaptors

| Method | Purpose |
|--------|---------|
| `.enumerate()` | Attach index to each item |
| `.zip(other)` | Pair items from two iterators |
| `.chain(other)` | Concatenate iterators |
| `.flat_map(f)` | Map then flatten |
| `.filter_map(f)` | Filter and map in one step |
| `.take(n)` / `.skip(n)` | Limit or offset |
| `.peekable()` | Look ahead without consuming |
| `.windows(n)` | Sliding windows (slices only) |
| `.chunks(n)` | Non-overlapping chunks (slices only) |
| `.scan(state, f)` | Stateful transformation |

### Collecting into Different Types

```rust
// Into HashMap
let map: HashMap<_, _> = pairs.into_iter().collect();

// Into String (from chars or &str)
let s: String = chars.into_iter().collect();

// Into Result<Vec<T>, E> (short-circuits on error)
let results: Result<Vec<_>, _> = fallible_iter.collect();

// Partition into two collections
let (evens, odds): (Vec<_>, Vec<_>) = numbers.iter()
    .partition(|&&n| n % 2 == 0);
```

## Recommended Crate Versions

Minimum versions for 2024-edition projects:

| Crate | Version | Purpose |
|-------|---------|---------|
| `thiserror` | 2.0 | Error type derivation |
| `anyhow` | 1.0 | Application error handling |
| `serde` | 1.0 | Serialization framework |
| `tokio` | 1.0 | Async runtime |
| `clap` | 4.0 | CLI argument parsing |
| `tracing` | 0.1 | Structured logging |
| `proptest` | 1.0 | Property-based testing |
| `parking_lot` | 0.12 | Faster mutex/rwlock |
