# Modern JavaScript API Reference

Quick reference for modern Web APIs and ES2024/2025 features with usage examples and support status.

## ES2024 Features

### Promise.withResolvers()

Returns `{ promise, resolve, reject }` — the resolve/reject functions live in the same scope as the promise.

```js
const { promise, resolve, reject } = Promise.withResolvers();

// Pass resolve/reject to callbacks, event handlers, etc.
socket.onmessage = (msg) => resolve(msg.data);
socket.onerror = (err) => reject(err);

const result = await promise;
```

**Replaces:** The closure-extraction antipattern:
```js
// Old pattern — avoid
let resolve, reject;
const promise = new Promise((res, rej) => { resolve = res; reject = rej; });
```

### Object.groupBy() / Map.groupBy()

Group array elements by a computed key.

```js
const items = [
  { type: 'fruit', name: 'apple' },
  { type: 'vegetable', name: 'carrot' },
  { type: 'fruit', name: 'banana' }
];

const grouped = Object.groupBy(items, item => item.type);
// { fruit: [{...}, {...}], vegetable: [{...}] }

// Use Map.groupBy when keys aren't strings
const byLength = Map.groupBy(items, item => item.name.length);
```

**Note:** `Object.groupBy` returns a null-prototype object. Use `Map.groupBy` when keys are objects or other non-string values.

### String Well-Formedness

```js
const s = 'hello \uD800 world';

s.isWellFormed();   // false (lone surrogate)
s.toWellFormed();   // 'hello \uFFFD world' (replaces with U+FFFD)
```

Use before passing strings to APIs that require well-formed UTF-16 (e.g., `encodeURIComponent`).

### RegExp v Flag

Enables set operations in character classes:

```js
// Intersection: match Greek letters that are also uppercase
/[\p{Script=Greek}&&\p{Uppercase_Letter}]/v

// Subtraction: match all letters except ASCII
/[\p{Letter}--[a-zA-Z]]/v

// Union (always worked, but cleaner syntax)
/[\p{Decimal_Number}\p{Letter}]/v
```

### ArrayBuffer.transfer()

Transfer ownership of buffer data to a new buffer:

```js
const buf1 = new ArrayBuffer(16);
const buf2 = buf1.transfer();      // buf1 is now detached (0 bytes)
const buf3 = buf2.transfer(32);    // transfer buf2 and resize to 32 bytes
```

## ES2025 Features

### Set Methods

Seven methods for set operations. All return a new Set.

```js
const a = new Set([1, 2, 3, 4]);
const b = new Set([3, 4, 5, 6]);

a.intersection(b);        // Set {3, 4}
a.union(b);                // Set {1, 2, 3, 4, 5, 6}
a.difference(b);           // Set {1, 2}
a.symmetricDifference(b);  // Set {1, 2, 5, 6}

a.isSubsetOf(b);           // false
a.isSupersetOf(b);         // false
a.isDisjointFrom(b);       // false
```

### Iterator Helpers

Chain operations on iterators without converting to arrays:

```js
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

// Convert any iterable to an iterator with helpers
const entries = Iterator.from(map.entries())
  .filter(([k, v]) => v > threshold)
  .toArray();
```

Available methods: `.map()`, `.filter()`, `.take()`, `.drop()`, `.flatMap()`, `.reduce()`, `.toArray()`, `.forEach()`, `.some()`, `.every()`, `.find()`.

### Promise.try()

Wrap a function (sync or async) in a promise. Catches synchronous throws as rejections:

```js
// Before: sync throw bypasses .catch()
function getData() { throw new Error('sync error'); }
Promise.resolve().then(getData).catch(handleError);  // works but awkward

// After: clean and handles both sync and async
Promise.try(getData).catch(handleError);
```

### Import Attributes

Required for importing JSON (and eventually other non-JS modules):

```js
// Static import
import config from './config.json' with { type: 'json' };

// Dynamic import
const { default: data } = await import('./data.json', {
  with: { type: 'json' }
});
```

### RegExp.escape()

Escape special regex characters in a string:

```js
const userInput = 'price is $9.99 (USD)';
const pattern = new RegExp(RegExp.escape(userInput));
// Matches literal: "price is $9.99 (USD)"
```

## Web APIs

### AbortController / AbortSignal

#### Basic Cancellation

