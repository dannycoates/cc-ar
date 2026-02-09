# Advanced TypeScript Type Patterns

Detailed patterns for type modeling in TypeScript. These patterns go beyond the basics covered in SKILL.md.

## Template Literal Types

Build string types from other types using template syntax. Combine with unions for cross-multiplication:

```typescript
type Color = 'red' | 'green' | 'blue';
type Size = 'small' | 'large';
type Style = `${Color}-${Size}`;
// 'red-small' | 'red-large' | 'green-small' | 'green-large' | 'blue-small' | 'blue-large'
```

### Pattern Validation

Enforce string patterns at the type level:

```typescript
type StripeCustomerId = `cus_${string}`;
type SemVer = `v${number}.${number}.${number}`;
type HexColor = `#${string}`;

function processCustomer(id: StripeCustomerId) { /* ... */ }
processCustomer('cus_abc123');  // OK
processCustomer('usr_abc123');  // Error
```

### Dynamic Key Generation

Combine template literals with mapped types for type-safe event handlers:

```typescript
type EventHandlers<T> = {
  [K in keyof T & string as `on${Capitalize<K>}`]: (value: T[K]) => void;
};

interface FormFields {
  name: string;
  age: number;
}

type FormHandlers = EventHandlers<FormFields>;
// { onName: (value: string) => void; onAge: (value: number) => void }
```

### String Inference with `infer`

Extract parts of string types:

```typescript
type ExtractParam<T extends string> =
  T extends `${string}:${infer Param}/${infer Rest}`
    ? Param | ExtractParam<Rest>
    : T extends `${string}:${infer Param}`
      ? Param
      : never;

type Params = ExtractParam<'/users/:userId/posts/:postId'>;
// 'userId' | 'postId'
```

### Built-in String Manipulation Types

```typescript
type Upper = Uppercase<'hello'>;       // 'HELLO'
type Lower = Lowercase<'HELLO'>;       // 'hello'
type Cap = Capitalize<'hello'>;        // 'Hello'
type Uncap = Uncapitalize<'Hello'>;    // 'hello'
```

## Mapped Types

Transform existing types into new ones:

```typescript
// Make all properties optional
type Optional<T> = { [K in keyof T]?: T[K] };

// Make all properties readonly
type Frozen<T> = { readonly [K in keyof T]: T[K] };

// Remap keys with `as`
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

// Filter keys by value type
type StringKeys<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};
```

### Key Remapping with `as`

```typescript
type PrefixedActions<T> = {
  [K in keyof T & string as `action_${K}`]: T[K];
};
```

## Conditional Types

Branch type logic based on type relationships:

```typescript
type IsString<T> = T extends string ? true : false;
type A = IsString<'hello'>;  // true
type B = IsString<42>;       // false
```

### Distributive Conditional Types

When `T` is a union, the conditional distributes over each member:

```typescript
type NonNullable<T> = T extends null | undefined ? never : T;
type Result = NonNullable<string | null | undefined>;  // string
```

### `infer` in Conditional Types

Extract types from complex structures:

```typescript
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type UnwrapPromise<T> = T extends Promise<infer U> ? UnwrapPromise<U> : T;
type Inner = UnwrapPromise<Promise<Promise<string>>>;  // string

type ElementType<T> = T extends (infer E)[] ? E : T;
type Item = ElementType<string[]>;  // string
```

## Complex Generics

### Generic Classes

```typescript
class TypedEventEmitter<EventMap extends Record<string, unknown>> {
  #listeners = new Map<string, Set<Function>>();

  on<K extends keyof EventMap & string>(
    event: K,
    listener: (data: EventMap[K]) => void
  ): void {
    if (!this.#listeners.has(event)) {
      this.#listeners.set(event, new Set());
    }
    this.#listeners.get(event)!.add(listener);
  }

  emit<K extends keyof EventMap & string>(event: K, data: EventMap[K]): void {
    this.#listeners.get(event)?.forEach(fn => fn(data));
  }
}

// Usage
interface AppEvents {
  userLogin: { userId: string };
  pageView: { path: string };
}

const emitter = new TypedEventEmitter<AppEvents>();
emitter.on('userLogin', data => console.log(data.userId));
```

### Constrained Generics

```typescript
function indexById<T extends { id: string }>(items: T[]): Map<string, T> {
  return new Map(items.map(item => [item.id, item]));
}

