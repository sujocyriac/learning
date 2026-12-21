# 01 — React 19 and React Server Components

> [← Back to index](../../Tesco-Interview-Prep.md)

This is the core of the technical round. You need three levels for each topic: **what it is**, **why it exists**, and **when you would choose it**.

---

## 1. React 19 at a glance

React 19 (stable since December 2024) is less about one headline feature and more about making **async UI, forms and server-rendered apps** first-class.

| Feature | What it solves | Interview-safe detail |
|---|---|---|
| **Actions** | Pending, error and optimistic states for async transitions | Actions are functions used in transitions; React manages pending state and error handling |
| **`useActionState`** | Form action state | Returns `[state, formAction, isPending]`; works with progressive enhancement |
| **`useFormStatus`** | Submit state for a form | Must be a child of the `<form>`; returns `pending`, `data`, `method`, `action` |
| **`useOptimistic`** | Optimistic UI | Applies an optimistic update during an action/transition and rolls back if it fails |
| **`use`** | Reading promises or context | Can be called conditionally; a pending promise suspends; requires Suspense/error boundary |
| **React Server Components** | Server-only rendering with zero client JS for those components | Stable in React 19; needs a framework/bundler integration |
| **Server Actions** | Server functions callable from client forms/events | `"use server"` directive; treat as a public endpoint and authorise every call |
| **Ref as a prop** | Passing refs to function components | No `forwardRef` needed; ref callback can return a cleanup function |
| **Context as provider** | Less verbose context | `<ThemeContext value={theme}>` instead of `<ThemeContext.Provider>` |
| **Document metadata** | `<title>`, `<meta>`, `<link>` anywhere in the tree | React hoists them to `<head>`; good for SSR and SEO |
| **Stylesheet / script / preload APIs** | Ordering and priority for resources | `precedence` on `<link rel="stylesheet">`; `async` on scripts; `preload`, `preinit`, `prefetchDNS`, `preconnect` |
| **Better hydration errors** | Debugging mismatch between server and client | Clearer diffs; still fix the root cause, not the warning |
| **`useDeferredValue(value, initialValue)`** | Better initial render for deferred UI | Optional initial value for the first render |
| **Root error options** | Error reporting | `onCaughtError`, `onUncaughtError`, `onRecoverableError` on `createRoot`/`hydrateRoot` |
| **React Compiler** | Automatic memoisation | Separate build-time tool, not a runtime feature; reduces manual `useMemo`/`useCallback`; still respects Rules of React |

**A likely opening question:** *"What's new in React 19?"* Don't list features for two minutes. Pick three that matter to the JD and connect them to outcomes:

> "The three I'd highlight are Actions, `use` and RSC. Actions collapse the pending/error/optimistic boilerplate for forms and mutations. `use` lets client components read promises and context without the old hook restrictions, with Suspense handling the loading state. RSC moves non-interactive components and data fetching to the server, which cuts client JS and lets us colocate data access with the UI. The trade-off is framework coupling and more complexity in caching and the server/client boundary."

---

## 2. React Server Components

### 2.1 The one-paragraph answer

React Server Components are components that **render only on the server** and are **never included in the client JavaScript bundle**. They can be `async`, read from a database or internal service directly, and stream their output to the client as a serialised UI description (the RSC or "Flight" payload). They cannot use state, effects, refs or browser APIs. Interactive pieces are marked with `"use client"` and are the only parts shipped to the browser. RSC is *not* the same thing as server-side rendering: SSR produces HTML for components that still hydrate on the client; RSC produces a server-only component tree that can reduce what the client has to download and execute.

### 2.2 RSC vs SSR vs CSR vs SSG

| | CSR | SSR | SSG/ISR | RSC |
|---|---|---|---|---|
| Where the component runs | Browser | Server renders HTML, then browser hydrates | Build time (then CDN) | Server only; output is a serialised RSC payload |
| Client JS for the component | Yes | Yes | Yes | **No** (for server components) |
| SEO / initial HTML | Weak without extra work | Good | Excellent | Good when composed with SSR/streaming |
| Data fetching | Client-side, often after mount | Server-side per request | Build time / revalidate | Direct in the component, async |
| Freshness | Depends on client | Per request | Build/revalidate | Per request/streamed, cache-dependent |
| Interactivity | Full | Full after hydration | Full after hydration | Client components at the boundary |
| Best for | Highly interactive app shells | Personalised pages, SEO | Marketing, stable content | Content-heavy pages, data fetching, reducing bundle |

