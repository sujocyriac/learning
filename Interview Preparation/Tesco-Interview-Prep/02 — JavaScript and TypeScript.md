# 02 — JavaScript and TypeScript

> [← Back to index](../../Tesco-Interview-Prep.md)

Senior frontend interviews use JS/TS questions to test whether you understand the language, not whether you memorised trivia. Answer with a definition, an example and a practical consequence.

---

## 1. JavaScript

### 1.1 Event loop, microtasks and macrotasks

**Question:** *Explain the event loop. What order does this log?*

```js
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
queueMicrotask(() => console.log('4'));
console.log('5');
// 1, 5, 3, 4, 2
```

**Answer:** JavaScript is single-threaded per realm. Synchronous code runs on the call stack. When the stack is empty, the event loop drains the **microtask queue** (promises, `queueMicrotask`, `MutationObserver`) before taking the next **macrotask** (timers, I/O, UI events, `setTimeout`). Rendering happens between tasks when the browser gets a chance. Quotes above: `1` and `5` are synchronous; `3` and `4` are microtasks in registration order; `2` is a timer macrotask. `await` also schedules continuation as a microtask.

### 1.2 `var`, `let`, `const`, hoisting and TDZ

- `var` is function-scoped and hoisted, initialised to `undefined`.
- `let`/`const` are block-scoped and hoisted but in a **temporal dead zone** until initialised.
- Function declarations are hoisted with their body; function expressions/arrow functions follow the variable rules.
- `const` prevents rebinding, not mutation of the object.

```js
console.log(a); // undefined
var a = 1;
console.log(b); // ReferenceError (TDZ)
let b = 2;
```

### 1.3 Closures

A closure is a function plus the lexical environment in which it was created. It lets an inner function access outer variables after the outer function returns.

```js
function makeCounter() {
  let count = 0;
  return () => ++count;
}
const next = makeCounter();
next(); // 1
next(); // 2
```

**Classic bug:**

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0); // 3, 3, 3
}
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0); // 0, 1, 2
}
```

With `var`, all callbacks share one binding. With `let`, each iteration gets a new binding. Closures are also used for data privacy, memoisation, debounce/throttle, and React hooks (each render closes over its own props/state — hence stale closures).

### 1.4 `this`

`this` depends on how a function is called:

- **Default:** `undefined` in strict mode / module code, global object in sloppy mode.
- **Implicit:** the object before the dot: `obj.method()` → `obj`.
- **Explicit:** `fn.call(obj)`, `fn.apply(obj, args)`, `fn.bind(obj)`.
- **`new`:** a new object whose prototype is the function's prototype.
- **Arrow functions:** lexically capture `this` from the enclosing scope; cannot be changed with `call`/`bind`.
- **Class methods:** `this` is the instance when called as `instance.method()`; detaching the method loses `this` unless bound.

### 1.5 Prototypes and classes

- Objects inherit from a prototype. `Object.getPrototypeOf(obj)` reads it; `Object.create(proto)` creates an object with that prototype.
- `class` syntax is syntactic sugar over prototypes. `extends` sets up prototype chain and `super`.
- `instanceof` checks the prototype chain; `typeof` is unreliable for `null` (`'object'`) and arrays (`'object'`). Use `Array.isArray`.
- `Object.hasOwn(obj, key)` is the safe own-property check.

### 1.6 Equality and coercion

- `===` is strict equality; `==` performs type coercion. Prefer `===`, except when intentionally checking `x == null` for both `null` and `undefined`.
- `Object.is` differs from `===` for `NaN` (true) and `+0`/`-0` (false). React uses `Object.is` for state comparison.
- Falsy values: `false`, `0`, `-0`, `0n`, `''`, `null`, `undefined`, `NaN`. Everything else (including `[]` and `{}`) is truthy.
- `NaN !== NaN`; use `Number.isNaN`.

### 1.7 Promises and async/await

- States: pending, fulfilled, rejected; settled once.
- `then`/`catch`/`finally` return new promises; returning a value resolves the chain; throwing rejects it.
- `async` functions always return a promise; `await` pauses the function (not the whole runtime).
- Combinators:
  - `Promise.all`: rejects on first rejection; good for all-or-nothing.
  - `Promise.allSettled`: waits for all, returns statuses.
  - `Promise.race`: first settled (fulfil or reject).
  - `Promise.any`: first fulfilled; rejects with `AggregateError` if all reject.
- Cancellation: promises are not cancellable; use `AbortController` with `fetch`/Axios and ignore late results.
- Unhandled rejections should be handled at an application boundary; `try/catch` around `await` handles rejected promises.
- `for await...of` iterates async iterables.

```js
const [user, products] = await Promise.all([getUser(), getProducts()]);
```

### 1.8 Debounce and throttle

```js
function debounce(fn, wait = 300) {
  let timer;
  const debounced = (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), wait);
  };
  debounced.cancel = () => clearTimeout(timer);
  return debounced;
}

