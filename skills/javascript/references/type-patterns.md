# Advanced JSDoc Type Patterns

Detailed patterns for type modeling in JavaScript with JSDoc annotations checked by TypeScript. These patterns go beyond the basics covered in SKILL.md.

## Branded Types

Create nominally distinct types from the same underlying type to prevent accidental interchange:

```js
/**
 * @typedef {string & { __brand: 'UserId' }} UserId
 * @typedef {string & { __brand: 'EmailAddress' }} EmailAddress
 */

/**
 * @param {string} id
 * @returns {UserId}
 */
function createUserId(id) {
  if (!id || typeof id !== 'string') throw new Error('Invalid user ID');
  return /** @type {UserId} */ (id);
}

/**
 * @param {UserId} userId - Only accepts branded UserId, not plain strings
 */
function lookupUser(userId) {
  // ...
}
```

Branded types enforce that values pass through validation constructors before use. A plain `string` cannot be passed where `UserId` is expected.

## Function Overloads

Define multiple signatures for a function using `@overload` (TS 5.0+):

```js
/**
 * @overload
 * @param {string} value
 * @returns {number}
 */
/**
 * @overload
 * @param {number} value
 * @returns {string}
 */
/**
 * @param {string | number} value
 * @returns {string | number}
 */
function convert(value) {
  if (typeof value === 'string') return parseInt(value, 10);
  return String(value);
}
```

The final signature is the implementation signature — it must be compatible with all overloads but is not visible to callers. Callers see only the `@overload` signatures.

## Complex Generics

### Generic Classes

```js
/**
 * @template T
 */
class TypedEventEmitter {
  /** @type {Map<string, Set<(data: T) => void>>} */
  #listeners = new Map();

  /**
   * @param {string} event
   * @param {(data: T) => void} listener
   */
  on(event, listener) {
    if (!this.#listeners.has(event)) {
      this.#listeners.set(event, new Set());
    }
    this.#listeners.get(event)?.add(listener);
  }

  /**
   * @param {string} event
   * @param {T} data
   */
  emit(event, data) {
    this.#listeners.get(event)?.forEach(fn => fn(data));
  }
}
```

### Multi-Parameter Generics

```js
/**
 * @template K, V
 * @typedef {Object} CacheEntry
 * @property {K} key
 * @property {V} value
 * @property {number} expiresAt
 */

/**
 * @template K, V
 * @param {Map<K, CacheEntry<K, V>>} cache
 * @param {K} key
 * @returns {V | undefined}
 */
function getCached(cache, key) {
  const entry = cache.get(key);
  if (!entry || entry.expiresAt < Date.now()) return undefined;
  return entry.value;
}
```

### Constrained Generics

```js
/**
 * @template {{ id: string }} T
 * @param {T[]} items
 * @returns {Map<string, T>}
 */
function indexById(items) {
  return new Map(items.map(item => [item.id, item]));
}
```

## Mapped and Utility Types

Use TypeScript utility types directly in JSDoc:

```js
/** @type {Partial<ElevatorState>} */
const update = { status: 'idle' };

/** @type {Readonly<ElevatorState>} */
const snapshot = Object.freeze(getState());

/** @type {Pick<ElevatorState, 'index' | 'status'>} */
const summary = { index: 0, status: 'idle' };

/** @type {Omit<ElevatorState, 'destinationFloor'>} */
const basic = { index: 0, status: 'idle' };

/** @type {Record<string, number>} */
const scores = {};
```

## Callback and Event Types

### Typed Callbacks

```js
/**
 * @callback EventHandler
 * @param {CustomEvent<{ floor: number }>} event
 * @returns {void}
 */

/**
 * @param {string} eventName
 * @param {EventHandler} handler
 */
function subscribe(eventName, handler) {
  // ...
}
```

### Event Map Pattern

```js
/**
 * @typedef {Object} GameEvents
 * @property {{ floor: number }} elevatorArrived
 * @property {{ passengerId: string }} passengerBoarded
 * @property {null} simulationReset
 */

/**
 * @template {keyof GameEvents} K
 * @param {K} event
 * @param {GameEvents[K]} detail
 */
function emit(event, detail) {
  // Type-safe event emission
}
```

## Type Narrowing Patterns

TypeScript narrows types in JS files through standard JavaScript checks:

### typeof Guards

```js
/** @param {string | number | null} value */
function process(value) {
  if (value === null) return;           // narrowed: string | number
  if (typeof value === 'string') {
    return value.toUpperCase();         // narrowed: string
  }
  return value.toFixed(2);             // narrowed: number
}
```

### instanceof Guards

```js
/** @param {Error | string} err */
function formatError(err) {
  if (err instanceof TypeError) {
    return `Type error: ${err.message}`;  // narrowed: TypeError
  }
  if (err instanceof Error) {
    return err.message;                    // narrowed: Error
  }
  return err;                              // narrowed: string
}
```

### Property Checks

```js
/** @param {Success | Failure} result */
function unwrap(result) {
  if ('value' in result) {
    return result.value;    // narrowed: Success
  }
  throw result.error;       // narrowed: Failure
}
```

### Assertion Functions

```js
/**
 * @param {unknown} value
 * @param {string} [message]
 * @returns {asserts value}
 */
function assert(value, message) {
  if (!value) throw new Error(message ?? 'Assertion failed');
}

/**
 * @param {unknown} value
 * @returns {asserts value is string}
 */
function assertString(value) {
  if (typeof value !== 'string') throw new TypeError('Expected string');
}
```

## Enum Alternatives

Do not use `@enum` — it is deprecated in TypeScript 7. Use these patterns instead:

### String Literal Unions

```js
/** @typedef {'idle' | 'moving' | 'stopped' | 'loading'} ElevatorStatus */
```

### Const Object with `as const` Equivalent

```js
const Direction = /** @type {const} */ ({
  UP: 'up',
  DOWN: 'down',
  NONE: 'none'
});

/** @typedef {typeof Direction[keyof typeof Direction]} DirectionValue */
```

This gives both runtime values (`Direction.UP`) and a type (`DirectionValue`) that is `'up' | 'down' | 'none'`.

## Type Declaration Files

For global types or complex type-only definitions, use `.d.ts` files alongside JavaScript:

```ts
// src/globals.d.ts
interface Window {
  __APP_CONFIG__: {
    apiUrl: string;
    debug: boolean;
  };
}
```

```ts
// src/types/events.d.ts
interface GameEventMap {
  'simulation:tick': { dt: number; time: number };
  'simulation:reset': null;
  'game:win': { score: number };
}
```

`.d.ts` files are picked up automatically by the TypeScript checker when included in `jsconfig.json`. Use them for types that are consumed across many files or that are awkward to express in JSDoc.

## TypeScript 7 Migration Notes

TypeScript 7 ("Corsa") is an announced ground-up rewrite. Expected changes affecting JSDoc usage:

**Dropped:**
- `@enum` tag — use string literal unions or const objects
- `@constructor` tag — use ES `class` syntax

**Retained:**
- `@typedef`, `@type`, `@param`, `@returns`, `@template`, `@callback`
- `@import`, `@satisfies`, `@overload`
- All control flow narrowing

**Action:** Audit existing code for `@enum` and `@constructor` usage. Replace with the alternatives shown above. TypeScript 6 will serve as a bridge release with deprecation warnings.
