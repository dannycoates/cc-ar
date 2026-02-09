# Modern API & Feature Reference

Quick reference for ES2024/2025 features, Web APIs, and TypeScript compiler features with usage examples and runtime support status.

## ES2024 Features (Stable)

### Promise.withResolvers()

Returns `{ promise, resolve, reject }` — the resolve/reject functions live in the same scope as the promise.

```typescript
const { promise, resolve, reject } = Promise.withResolvers<string>();

socket.onmessage = (msg) => resolve(msg.data);
socket.onerror = (err) => reject(err);

const result = await promise;
```

**Replaces** the closure-extraction antipattern with `let resolve; new Promise(r => { resolve = r })`.

### Object.groupBy() / Map.groupBy()

Group array elements by a computed key:

```typescript
const items = [
  { type: 'fruit', name: 'apple' },
  { type: 'vegetable', name: 'carrot' },
  { type: 'fruit', name: 'banana' },
];

const grouped = Object.groupBy(items, item => item.type);
// { fruit: [{...}, {...}], vegetable: [{...}] }

// Use Map.groupBy when keys aren't strings
const byLength = Map.groupBy(items, item => item.name.length);
```

`Object.groupBy` returns a null-prototype object. Use `Map.groupBy` when keys are objects or other non-string values.

### String Well-Formedness

```typescript
const s = 'hello \uD800 world';
s.isWellFormed();   // false (lone surrogate)
s.toWellFormed();   // 'hello \uFFFD world'
```

Use before passing strings to APIs that require well-formed UTF-16 (e.g., `encodeURIComponent`).

### RegExp v Flag

Set operations in character classes:

```typescript
// Intersection: Greek uppercase letters
/[\p{Script=Greek}&&\p{Uppercase_Letter}]/v

// Subtraction: all letters except ASCII
/[\p{Letter}--[a-zA-Z]]/v
```

### ArrayBuffer.transfer()

```typescript
const buf1 = new ArrayBuffer(16);
const buf2 = buf1.transfer();      // buf1 is now detached
const buf3 = buf2.transfer(32);    // transfer and resize to 32 bytes
```

## ES2025 Features (Stable)

### Set Methods

Seven methods for set operations. All return a new Set:

```typescript
const a = new Set([1, 2, 3, 4]);
const b = new Set([3, 4, 5, 6]);

a.intersection(b);        // Set {3, 4}
a.union(b);               // Set {1, 2, 3, 4, 5, 6}
a.difference(b);          // Set {1, 2}
a.symmetricDifference(b); // Set {1, 2, 5, 6}

a.isSubsetOf(b);          // false
a.isSupersetOf(b);        // false
a.isDisjointFrom(b);      // false
```

### Iterator Helpers

Chain operations on iterators without converting to arrays:

```typescript
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

const result = naturals()
  .filter(n => n % 2 === 0)
  .map(n => n ** 2)
  .take(5)
  .toArray();
// [4, 16, 36, 64, 100]
```

Available: `.map()`, `.filter()`, `.take()`, `.drop()`, `.flatMap()`, `.reduce()`, `.toArray()`, `.forEach()`, `.some()`, `.every()`, `.find()`.

### Promise.try()

Wrap a sync-or-async function in a promise, catching synchronous throws:

```typescript
Promise.try(() => JSON.parse(untrustedInput)).catch(handleError);
```

### Import Attributes

```typescript
import config from './config.json' with { type: 'json' };

const { default: data } = await import('./data.json', {
  with: { type: 'json' }
});
```

### RegExp.escape()

```typescript
const userInput = 'price is $9.99 (USD)';
const pattern = new RegExp(RegExp.escape(userInput));
```

## Emerging Features (Stage 3-4)

| Feature | Status | Runtime Support | Notes |
|---------|--------|----------------|-------|
| Temporal API | Stage 3 | Chrome 144+, Firefox 139+ | No Safari. Use polyfill if needed. |
| `using` / Explicit Resource Management | Stage 3 | Chrome 134+ | Not yet cross-browser. Requires `esnext.disposable` lib. |
| `Error.isError()` | Stage 4, ES2026 | Limited | Cross-realm Error detection |
| `import defer` | Stage 4, ES2026 | Limited | Lazy module evaluation |

Prefer stable features. For Stage 3 features, check target runtime support before adopting.

## Web APIs

### AbortController / AbortSignal