function throttle(fn, wait = 300) {
  let last = 0;
  let timer;
  return (...args) => {
    const now = Date.now();
    const remaining = wait - (now - last);
    if (remaining <= 0) {
      clearTimeout(timer);
      timer = undefined;
      last = now;
      fn(...args);
    } else if (!timer) {
      timer = setTimeout(() => {
        last = Date.now();
        timer = undefined;
        fn(...args);
      }, remaining);
    }
  };
}
```

- **Debounce:** run after the user stops doing something (search input).
- **Throttle:** run at most once per interval (scroll, resize, mousemove).
- In React, also cancel timers on unmount; for search, combine with `AbortController` to cancel stale requests.

### 1.9 Deep clone

```js
// Modern and usually the right answer for structured data:
const clone = structuredClone(original);
```

`structuredClone` handles plain objects, arrays, `Date`, `RegExp`, `Map`, `Set`, `ArrayBuffer`, typed arrays, cycles; it throws on functions and DOM nodes, and doesn't copy prototypes/class instances faithfully. You can't clone a Proxy. `JSON.parse(JSON.stringify(x))` is a common shortcut but loses `undefined`, functions, symbols, `Date` (becomes string), `NaN`/`Infinity` (become `null`), `Map`/`Set`, and fails on cycles. For interview code, write a recursive clone and discuss `WeakMap` for cycles.

### 1.10 Array methods and immutability

- `map`, `filter`, `reduce`, `find`, `findIndex`, `some`, `every`, `flat`, `flatMap`, `includes`, `slice` are non-mutating (they return new values).
- `sort`, `reverse`, `splice`, `push`, `pop`, `shift`, `unshift`, `fill`, `copyWithin` mutate. `toSorted`, `toReversed`, `toSpliced`, `with` are immutable variants in modern runtimes.
- `sort` is lexicographic by default; pass a comparator: `numbers.sort((a, b) => a - b)`.
- `reduce` is powerful but don't use it just to look clever; clarity wins.
- React state updates must be immutable: create new arrays/objects (`[...items, next]`, `items.map(...)`, `{...state, key: value}`) so React can detect changes and avoid mutation bugs.

### 1.11 Map, Set, WeakMap, WeakSet

- `Map` preserves insertion order and allows any key type; `Object` keys are strings/symbols. `Map` is better for frequent additions/deletions and non-string keys.
- `Set` stores unique values; useful for dedupe and membership.
- `WeakMap`/`WeakSet` hold weak references; keys must be objects; entries can be garbage-collected when no other reference exists. Useful for metadata without memory leaks (e.g. caching per DOM node).
- `WeakRef`/`FinalizationRegistry` exist but are advanced and non-deterministic; don't use for app logic.

### 1.12 Modules

- ES modules: `import`/`export`, statically analyzable, live bindings, strict mode by default, top-level `await`, tree-shakeable by bundlers.
- CommonJS: `require`/`module.exports`, dynamic, synchronous, Node legacy.
- Dynamic `import()` returns a promise and enables code splitting.
- Tree shaking works best with ESM, `sideEffects: false` in `package.json`, and no top-level side effects.
- Avoid circular imports; they can produce partially initialised modules.

### 1.13 Browser APIs you should know

- **DOM events:** capturing (window → target), target, bubbling (target → window). `stopPropagation` stops propagation; `preventDefault` cancels the default action. Event delegation uses one listener on a parent for many children.
- **`passive: true`** for scroll/touch listeners to avoid blocking scrolling. **`once: true`** for one-time listeners.
- **IntersectionObserver:** visibility/lazy loading/infinite scroll; **ResizeObserver:** element size changes; **MutationObserver:** DOM mutations.
- **`requestAnimationFrame`:** schedule visual updates before the next paint.
- **`fetch`:** resolves on HTTP errors too; check `res.ok`. Use `AbortController` to cancel.
- **Storage:** `localStorage`/`sessionStorage` are synchronous, string-only, origin-scoped, accessible to JS (XSS risk). Cookies can be `HttpOnly`, `Secure`, `SameSite`; prefer HttpOnly cookies for session tokens.
- **CORS:** browser same-origin policy; server must return `Access-Control-Allow-Origin` etc.; preflight `OPTIONS` for non-simple requests; credentials require explicit `Access-Control-Allow-Credentials` and a specific origin.
- **Web Workers:** run CPU-heavy work off the main thread; communicate with `postMessage`; no DOM access.
- **`structuredClone`**, `Intl`, `URL`, `URLSearchParams`, `AbortSignal.timeout`, `AbortSignal.any`.

### 1.14 Memory and leaks

Common leaks in React/browser apps:

- Timers/intervals not cleared on unmount.
- Event listeners/subscriptions not removed.
- Closures retaining large objects.
- Detached DOM nodes kept in refs/maps.
- Global caches that grow without eviction (use an LRU or a bounded cache).
- `ResizeObserver`/`IntersectionObserver` not disconnected.

### 1.15 JavaScript rapid-fire

- **Shallow vs deep copy:** spread/`Object.assign` are shallow; nested objects are shared. `structuredClone` is deep.
- **`typeof null`:** `'object'` (historical bug).
- **`typeof` function/array:** `'function'` / `'object'`; use `Array.isArray`.
- **`instanceof`:** checks prototype chain; fails across realms/iframes.
- **`Object.freeze`:** shallow; nested objects still mutable.
- **Hoisting:** declarations moved to top; `var` initialised `undefined`, `let`/`const` TDZ.
- **`NaN`:** not equal to itself; `Number.isNaN`.
- **`0.1 + 0.2`:** `0.30000000000000004`; use integers or a decimal library for money.
- **`Array.prototype.sort` stability:** stable in modern engines (ES2019+).
- **`for...in` vs `for...of`:** `for...in` iterates enumerable string keys including inherited; `for...of` iterates iterable values. Use `Object.keys`/`entries` for objects.
- **`map` vs `forEach`:** `map` returns a new array; `forEach` returns `undefined` and is for side effects.
- **`slice` vs `splice`:** `slice` copies; `splice` mutates.
- **`null` vs `undefined`:** `null` is an explicit empty value; `undefined` is "not assigned"; `==` treats them equal.
- **`??` vs `||`:** `??` only falls back on `null`/`undefined`; `||` falls back on any falsy value. Use `??` for defaults where `0`/`''` are valid.
- **Optional chaining:** `obj?.a?.b` short-circuits; `obj?.a.b` only guards `obj`.
- **`??=` / `||=` / `&&=`:** logical assignment operators.
- **Spread vs rest:** spread expands iterable; rest collects into array/object. In objects, later keys overwrite.
- **`Promise.resolve` vs `new Promise`:** `Promise.resolve` wraps a value or adopts a thenable; `new Promise` is for custom async logic.
- **`async` function error:** rejects the returned promise; use `try/catch` around `await` or `.catch`.
- **Event loop starvation:** long synchronous tasks block rendering and input; split work, yield, or use workers.

---

## 2. TypeScript

### 2.1 `type` vs `interface`

- `interface` is open to declaration merging and is good for object shapes and public APIs.
- `type` can express unions, intersections, mapped types, conditional types, tuples and primitives; can't be merged.
- In modern TS, either works for object shapes; be consistent. Use `type` for unions/utilities, `interface` for extendable object contracts if your team prefers.
- `interface extends` is checked more loosely than `type` intersections in some edge cases; don't rely on that in interviews unless asked.

### 2.2 `any`, `unknown`, `never`, `void`

- `any` disables type checking and leaks everywhere; avoid it. Use `unknown` for values whose type you don't know yet and narrow with guards.
- `unknown` is the type-safe top type: you must narrow before use.
- `never` is the bottom type: no value; used for exhaustive checks and functions that always throw.
- `void` is a function returning nothing; `undefined` is a value.

```ts
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${JSON.stringify(value)}`);
}

type Status = 'idle' | 'loading' | 'success' | 'error';
function handle(status: Status) {
  switch (status) {
    case 'idle': return;
    case 'loading': return;
    case 'success': return;
    case 'error': return;
    default: return assertNever(status);
  }
}
```