**The trap:** saying "RSC replaces SSR". It doesn't. In a framework like Next.js App Router, server components are rendered on the server to an RSC payload, and the framework also produces HTML (SSR) for the initial page. You can have RSC + streaming SSR + client components in one page.

**Another trap:** "RSC is just SSR without hydration." No — RSC is a **component type/boundary**, not only a rendering mode. A client component still hydrates; a server component has no client runtime at all.

### 2.3 How the server/client boundary works

```tsx
// app/products/page.tsx — server component by default in Next.js App Router
import { getProducts } from '@/lib/products';
import { AddToBasket } from './AddToBasket'; // client component

export default async function ProductsPage() {
  const products = await getProducts(); // runs only on the server
  return (
    <main>
      <h1>Weekly picks</h1>
      <ul>
        {products.map((product) => (
          <li key={product.id}>
            {product.name}
            <AddToBasket productId={product.id} />
          </li>
        ))}
      </ul>
    </main>
  );
}
```

```tsx
// app/products/AddToBasket.tsx
'use client';

import { useState } from 'react';

export function AddToBasket({ productId }: { productId: string }) {
  const [added, setAdded] = useState(false);
  return (
    <button onClick={() => setAdded(true)} disabled={added}>
      {added ? 'Added' : 'Add to basket'}
    </button>
  );
}
```

Rules to remember:

- The `"use client"` directive marks an **entry point**; everything imported by that client module is also client code.
- A server component can **import** a client component.
- A client component **cannot import** a server component directly. But a server component can pass a server-rendered element as `children` or another prop to a client component — the slot pattern. This is how you keep a client shell (e.g. a modal or tabs) wrapping server content.
- Props crossing the boundary must be **serialisable**: strings, numbers, booleans, arrays, plain objects, `Date`, `Map`, `Set`, etc. You generally cannot pass functions, class instances or DOM nodes. The exception is a Server Action (a function marked `"use server"`), which can be passed.
- Server-only secrets stay server-side. Never pass secrets as props to client components; they end up in the payload.
- Use a `server-only` package/import guard to prevent accidental client imports of server modules.

```tsx
// Slot pattern: ClientTabs is a client component; the panels are server components.
<Tabs>
  <Tab label="Overview"><ProductOverview product={product} /></Tab>
  <Tab label="Reviews"><Reviews productId={product.id} /></Tab>
</Tabs>
```

### 2.4 Data fetching, streaming and caching in RSC

- Server components can be `async` and `await` data directly. This removes a lot of client-side `useEffect` fetching and API-client duplication.
- Use `Suspense` boundaries to stream slow parts of the page. The shell can arrive immediately while a recommendations or reviews panel streams in.
- Avoid **request waterfalls**: start promises in parallel and `await` them together, or use a preload pattern. A waterfall looks like `const a = await getA(); const b = await getB();` when `b` doesn't depend on `a`. Prefer `const [a, b] = await Promise.all([getA(), getB()])` or start `getB()` early.
- React's `cache()` memoises a function **per request** in RSC, so the same data fetch called in multiple components isn't repeated.
- Framework caching (Next.js fetch cache, full route cache, router cache, revalidation tags) is layered on top of React. Be precise: **RSC itself does not define a universal caching policy** — you need to know your framework's caching and invalidation model.
- Never create a new promise during render and pass it to `use` without caching: every render would create a new promise and suspend again. In client components, pass a stable promise from a server component or a cached function.
- For mutations, use Server Actions or call your BFF from client components. If you use Server Actions, validate and authorise every call. They are public HTTP endpoints under the hood.