#### Composite Signals with Timeout

```typescript
const controller = new AbortController();
const signal = AbortSignal.any([
  controller.signal,
  AbortSignal.timeout(5000)
]);

try {
  const response = await fetch(url, { signal });
} catch (err) {
  if (err instanceof DOMException) {
    if (err.name === 'TimeoutError') { /* timed out */ }
    else if (err.name === 'AbortError') { /* user cancelled */ }
  } else throw err;
}
```

#### Event Listener Cleanup

```typescript
const controller = new AbortController();

element.addEventListener('click', onClick, { signal: controller.signal });
element.addEventListener('keydown', onKey, { signal: controller.signal });

// Remove ALL listeners at once
controller.abort();
```

### structuredClone()

```typescript
const clone = structuredClone(original);
// Handles Date, Map, Set, ArrayBuffer, nested objects
// Cannot clone: Functions, DOM nodes, property descriptors, prototype chains
```

### EventTarget / CustomEvent

```typescript
class EventBus extends EventTarget {
  emit(name: string, detail?: unknown): void {
    this.dispatchEvent(new CustomEvent(name, { detail }));
  }

  on(name: string, handler: (e: CustomEvent) => void, signal?: AbortSignal): void {
    this.addEventListener(name, handler as EventListener, { signal });
  }
}
```

### Other Stable APIs

| API | Use Case |
|-----|----------|
| `crypto.randomUUID()` | Generate UUIDs |
| `navigator.sendBeacon()` | Reliable telemetry on page unload |
| `URL` / `URLSearchParams` | URL manipulation without string hacking |
| `TextEncoder` / `TextDecoder` | String-to-bytes conversion |
| `ReadableStream` / `WritableStream` | Streaming data processing |
| `BroadcastChannel` | Cross-tab communication |

## TypeScript Compiler Features (5.4-5.8)

### TypeScript 5.4

- **`NoInfer<T>`**: Blocks inference from specific generic positions
- **Narrowing in closures**: After last assignment, closures see narrowed types

### TypeScript 5.5

- **Inferred type predicates**: Type guards auto-inferred from function bodies. `filter(x => x !== null)` produces narrowed arrays.
- **Constant indexed access narrowing**: `obj[key]` narrowable when both are constant
- **`isolatedDeclarations`**: Generates `.d.ts` without full type-checking (faster builds)

### TypeScript 5.6

- **Disallowed nullish/truthy checks**: Flags always-truthy conditions (`if ({})`)
- **`--noUncheckedSideEffectImports`**: Errors on unresolvable side-effect imports
- **Iterator helper types**: `IteratorObject`, `ArrayIterator`, `MapIterator`, etc.
- **Region-prioritized diagnostics**: Editor diagnostics focus on visible region first

### TypeScript 5.7

- **`--target es2024`**: `SharedArrayBuffer`, `Object.groupBy`, `Promise.withResolvers` lib support
- **Uninitialized variable checks**: Detects variables declared but never assigned
- **`--rewriteRelativeImportExtensions`**: Rewrites `.ts` → `.js` in emitted imports

### TypeScript 5.8

- **`--erasableSyntaxOnly`**: Restricts to syntax that can be type-erased (for Node.js direct execution)
- **Checked conditional returns**: Branch-level return type checking in conditional expressions
- **`require("esm")` support**: CJS modules can `require()` ESM under `nodenext`
- **`--module node18`**: Stable module option for Node.js 18

## Error Types Reference

| Type | When Thrown | Check |
|------|-----------|-------|
| `AbortError` | `AbortController.abort()` | `err.name === 'AbortError'` |
| `TimeoutError` | `AbortSignal.timeout()` expires | `err.name === 'TimeoutError'` |
| `AggregateError` | `Promise.any()` all reject, or manual | `err instanceof AggregateError` |
| `TypeError` | Type mismatch, null access | `err instanceof TypeError` |
| `SuppressedError` | Disposal error during `using` cleanup | `err instanceof SuppressedError` |

## Support Status Key

| Label | Meaning |
|-------|---------|
| **Baseline Widely Available** | Supported in all major browsers for 30+ months |
| **Baseline Newly Available** | Supported in all major browsers, but for less than 30 months |
| **Stage 4 / ESnnnn** | In the ECMAScript spec, check engine versions |
| **Stage 3** | Near-final spec, may ship in some engines. Check before using. |