### 2.3 Unions, intersections and discriminated unions

```ts
type Result<T> =
  | { status: 'success'; data: T }
  | { status: 'error'; error: string };

function render(result: Result<string>) {
  if (result.status === 'success') return result.data;
  return result.error;
}
```

A discriminated union uses a literal tag to narrow the type. It is the best way to model loading/error/success states, API responses and actions. `never` makes the switch exhaustive.

### 2.4 Generics

```ts
function identity<T>(value: T): T { return value; }

function useLocalStorage<T>(key: string, initial: T): [T, (value: T) => void] {
  // ...
}

type ApiResponse<T> = { data: T; meta: { page: number } };

function pick<T extends object, K extends keyof T>(obj: T, keys: K[]): Pick<T, K> {
  return keys.reduce((acc, key) => {
    acc[key] = obj[key];
    return acc;
  }, {} as Pick<T, K>);
}
```

- Constraints: `<T extends { id: string }>`.
- Defaults: `<T = string>`.
- Inference from arguments; explicit type args when inference fails.
- Avoid `any` in generics; use `unknown` + constraint.
- Generic React component: `function List<T>({ items, render }: { items: T[]; render: (item: T) => ReactNode })`.

### 2.5 Utility types

| Utility | Use |
|---|---|
| `Partial<T>` | All properties optional |
| `Required<T>` | All properties required |
| `Readonly<T>` | Shallow readonly |
| `Pick<T, K>` | Subset of keys |
| `Omit<T, K>` | Remove keys |
| `Record<K, T>` | Object with keys K and values T |
| `Exclude<T, U>` / `Extract<T, U>` | Filter union members |
| `NonNullable<T>` | Remove `null`/`undefined` |
| `ReturnType<F>` / `Parameters<F>` | Function type helpers |
| `Awaited<T>` | Unwrap promise type |
| `InstanceType<C>` | Instance type of a constructor |
| `ComponentProps<typeof Button>` | Props of a React component |