**Interview answer on caching:** "In RSC, the unit of caching is usually the framework's data cache plus React's per-request `cache()`. I'd separate three things: the CDN/HTTP cache for static assets and shared HTML, the server data cache with explicit tags/revalidation for catalog data, and the client query cache for user-specific state. Personalised data must not be cached across users; I'd use per-user keys or keep it out of the CDN cache."

### 2.5 When not to use RSC

A senior answer always includes limits:

- A highly interactive dashboard where nearly every component needs state, effects and browser APIs — the RSC benefit shrinks.
- A small app with no SSR/SEO requirements — the framework and deployment complexity may not pay off.
- Teams without server infrastructure, observability and caching skills.
- Parts of the page where you need offline support or rich client-side state.
- Cases where the serialisation boundary forces awkward data shapes or large payloads.

**Trade-offs:** less client JS, better data colocation, faster initial content, secrets stay server-side; versus framework coupling, server cost, caching complexity, harder debugging, a new mental model for the team, and a thinner ecosystem of examples for edge cases.

### 2.6 RSC and micro frontends

RSC is not automatically compatible with every MFE architecture. If remotes are RSC, you need a server runtime for each remote or a composition layer that can stream RSC payloads. Module Federation primarily federates JavaScript modules; federating RSC trees is more involved. Practical patterns:

- Shell uses Next.js App Router and composes domains as **server components** or **multi-zones** behind a reverse proxy.
- Client-side remotes stay client components; server components render the data-heavy shells around them.
- If a remote must be independently deployed, it can expose a server endpoint returning an RSC payload or a plain JSON/HTML fragment, and the shell streams/composes it.
- Iframes remain an isolation escape hatch but hurt SEO and seamless UX.

A strong answer: "I'd keep the MFE boundary at the **domain** level, not force every remote to be RSC. The shell can be an RSC/SSR composition layer, and remotes can expose client components or server endpoints depending on whether they need interactivity or zero client JS. I'd measure the cost of the composition layer."

---

## 3. React 19 hooks and APIs in detail

### 3.1 `useActionState`

```tsx
import { useActionState } from 'react';

type State = { error?: string; success?: boolean };

async function updateDisplayName(_prev: State, formData: FormData): Promise<State> {
  const name = String(formData.get('name') ?? '').trim();
  if (!name) return { error: 'Name is required' };
  await saveName(name);
  return { success: true };
}

export function NameForm() {
  const [state, formAction, isPending] = useActionState(updateDisplayName, {});
  return (
    <form action={formAction}>
      <label htmlFor="name">Display name</label>
      <input id="name" name="name" aria-describedby={state.error ? 'name-error' : undefined} />
      {state.error && <p id="name-error" role="alert">{state.error}</p>}
      <button disabled={isPending}>{isPending ? 'Saving…' : 'Save'}</button>
    </form>
  );
}
```

- The action receives the previous state and the `FormData`.
- `isPending` lets you disable the button and show progress.
- The form works before hydration when the action is a Server Action and the page is server-rendered (progressive enhancement).
- For non-form actions, use `startTransition` and `useOptimistic` directly.

### 3.2 `useFormStatus`

```tsx
import { useFormStatus } from 'react-dom';

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Adding…' : 'Add to basket'}</button>;
}
```

- `useFormStatus` reads the status of its **parent form**. It must be rendered inside the `<form>`.
- It returns `pending`, `data`, `method`, `action`.
- Don't call it in the same component that renders the `<form>`; the status won't update there.

### 3.3 `useOptimistic`

```tsx
import { useOptimistic, useTransition } from 'react';

function MessageList({ messages, sendMessage }: Props) {
  const [optimisticMessages, addOptimistic] = useOptimistic(
    messages,
    (current, newMessage: string) => [...current, { text: newMessage, sending: true }],
  );
  const [, startTransition] = useTransition();

  function handleSend(text: string) {
    startTransition(async () => {
      addOptimistic(text);
      await sendMessage(text);
    });
  }
  // ...
}
```

- The optimistic state is temporary. If the action throws, React rolls back to the real state.
- Use it for visible, low-risk optimistic updates: likes, basket add, message send, checkbox toggle. Do not use it to hide a high-risk financial operation without confirmation and reconciliation.