```js
const controller = new AbortController();

fetch('/api/data', { signal: controller.signal })
  .then(r => r.json())
  .catch(err => {
    if (err.name === 'AbortError') console.log('Cancelled');
  });

// Cancel the request
controller.abort();
```

#### Timeout

```js
// Auto-abort after 5 seconds (throws TimeoutError, not AbortError)
fetch('/api/data', { signal: AbortSignal.timeout(5000) });
```

#### Composite Signals

```js
const controller = new AbortController();
const signal = AbortSignal.any([
  controller.signal,          // manual cancellation
  AbortSignal.timeout(10000)  // 10s timeout
]);

fetch('/api/data', { signal });
```

#### Event Listener Cleanup

```js
const controller = new AbortController();

element.addEventListener('click', onClick, { signal: controller.signal });
element.addEventListener('keydown', onKey, { signal: controller.signal });
window.addEventListener('resize', onResize, { signal: controller.signal });

// Remove ALL listeners at once
controller.abort();
```

This is the recommended pattern for cleaning up multiple event listeners, replacing manual `removeEventListener` calls. Especially useful in classes and components with lifecycle methods.

### structuredClone()

Deep clone objects. Handles types that `JSON.parse(JSON.stringify())` cannot:

```js
const original = {
  date: new Date(),
  data: new Map([['key', 'value']]),
  buffer: new ArrayBuffer(8),
  nested: { set: new Set([1, 2, 3]) }
};

const clone = structuredClone(original);
// All nested types preserved, fully independent copy
```

**Cannot clone:** Functions, DOM nodes, property descriptors, prototype chains. `Error` objects have limited cloning support in recent engines — check target runtime.

### EventTarget / CustomEvent

Build event-driven architectures without libraries:

```js
class EventBus extends EventTarget {
  /**
   * @param {string} eventName
   * @param {unknown} [detail]
   */
  emit(eventName, detail) {
    this.dispatchEvent(new CustomEvent(eventName, { detail }));
  }

  /**
   * @param {string} eventName
   * @param {(event: CustomEvent) => void} handler
   * @param {AbortSignal} [signal]
   */
  on(eventName, handler, signal) {
    this.addEventListener(eventName, /** @type {EventListener} */ (handler), { signal });
  }
}
```

### crypto.randomUUID()

```js
const id = crypto.randomUUID();
// '3b241101-e2bb-4d7a-8702-9e0f8d5f1c70'
```

### URL / URLSearchParams

```js
const url = new URL('/api/search', 'https://example.com');
url.searchParams.set('q', 'hello world');
url.searchParams.set('page', '2');
// 'https://example.com/api/search?q=hello+world&page=2'

// Parse query strings
const params = new URLSearchParams(window.location.search);
const query = params.get('q');
```

### Streams

#### ReadableStream Processing

```js
const response = await fetch('/api/large-data');
let total = 0;

for await (const chunk of response.body) {
  total += chunk.byteLength;
  process(chunk);
}
```

#### TransformStream

```js
const { readable, writable } = new TransformStream({
  transform(chunk, controller) {
    controller.enqueue(chunk.toUpperCase());
  }
});
```

### BroadcastChannel

Cross-tab communication:

```js
const channel = new BroadcastChannel('app-events');

// Send
channel.postMessage({ type: 'logout' });

// Receive (in other tabs)
channel.onmessage = (event) => {
  if (event.data.type === 'logout') {
    // Handle logout in this tab
  }
};
```

## Error Types Reference

| Type | When Thrown | Check |
|------|-----------|-------|
| `AbortError` | `AbortController.abort()` | `err.name === 'AbortError'` |
| `TimeoutError` | `AbortSignal.timeout()` expires | `err.name === 'TimeoutError'` |
| `AggregateError` | `Promise.any()` all reject, or manual | `err instanceof AggregateError` |
| `TypeError` | Type mismatch, null access | `err instanceof TypeError` |
| `RangeError` | Value out of range | `err instanceof RangeError` |
| `SyntaxError` | Parse failures (JSON.parse, eval) | `err instanceof SyntaxError` |

## Support Status Key

| Label | Meaning |
|-------|---------|
| **Baseline Widely Available** | Supported in all major browsers for 30+ months |
| **Baseline Newly Available** | Supported in all major browsers, but for less than 30 months |
| **Stage 4 / ESnnnn** | In the ECMAScript spec, check engine versions |
| **Stage 3** | Near-final spec, may ship in some engines. Check before using. |