```ts
type User = { id: string; name: string; email: string; role: 'admin' | 'member' };
type UserPreview = Pick<User, 'id' | 'name'>;
type UserPatch = Partial<Omit<User, 'id'>>;
type UserMap = Record<string, User>;
```

### 2.6 Type guards and narrowing

```ts
function isUser(value: unknown): value is User {
  return typeof value === 'object' && value !== null && 'id' in value && 'name' in value;
}

function isString(value: unknown): value is string {
  return typeof value === 'string';
}

function assertIsUser(value: unknown): asserts value is User {
  if (!isUser(value)) throw new Error('Not a user');
}
```

Narrowing works with `typeof`, `instanceof`, `in`, equality literals, truthiness, discriminated unions and custom predicates. TypeScript's types are erased at runtime; validate at boundaries (API responses, localStorage, URL params, forms) with Zod/Valibot or manual guards.

### 2.7 `satisfies`, `as const`, enums

```ts
const routes = {
  home: '/',
  product: '/product/:id',
  basket: '/basket',
} as const;

type Route = (typeof routes)[keyof typeof routes];

const config = {
  retries: 3,
  timeout: 5000,
  endpoints: ['/api/products', '/api/basket'],
} satisfies { retries: number; timeout: number; endpoints: string[] };
```

- `as const` makes literals readonly and preserves literal types.
- `satisfies` checks a value against a type without widening it; great for config objects where you want both validation and precise inference.
- Prefer union literal types or `as const` objects over `enum`; enums have runtime output and some ergonomic issues. If your codebase uses enums, follow it.

### 2.8 Mapped, conditional and template literal types

```ts
type Nullable<T> = { [K in keyof T]: T[K] | null };
type ReadonlyDeep<T> = { readonly [K in keyof T]: T[K] extends object ? ReadonlyDeep<T[K]> : T[K] };
type EventName<T extends string> = `on${Capitalize<T>}`;
type ApiPath = `/api/${string}`;
```

You don't need to write these daily, but understand them for library types and utility types.

### 2.9 `strict` and compiler flags