### 3.4 `use`

```tsx
import { use, Suspense } from 'react';

function Comments({ commentsPromise }: { commentsPromise: Promise<Comment[]> }) {
  const comments = use(commentsPromise);
  return <ul>{comments.map((c) => <li key={c.id}>{c.text}</li>)}</ul>;
}

export function Page({ commentsPromise }: Props) {
  return (
    <Suspense fallback={<Spinner />}>
      <Comments commentsPromise={commentsPromise} />
    </Suspense>
  );
}
```

- `use` accepts a Promise or a Context.
- Unlike hooks, it can be called conditionally or inside loops.
- A pending promise suspends the nearest Suspense boundary.
- A rejected promise is handled by the nearest Error Boundary.
- The promise should be created outside render or memoised; otherwise you get an infinite suspend loop.
- `use` does not replace `useContext` for all cases; it is useful when context may be conditional or you already have a promise.

### 3.5 Actions and `startTransition`

Actions are functions used inside transitions. React gives you pending state and handles errors. For form actions, `useActionState` gives you the result state. For non-form actions:

```tsx
const [isPending, startTransition] = useTransition();
startTransition(async () => {
  await savePreferences();
  // update state after success
});
```

A transition marks updates as non-urgent, so urgent input stays responsive. It is not a data-fetching library; it is a scheduling and state-management primitive.

### 3.6 Ref as a prop and ref cleanup

```tsx
function TextInput({ ref, ...props }: React.ComponentProps<'input'>) {
  return <input ref={ref} {...props} />;
}
```

- In React 19, function components can receive `ref` as a normal prop; `forwardRef` is no longer required.
- Ref callbacks can return a cleanup function, which runs when the ref is detached or the component unmounts.

```tsx
<div ref={(node) => {
  // setup
  return () => {
    // cleanup
  };
}} />
```

### 3.7 Context as provider

```tsx
<ThemeContext value="dark">
  <App />
</ThemeContext>
```

- In React 19, `<Context>` itself is the provider; `<Context.Provider>` still works.
- The re-render problem is unchanged: any consumer re-renders when the context value changes. Memoise the value, split contexts by update frequency, or use a selector-based store for high-frequency state.

### 3.8 Document metadata