function merge<T extends object>(target: T, source: Partial<T>): T {
  return { ...target, ...source };
}
```

### Generic Defaults

```typescript
interface PaginatedResponse<T, Meta = { page: number; total: number }> {
  data: T[];
  meta: Meta;
}
```

## Function Overloads

Define multiple call signatures:

```typescript
function parse(input: string): object;
function parse(input: Buffer): object;
function parse(input: string | Buffer): object {
  if (typeof input === 'string') return JSON.parse(input);
  return JSON.parse(input.toString());
}
```

Use overloads when a function's return type depends on its input type and a simple generic cannot express the relationship. Prefer union types or generics when they suffice.

## Type Narrowing Patterns

### User-Defined Type Guards

```typescript
function isError(value: unknown): value is Error {
  return value instanceof Error;
}

// Assertion functions
function assertDefined<T>(value: T | undefined, msg?: string): asserts value is T {
  if (value === undefined) throw new Error(msg ?? 'Expected defined value');
}
```

### `in` Operator Narrowing

```typescript
interface Dog { bark(): void }
interface Cat { meow(): void }

function speak(animal: Dog | Cat) {
  if ('bark' in animal) {
    animal.bark();  // narrowed to Dog
  } else {
    animal.meow();  // narrowed to Cat
  }
}
```

### Constant Indexed Access Narrowing (TS 5.5)

TypeScript 5.5 narrows expressions of the form `obj[key]` when both `obj` and `key` are effectively constant:

```typescript
function process(map: Record<string, string | number>, key: string) {
  const value = map[key];
  if (typeof value === 'string') {
    value.toUpperCase();  // narrowed to string (TS 5.5+)
  }
}
```

## Utility Types Reference

| Type | Purpose | Example |
|------|---------|---------|
| `Partial<T>` | All properties optional | `Partial<User>` |
| `Required<T>` | All properties required | `Required<Config>` |
| `Readonly<T>` | All properties readonly | `Readonly<State>` |
| `Pick<T, K>` | Select specific properties | `Pick<User, 'id' \| 'name'>` |
| `Omit<T, K>` | Remove specific properties | `Omit<User, 'password'>` |
| `Record<K, V>` | Object type with key type K and value type V | `Record<string, number>` |
| `Exclude<U, E>` | Remove members from union | `Exclude<Status, 'deleted'>` |
| `Extract<U, E>` | Keep matching members from union | `Extract<Status, 'active' \| 'pending'>` |
| `NonNullable<T>` | Remove `null` and `undefined` | `NonNullable<string \| null>` |
| `ReturnType<T>` | Extract function return type | `ReturnType<typeof fn>` |
| `Parameters<T>` | Extract function parameter types | `Parameters<typeof fn>` |
| `Awaited<T>` | Unwrap `Promise` type | `Awaited<Promise<string>>` |
| `NoInfer<T>` | Block inference from position (5.4+) | See SKILL.md |

## Enum Alternatives

Prefer these patterns over `enum`:

### String Literal Unions

```typescript
type Status = 'idle' | 'loading' | 'success' | 'error';
```

### Const Object Pattern

```typescript
const Status = {
  Idle: 'idle',
  Loading: 'loading',
  Success: 'success',
  Error: 'error',
} as const;

type Status = typeof Status[keyof typeof Status];
// 'idle' | 'loading' | 'success' | 'error'
```

This provides both runtime values (`Status.Idle`) and a type (`Status`). Prefer string literal unions when runtime values are not needed.

### Why Avoid `enum`

- `enum` generates runtime code that cannot be type-erased (incompatible with `erasableSyntaxOnly` and Node.js direct execution)
- Numeric enums have unsafe reverse mappings
- `const enum` has cross-file inlining issues with `isolatedModules`
- String literal unions and const objects cover all use cases with simpler semantics

## Event Map Pattern

Type-safe event systems using generic indexed access:

```typescript
interface EventMap {
  connect: { url: string };
  message: { data: unknown; timestamp: number };
  disconnect: null;
}

class EventBus<T extends Record<string, unknown>> {
  on<K extends keyof T & string>(
    event: K,
    handler: (payload: T[K]) => void
  ): void { /* ... */ }

  emit<K extends keyof T & string>(event: K, payload: T[K]): void { /* ... */ }
}

const bus = new EventBus<EventMap>();
bus.on('message', ({ data, timestamp }) => { /* typed */ });
```

## Builder Pattern with Generics

Type-safe builder that tracks which fields have been set:

```typescript
class QueryBuilder<T extends Record<string, unknown> = {}> {
  #params: Record<string, unknown> = {};

  where<K extends string, V>(
    key: K,
    value: V
  ): QueryBuilder<T & Record<K, V>> {
    this.#params[key] = value;
    return this as any; // TS cannot track accumulated generic state through method chains
  }

  build(): T {
    return this.#params as T;
  }
}

const query = new QueryBuilder()
  .where('name', 'Alice')
  .where('age', 30)
  .build();
// { name: string; age: number }
```