- `strict: true` enables `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `noImplicitThis`, `alwaysStrict`.
- `noUncheckedIndexedAccess` makes `arr[i]` possibly `undefined`; safer but noisier.
- `exactOptionalPropertyTypes` distinguishes `{ x?: string }` from `{ x?: string | undefined }`.
- `noImplicitOverride`, `noFallthroughCasesInSwitch`, `forceConsistentCasingInFileNames`.
- `moduleResolution: 'bundler'` for modern frontends; path aliases in `tsconfig` + bundler config.
- Use `@ts-expect-error` with a comment when suppressing; never `@ts-ignore` silently.

### 2.10 TypeScript with React

```ts
import type {
  ComponentProps, PropsWithChildren, ReactNode, Dispatch, SetStateAction,
  ChangeEvent, MouseEvent, FormEvent,
} from 'react';

type CardProps = PropsWithChildren<{ title: string; tone?: 'info' | 'warning' }>;
type ButtonProps = ComponentProps<'button'> & { isLoading?: boolean };

const [user, setUser] = useState<User | null>(null);
const ref = useRef<HTMLInputElement>(null);

function onSubmit(e: FormEvent<HTMLFormElement>) { e.preventDefault(); }
function onChange(e: ChangeEvent<HTMLInputElement>) { setText(e.target.value); }
```

- Prefer `ReactNode` for children; `JSX.Element` for a single React element.
- `PropsWithChildren` adds optional `children`.
- `ComponentProps<'button'>` gives all native button props; `ComponentProps<typeof Button>` gets a component's props.
- Type event handlers with the specific element type.
- `useRef<T>(null)` for DOM refs; `useRef<T>(initial)` for mutable values.
- `useState<T | null>(null)` when the initial value is null but the type is not obvious.
- Generic components are possible; keep them readable.
- `Dispatch<SetStateAction<T>>` if passing a setter to a child; otherwise define a callback prop.

### 2.11 TypeScript rapid-fire

- **Structural typing:** types are compatible based on shape, not name.
- **`type` vs `interface`:** see above.
- **`as` assertion:** you tell the compiler; unsafe. Prefer narrowing/validation.
- **`any` vs `unknown`:** `any` disables checks; `unknown` requires narrowing.
- **`never`:** no values; exhaustive checks; functions that always throw.
- **`void`:** return value ignored; not the same as `undefined`.
- **Optional property vs undefined:** with `exactOptionalPropertyTypes`, `{ x?: string }` doesn't accept `x: undefined` unless typed.
- **`readonly` array:** `readonly string[]`; `ReadonlyArray<T>`; prevents mutation.
- **`Record<string, unknown>`:** safe generic object; use narrowing.
- **`keyof`:** union of keys; **`typeof`** in type position gets a value's type.
- **`infer`:** extract a type inside a conditional type.
- **Declaration merging:** multiple `interface` declarations merge; module augmentation adds to existing modules.
- **Ambient declarations:** `.d.ts` files describe JS modules; `@types/*` packages.
- **`satisfies`:** validate without widening.
- **`as const`:** literal types and readonly.
- **Enums:** runtime object; prefer unions; `const enum` has issues with isolatedModules.
- **Type-only imports:** `import type { X }`; erased at runtime; avoids cycles.
- **`import()` types:** `type Module = typeof import('./module')`.
- **Covariance/contravariance:** function parameter types are contravariant under `strictFunctionTypes`; arrays are covariant (unsound but practical).
- **`unknown` from `catch`:** `catch (e: unknown)`; narrow before accessing `.message`.
- **Runtime validation:** TS doesn't validate API data; use Zod/Valibot/io-ts at boundaries.

---

## 3. Code-quality habits interviewers notice

- Small, pure functions; clear names; no hidden mutation.
- Early returns; guard clauses; avoid deep nesting.
- Explicit error handling; don't swallow errors.
- Types at boundaries; avoid `any`; use `unknown` + guards.
- Tests for edge cases: empty, loading, error, long text, keyboard, mobile.
- Accessibility attributes as part of the component, not an afterthought.
- Complexity: state the time/space complexity of utility code.
- Ask about constraints before optimising; don't micro-optimise without measurement.

---

# 03 — Micro Frontends and Large-Scale UI Systems

---

**Previous:** [01 — React 19 and React Server Components](01%20—%20React%2019%20and%20React%20Server%20Components.md) · **Next:** [03 — Micro Frontends and Large-Scale UI Systems](03%20—%20Micro%20Frontends%20and%20Large-Scale%20UI%20Systems.md) · [Index](../../Tesco-Interview-Prep.md)