```tsx
function ProductPage({ product }: Props) {
  return (
    <article>
      <title>{product.name} — Tesco</title>
      <meta name="description" content={product.description} />
      <link rel="canonical" href={`https://www.tesco.com/products/${product.slug}`} />
      {/* ... */}
    </article>
  );
}
```

- React hoists `<title>`, `<meta>` and `<link>` to the document head.
- This is useful for SSR and SEO; it avoids a separate head-management dependency for simple cases.
- For advanced SEO (large sites, structured data, sitemaps, hreflang), you still need a deliberate SEO strategy.

### 3.9 Resource loading APIs

React 19 exposes `preload`, `preinit`, `prefetchDNS`, `preconnect`, and supports `precedence` on stylesheets and `async` on scripts. The point is to let components express resource priorities so React can dedupe and order them during SSR and streaming. Mention this in a performance discussion; don't overclaim that it replaces a CDN or image CDN.

---

## 4. Hooks, lifecycle and rendering

### 4.1 Hooks quick reference

| Hook | Purpose | Senior-level nuance |
|---|---|---|
| `useState` | Local state | Lazy initialiser; functional updates when the next state depends on the previous |
| `useReducer` | Complex state transitions | Better when updates are numerous, related or need testable transition logic |
| `useEffect` | Synchronise with external systems | Runs after paint; not for deriving state or handling events; cleanup is mandatory for subscriptions/timers |
| `useLayoutEffect` | DOM measurement/mutation before paint | Blocks paint; use only when visual flicker would occur, e.g. tooltip positioning; use `useEffect` on the server |
| `useRef` | Mutable value or DOM reference | Changing `.current` does not re-render; useful for timers, previous values, imperative APIs |
| `useContext` | Read context | Re-renders when the provider value changes; split contexts for performance |
| `useMemo` | Cache a computed value | For expensive calculations or referential stability; not free |
| `useCallback` | Stable function identity | For memoised children or effect dependencies; don't carpet-bomb every function |
| `useTransition` | Mark non-urgent updates | Keeps input responsive; exposes `isPending` |
| `useDeferredValue` | Defer a value | Lets a slow list lag behind input; optional initial value in React 19 |
| `useId` | Stable IDs for accessibility | Use for `aria-labelledby`/`aria-describedby`; don't use for list keys |
| `useSyncExternalStore` | Subscribe to external stores | Prevents tearing in concurrent rendering; Zustand uses this |
| `useImperativeHandle` | Expose imperative API via ref | Use sparingly; prefer declarative props |
| `useDebugValue` | DevTools label for custom hooks | Small but useful for shared hooks |
| `use` | Read promise/context | React 19; can be conditional |

### 4.2 Class lifecycle to hooks mapping

| Class lifecycle | Hooks equivalent | Notes |
|---|---|---|
| `constructor` | Initial state / `useState` initialiser | Avoid side effects in render |
| `componentDidMount` | `useEffect(() => {…}, [])` | Runs after paint in development and production; StrictMode double-invokes in development |
| `componentDidUpdate` | `useEffect(() => {…}, [deps])` | Compare previous values with a ref if needed |
| `componentWillUnmount` | Return cleanup from `useEffect` | Clean up timers, subscriptions, abort requests |
| `shouldComponentUpdate` | `React.memo` + `useMemo`/`useCallback` | Or use a selector store; React Compiler can help |
| `getSnapshotBeforeUpdate` | `useLayoutEffect` | DOM measurement before paint |
| `componentDidCatch` | Error Boundary (class or `react-error-boundary`) | Still no hook equivalent for `componentDidCatch`/`getDerivedStateFromError` |
| `render` | Function body | Must be pure; no side effects |

### 4.3 Effect ordering and cleanup

- Effects run **after** the render is committed to the DOM.
- Cleanup runs before the next effect and on unmount.
- In development with StrictMode, React mounts, runs effects, cleans up, and runs effects again to surface missing cleanup. This is a feature, not a bug.
- `useLayoutEffect` runs synchronously after DOM mutations and before paint. Use it for measuring an element before showing it.
- Effects should be **idempotent** and have a cleanup that fully reverses setup.
- If you are synchronising with an external system, use `useEffect`. If you are responding to a user event, use an event handler. If you are deriving data from props/state, compute it during render.
- For async effects, use a cancellation flag or `AbortController` to avoid setting state after unmount or after a newer request.

```tsx
useEffect(() => {
  const controller = new AbortController();
  let active = true;
  fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal: controller.signal })
    .then((r) => r.json())
    .then((data) => { if (active) setResults(data); })
    .catch((err) => { if (err.name !== 'AbortError') setError(err); });
  return () => { active = false; controller.abort(); };
}, [query]);
```

### 4.4 Stale closures

A closure captures the values from the render in which it was created. Common fixes:

- Use the functional form of `setState`: `setCount((c) => c + 1)`.
- Add the values to the dependency array.
- Keep the latest value in a ref when you deliberately want a stable callback.
- Move the logic into an event handler or `useEffect` with correct dependencies.
- Do not "fix" it by omitting dependencies; that hides bugs.

### 4.5 Context re-renders

When a context value changes, every consumer re-renders. Fixes:

- Split contexts by concern and update frequency (e.g. `AuthUserContext` vs `AuthActionsContext`).
- Memoise the provider value with `useMemo`.
- Keep low-frequency values in context and high-frequency values in a store with selectors.
- Use `children` as props to avoid re-rendering subtrees that don't consume the context.
- Measure with the React Profiler before optimising.

### 4.6 Rendering, reconciliation and the Virtual DOM

- **Render phase:** React calls components and computes the desired UI tree. It must be pure.
- **Commit phase:** React applies the minimal DOM mutations and runs layout effects and effects.
- **Reconciliation:** React compares the new element tree with the previous one. `key` tells React the identity of a list item. Stable keys preserve state and avoid re-creating DOM nodes.
- **Fiber:** React's internal architecture that allows it to pause, resume and prioritise work. Concurrent rendering can interrupt a render and restart it; that is why render must be pure.
- **Batching:** React batches state updates in event handlers and (in React 18+) in promises, timeouts and native events. Multiple updates in one tick produce one render.
- **StrictMode:** Development-only double rendering/effects; production is unaffected.
- **Virtual DOM vs DOM:** The virtual DOM is a JavaScript description of the UI. The real DOM is expensive to mutate; React computes a diff and commits minimal changes. "Virtual DOM is always faster" is wrong — it has overhead; its value is predictable updates and a declarative programming model.
- **Keys:** Do not use array index keys for reorderable or stateful lists. Use a stable ID. A random key on every render forces remounts and loses state/focus.

### 4.7 Error boundaries

```tsx
class ErrorBoundary extends React.Component<
  { children: React.ReactNode; fallback: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }
  componentDidCatch(error: Error, info: React.ErrorInfo) {
    reportError(error, info.componentStack);
  }
  render() {
    return this.state.hasError ? this.props.fallback : this.props.children;
  }
}
```

- Error boundaries catch errors during rendering, lifecycle methods and constructors of their children.
- They do **not** catch event handler errors, async errors, server-side rendering errors (in the same way), or errors in the boundary itself. Use `window.onerror`/`unhandledrejection` or a framework error reporter for those.
- Place boundaries around routes, MFEs, and risky widgets; provide a reset key to recover.
- In React 19, `createRoot`/`hydrateRoot` accept `onCaughtError`, `onUncaughtError`, `onRecoverableError` for reporting.

### 4.8 Suspense, transitions and deferred values

- `<Suspense fallback={...}>` shows a fallback while a child suspends (lazy component, `use` promise, RSC streaming).
- `lazy` + `Suspense` for code splitting: `const Chart = lazy(() => import('./Chart'))`.
- `useTransition` marks a state update as non-urgent: `const [isPending, startTransition] = useTransition(); startTransition(() => setQuery(next))`.
- `useDeferredValue` returns a deferred version of a value: the urgent input updates immediately, the slow list updates later.
- `useTransition` is about **state updates**; `useDeferredValue` is about **a value**. Both let you avoid blocking urgent interactions.
- Don't hide already-visible content behind a Suspense fallback on every keystroke; use transitions to keep the old UI visible while new content resolves.
- For SSR, streaming with Suspense lets the server flush the shell early and fill slow regions later.

### 4.9 Controlled vs uncontrolled components

- **Controlled:** React state is the source of truth; `value` + `onChange`.
- **Uncontrolled:** the DOM holds the value; `defaultValue` + `ref` (or `FormData` in a form action).
- Controlled is better for validation, derived UI and dynamic behaviour; uncontrolled is simpler for large forms and closer to native form behaviour.
- React 19 form actions with `FormData` make uncontrolled inputs practical while still having a React-managed action.

### 4.10 Portals

- `createPortal(child, document.body)` renders outside the parent DOM hierarchy.
- React event bubbling still follows the React tree, not the DOM tree.
- Use for modals, tooltips and toasts; manage focus, `aria-modal`, Escape and restoration manually or use the native `<dialog>` element.

---

## 5. React 19 + TypeScript patterns

```tsx
import type { ComponentProps, ReactNode, MouseEvent, ChangeEvent } from 'react';

type ButtonProps = ComponentProps<'button'> & {
  variant?: 'primary' | 'secondary';
  children: ReactNode;
};

export function Button({ variant = 'primary', children, ...rest }: ButtonProps) {
  return <button data-variant={variant} {...rest}>{children}</button>;
}

// Generic list component
type ListProps<T> = {
  items: T[];
  getKey: (item: T) => string;
  renderItem: (item: T) => ReactNode;
};

export function List<T>({ items, getKey, renderItem }: ListProps<T>) {
  return <ul>{items.map((item) => <li key={getKey(item)}>{renderItem(item)}</li>)}</ul>;
}

// Event handlers
function handleClick(event: MouseEvent<HTMLButtonElement>) {
  event.preventDefault();
}
function handleChange(event: ChangeEvent<HTMLInputElement>) {
  console.log(event.target.value);
}

// Refs
const dialogRef = useRef<HTMLDialogElement>(null);

// State
const [items, setItems] = useState<Item[]>([]);
const [selected, setSelected] = useState<Item | null>(null);
```

**Likely TypeScript questions:** `type` vs `interface`, `unknown` vs `any`, discriminated unions, generics, `satisfies`, `as const`, utility types, `ReactNode` vs `JSX.Element`, event types, typing `useRef`, typing a generic component, and how to type a `useActionState` action. Details are in [02 — JavaScript and TypeScript](02%20—%20JavaScript%20and%20TypeScript.md).

---

## 6. Rapid-fire React questions

**Q: Why does React need a Virtual DOM?**
It gives a declarative model: you describe the UI for a given state, React computes the difference and commits minimal real-DOM changes. It also enables cross-platform rendering and concurrent features. It isn't inherently faster than careful manual DOM manipulation, but it makes complex UIs predictable and maintainable.

**Q: What happens when `setState` is called?**
React schedules an update. In React 18/19, updates are batched and may be processed concurrently. The component re-renders, the new tree is reconciled with the old, and the commit phase applies the changes. Calling `setState` does not immediately mutate the DOM synchronously.

**Q: Why are keys important?**
Keys give elements identity across renders. Without stable keys, React may reuse DOM nodes/state for the wrong item when a list reorders, causing bugs and lost focus. Index keys are acceptable only for static lists that never reorder or change length.

**Q: What is the difference between `useEffect` and `useLayoutEffect`?**
`useEffect` runs asynchronously after paint; `useLayoutEffect` runs synchronously after DOM mutations and before paint. Use `useLayoutEffect` for DOM measurements that must happen before the user sees the result; otherwise prefer `useEffect`. `useLayoutEffect` warns on the server; use an isomorphic layout effect or avoid it in SSR.

**Q: How do you avoid unnecessary re-renders?**
Measure first. Then: keep state local, split contexts, use selectors with external stores, memoise expensive computations and callbacks, use `React.memo` for pure components, virtualise long lists, code-split, and reduce the amount of state that changes. React Compiler can automate some memoisation but doesn't fix a bad state architecture.

**Q: What is tearing?**
With concurrent rendering, a component tree can read inconsistent values from an external store if the store changes during a render. `useSyncExternalStore` subscribes in a way that keeps the tree consistent. Libraries like Zustand use it internally.

**Q: What is hydration?**
After SSR, React attaches event listeners and reconciles the client tree with the server HTML. A hydration mismatch means the server and client rendered different markup; React 19 gives better diagnostics but the fix is to make the first client render match the server (no `window`/`Date`/random values during the initial render; use effects for client-only values; valid HTML nesting).

**Q: What causes hydration mismatches?**
Timestamps/timezones, `Math.random()`, locale formatting differences, invalid HTML nesting, browser extensions mutating the DOM, conditional rendering based on `window`/`localStorage`, and third-party scripts injecting markup. Fix the cause; use `suppressHydrationWarning` only for unavoidable leaf text.

**Q: What is the difference between `useMemo` and `React.memo`?**
`useMemo` memoises a computed value inside a component. `React.memo` wraps a component and skips re-rendering when props are shallow-equal. They solve different problems and are often used together.

**Q: Why not put everything in Context?**
Every consumer re-renders when the value changes, and context has no selector mechanism. Context is for low-frequency, broadly needed values (theme, locale, auth user, feature flags). Use a store with selectors for high-frequency or fine-grained state.

**Q: What is an error boundary's limitation?**
It doesn't catch event handler errors, async errors, SSR errors, or errors thrown in the boundary itself. Use global error handlers and server-side error handling for those.

**Q: What are React 19's breaking changes?**
Legacy APIs such as `ReactDOM.render`, `hydrate`, `findDOMNode`, `unmountComponentAtNode` were removed; `propTypes` and `defaultProps` are no longer supported on function components (use TypeScript/default parameters); ref cleanup semantics changed; `react-dom/test-utils` is deprecated in favour of `act` from React. Check the official upgrade guide for the exact list before claiming specifics.

**Q: How would you upgrade a large app to React 19?**
Inventory dependencies and React reliance; upgrade the framework/build tooling first; run codemods; fix deprecated APIs; add tests around forms/refs; upgrade in a branch or behind a feature flag; compare bundle size, hydration warnings and performance; roll out incrementally by route or micro frontend. Don't big-bang it in a monolith.

**Q: What is the React Compiler?**
A build-time compiler that automatically memoises components and hooks based on an analysis of your code, reducing the need for manual `useMemo`/`useCallback`/`memo`. It works best when code follows the Rules of React (pure render, no mutation of props/state). It is opt-in and doesn't replace thinking about state architecture.

**Q: What is the difference between presentation and container components?**
Container components hold data fetching/state and pass props; presentational components render UI from props. With hooks, the container role often becomes a custom hook (`useProducts`) plus a presentational component. The separation still improves testability and reuse.

**Q: What is `useId` for?**
Generating stable, unique IDs that are consistent between server and client, for accessibility attributes like `aria-labelledby`. It is not for list keys.

**Q: When would you use `useReducer` over `useState`?**
When state transitions are complex, multiple values change together, or you want a reducer function that can be unit-tested. It also centralises the "what happened" logic.

**Q: What is a custom hook?**
A function starting with `use` that composes React hooks to encapsulate reusable stateful logic. It shares logic, not state. It must follow the Rules of Hooks.

**Q: What are the Rules of Hooks and why do they exist?**
Call hooks only at the top level of a component or another hook, and only in React functions. React stores hook state by call order; conditional calls would shift the order and corrupt state.

**Q: What is the difference between `null`, `undefined` and empty state in UI?**
`null` often means "not loaded / no value"; `undefined` can mean "not provided"; an empty array means "loaded, no results". Good UI distinguishes loading, empty, error and success states. This is also a common accessibility/testing question.

**Q: How do you handle async state in React 19 without a data library?**
Use a Server Component for server data, or a client component with `useEffect` + `AbortController`, or a framework loader/action. In production, a server-state library (TanStack Query) or framework data APIs are usually better. Avoid setting state after unmount; handle errors and loading explicitly.

**Q: What is `useSyncExternalStore` used for?**
Subscribing to external stores (browser APIs, state libraries) in a way that is consistent with concurrent rendering. It takes `subscribe`, `getSnapshot` and an optional `getServerSnapshot`.

**Q: What is the `key` prop on a component?**
It's a special React prop used for identity, not passed to the component. Changing the key remounts the component and resets state — useful for intentionally resetting a form when the selected product changes.

**Q: How do you test a component that uses `use` or Suspense?**
Wrap it in `<Suspense>` and an error boundary; use `await screen.findBy...` or `act`; for promises, use a resolved/rejected deferred promise. React Testing Library supports `findBy*` for async. For Server Components, test the server logic separately and use framework/E2E tests for the composition.

**Q: What is the difference between `renderToString` and streaming SSR?**
`renderToString` blocks until the whole HTML is ready and doesn't support Suspense streaming in the same way. Streaming APIs (`renderToPipeableStream` for Node, `renderToReadableStream` for edge) flush the shell early and stream Suspense boundaries as they resolve. In React 19 frameworks, streaming is the default for SSR.

**Q: How do you measure React performance?**
React DevTools Profiler (render durations, why components rendered), browser Performance panel (long tasks, hydration), Lighthouse/WebPageTest (lab metrics), RUM with `web-vitals` (field p75 LCP/INP/CLS), and bundle analysis. Track before/after with a consistent setup.

---

# 02 — JavaScript and TypeScript

---

**Previous:** [00 — Start Here](00%20—%20Start%20Here.md) · **Next:** [02 — JavaScript and TypeScript](02%20—%20JavaScript%20and%20TypeScript.md) · [Index](../../Tesco-Interview-Prep.md)
