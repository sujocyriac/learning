# 06 — System Design and Coding Exercises

> [← Back to index](../../Tesco-Interview-Prep.md)

---

## 1. System design framework

Use this structure every time. It keeps you from jumping into boxes and missing requirements.

1. **Clarify requirements**
   - Functional: what must the user do?
   - Non-functional: users, markets, latency, availability, SEO, accessibility, security, compliance, traffic patterns.
   - Constraints: existing stack, team topology, release cadence, budget, deadline.
2. **Estimate scale** (rough numbers are fine)
   - Daily/monthly users, peak concurrent users, requests per second, data size, page views.
   - Mobile vs desktop, geography, peak events (Black Friday, Christmas).
3. **API and data model**
   - Key entities (product, basket, user, order), endpoints/queries, payload shapes.
4. **High-level architecture**
   - Client → CDN/edge → shell/BFF → services → data stores.
   - Draw the simplest boxes first; label data flow and protocols.
5. **Deep dive on the hard parts**
   - Rendering strategy, caching, state, MFE boundaries, auth, real-time, consistency.
6. **Reliability, security, observability**
   - Failure modes, fallbacks, rate limiting, CSP, authZ, metrics, logs, traces, alerts.
7. **Trade-offs and rollout**
   - Options, why you chose one, migration path, feature flags, canary, rollback.
8. **Bottlenecks and next steps**
   - What would break first at 10x? What would you measure? What would you do differently with more time?

**Interviewer phrases to listen for:** "at scale", "what if it fails", "how do you know", "why not", "what would you change", "how would you migrate".

---

## 2. Design prompt: Tesco micro-frontend shell

**Prompt:** *Design the shell that composes Tesco's micro-frontends across the product, basket and account domains.*

**Clarify:**

- Domains and teams; number of remotes (start with 3–5; scale to 10+).
- Rendering: SEO-critical pages need SSR/RSC; account/basket can be CSR.
- Four viewports, WCAG 2.2 AA, Core Web Vitals; 99.9% availability; independent deploys.
- Existing stack: React 19, TypeScript, design system, Webpack/Module Federation or a framework; CDN; BFF.

**High-level architecture**

```
Browser
  └── CDN/edge ── shell HTML/RSC payload, static assets, remote entries
        └── Shell (SSR/streaming, router, auth context, design-system provider)
              ├── remote registry (manifest → URLs, versions, flags)
              ├── ErrorBoundary + Suspense per remote
              ├── analytics/RUM + correlation ID
              └── remotes:
                    products (RSC/SSR for SEO)
                    search (client/SSR hybrid)
                    basket (CSR, optimistic)
                    account (CSR)
                    recommendations (streamed)
        └── BFF (GraphQL/REST aggregation, auth/session, caching)
              └── domain services
```

**Shell responsibilities**

- Top-level routing and URL contract; deep-link support; 404/redirect handling.
- Layout: header, footer, navigation, skip link, main landmark; design-system provider and tokens.
- Auth: OIDC/OAuth with BFF; user context; session expiry; guarded routes.
- Remote loading: manifest/registry with version, URL, enabled flags; timeout, retry, fallback.
- Error boundaries + Suspense boundaries per remote; remote-down fallback; telemetry.
- Cross-cutting: analytics, consent, feature flags, i18n/locale, theme, accessibility.
- Performance: critical CSS, preconnect to remote origins, prefetch likely remotes, resource hints, budget enforcement.
- Security: CSP, Trusted Types, CORS, SRI where possible, dependency policy.
- Developer experience: local dev with remotes, Storybook, typed contracts, scaffolding, preview deployments.

**What the shell must *not* own:** domain business logic, domain state, domain API calls (use BFF/remote), design-system implementation details.

**Remote contract**

```ts
export type RemoteManifest = {
  name: string;
  version: string;
  entry: string; // remoteEntry.js or manifest URL
  exposed: Record<string, string>; // e.g. './ProductGrid': './src/ProductGrid'
  compatibility: { shell: string; react: string; designSystem: string };
  flags?: string[];
};
```

- Versioned manifest fetched at startup or build; fallback to last known good.
- Contract tests in CI; N-1 compatibility; canary; kill switch.

**Communication**

- URL for navigation/filters/search.
- Shell-provided context for auth user, locale, theme, feature flags.
- Typed events for basket updates, notifications, analytics.
- BFF as source of truth for shared data.
- No shared global store for domain internals.

**Rendering and performance**

- Shell SSR/streaming; SEO pages use RSC/SSR; account/basket CSR.
- Critical CSS inline; preload LCP image/font; defer third-party; prefetch remote entry for likely navigation.
- Per-remote JS budget; shared React/design system singletons; bundle analysis; RUM p75.
- Error boundaries and Suspense prevent one slow remote from blocking the shell.

**Failure modes**

| Failure | Mitigation |
|---|---|
| Remote entry 404/timeout | Timeout + retry, fallback UI, flag off, alert |
| Remote throws on render | Error boundary, fallback, telemetry with remote/version |
| React version mismatch | Shared singleton, requiredVersion, CI compatibility matrix, fail fast in canary |
| CSS leak | CSS Modules/layers/prefix; visual regression; shell reset ownership |
| Route conflict | Shell owns routes; contract tests; 404 fallback |
| Auth/session expiry | BFF refresh, redirect to login, preserve return URL |
| BFF outage | Cache/stale-while-revalidate, degraded mode, circuit breaker |
| Bad deploy | Canary, feature flag, instant rollback, versioned remote entries |

**Observability**

- RUM: LCP/INP/CLS by route and remote; JS bytes; remote load failures.
- Errors: remote/version tags, stack traces with source maps, release health.
- Traces: browser → BFF → services with correlation ID.
- Dashboards: deploy markers, canary vs baseline, error rate, p95 latency.
- Alerts: remote failure rate, CWV regression, 5xx spike.

**Trade-offs**

- Runtime federation gives autonomy but adds version skew and loading complexity.
- SSR/RSC improves SEO/LCP but adds server cost/caching complexity.
- Shared design system gives consistency but creates a release dependency.
- A shell-owned shared store simplifies some flows but couples teams; prefer contracts/events.

**Rollout**

1. Build shell + one SEO page remote; keep existing page behind a flag.
2. Migrate one route; compare RUM/errors; fix contracts.
3. Add basket/account remotes; run contract/version matrix.
4. Enable by default; remove fallback after a stable window.
5. Establish platform team or guild for governance.

---

## 3. Design prompt: a design system for four viewports

**Prompt:** *Design Tesco's component library and design tokens for web across four viewports.*

**Requirements:** React 19 + TypeScript, WCAG 2.2 AA, theming (light/dark/high contrast), four viewports, SSR-safe, tree-shakeable, versioned, documented, testable, adoptable by multiple teams, Figma-aligned.

**Architecture**

- **Tokens:** primitive (`blue-500`, `space-4`) → semantic (`color-text-primary`, `space-inline-md`) → component tokens (`button-bg-primary`). Export CSS custom properties, TS objects, and Figma variables.
- **Components:** headless logic + styled layer (Radix/React Aria/base UI if appropriate) or native-first components; compound components; controlled/uncontrolled; polymorphic `as` prop used carefully.
- **Layout primitives:** `Stack`, `Grid`, `Container`, `Cluster`, `Sidebar`; container queries; responsive props via tokens.
- **Theming:** CSS custom properties on `:root`/`[data-theme]`; `prefers-color-scheme`; high-contrast/forced-colors; contrast checks.
- **Documentation:** Storybook with MDX; usage, anatomy, accessibility, do/don't, tokens; live examples; code snippets.
- **Testing:** unit/RTL, jest-axe, visual regression (Percy/Chromatic) at four viewports and themes, interaction tests (Storybook play), SSR smoke test.
- **Build:** TypeScript types, ESM + CJS (or ESM-only), CSS extraction or CSS modules, tree-shakeable exports, `sideEffects: false`, peerDependencies React/React DOM.
- **Versioning/release:** semver, changelog, codemods, deprecation warnings, support one major back, release automation.
- **Governance:** contribution guide, RFC/design review, accessibility review, API review, adoption metrics, office hours, champions.

**Four viewports:** tokens define breakpoints; components use intrinsic layout/container queries; visual tests at 320/768/1024/1440; touch targets; zoom/reflow; no fixed pixel widths; fluid typography with `clamp()`.

**Trade-offs**

- Headless library gives accessibility and behaviour but adds a dependency and styling work.
- Native-first components are lighter but more work for complex widgets.
- CSS-in-JS gives theme ergonomics but runtime cost; prefer build-time CSS/tokens.
- Monorepo package is easy to consume but couples releases; MFE sharing needs singleton/version policy.

---

## 4. Design prompt: product search and autocomplete

**Prompt:** *Design a fast, accessible product search experience with autocomplete for Tesco's web app.*

**Requirements:** sub-200ms perceived suggestions, 95+ Lighthouse, SEO for search results pages, keyboard/screen-reader accessible, cancellation of stale requests, caching, analytics, resilient when the search service is slow.

**Client flow**

1. User types; input is debounced (~200–300ms) and `useDeferredValue` keeps typing responsive.
2. Abort previous request with `AbortController`; ignore stale responses by request ID/query.
3. Cache suggestions per query in an LRU (short TTL, max entries); show recent/popular suggestions on focus.
4. Render listbox with `role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`; keyboard up/down/enter/escape; announce result count politely.
5. Empty, loading, error, no-results states; retry on error; don't block typing.
6. On submit, navigate to results page with URL query; results page SSR/RSC for SEO and LCP.

**Server/API**

- Search service/BFF endpoint `/api/search/suggest?q=`; debounce server-side per session/IP; rate limit; cache popular queries at edge with short TTL; don't cache personalized suggestions publicly.
- Results endpoint with pagination, filters, sort; cursor pagination; stable sort; facets; spell correction.
- Ranking: relevance, availability, popularity, personalization (if any); expose why (optional).
- Analytics: query, selected suggestion, position, latency; privacy/consent.

**Performance**

- Preconnect to search API/CDN; HTTP cache for popular suggestions; in-memory LRU client-side; avoid re-fetching on repeated queries.
- Don't ship a heavy search client; code-split; use native input and listbox.
- Results page: SSR/RSC, streamed product grid, image optimization, LCP preload, pagination; virtualize only if needed.
- Measure: INP on typing, LCP on results, suggestion latency p95, error rate.

**Accessibility**

- Combobox pattern; label; instructions; keyboard; `aria-activedescendant`; live region for result count; focus management; no keyboard trap; touch targets; contrast.
- Screen reader test with NVDA/VoiceOver.

**Failure modes**

- Search service slow/down: timeout, fallback to cached/popular suggestions, show error, don't block submit; circuit breaker.
- Stale responses: abort/sequence number.
- XSS via query: escape output; validate; CSP.
- Abusive queries: rate limit, length limit, sanitize.

**Trade-offs**

- Client-side caching improves repeat queries but can be stale; TTL and invalidation.
- Server-side edge caching improves latency but risks personalization/poisoning; key carefully.
- Typeahead adds requests; debounce/abort/cache; measure INP.
- SSR results improve SEO/LCP but add server cost; use RSC/streaming and cache.

---

## 5. Design prompt: frontend performance monitoring

**Prompt:** *Design a system to establish and monitor production performance baselines for Tesco's web apps.*

**Components**

- **Collection:** `web-vitals` in the browser; send LCP/INP/CLS/TTFB/FCP with page type, route, release, device, connection, country, authenticated flag, sample rate.
- **Transport:** `navigator.sendBeacon`/`fetch(keepalive)`; batch; respect consent; sample high-traffic pages; avoid blocking the page.
- **Ingestion:** endpoint → queue → stream processor → time-series/metrics store + data warehouse.
- **Aggregation:** p50/p75/p95 by route, release, device, geography; CWV thresholds; compare canary vs baseline.
- **Dashboards/alerts:** per route and release; alerts on p75 regression, error spikes, remote load failures.
- **Lab:** Lighthouse CI on PRs; WebPageTest for deep dives; bundle size budgets.
- **Privacy:** no PII; aggregate; consent; retention; IP truncation.

**Baseline process:** define metrics/segments → collect for a stable period → set budgets → gate PRs → canary → monitor → iterate.

**Trade-offs:** sampling reduces cost but can miss rare routes; RUM is noisy but real; lab is controlled but synthetic; alert thresholds need tuning to avoid fatigue.

---

## 6. Coding exercises

Practice explaining each solution before writing code. State assumptions and edge cases.

### 6.1 `useDebounce`

```tsx
import { useEffect, useState } from 'react';

export function useDebounce<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}
```

**Follow-up:** What if `delay` changes? The effect re-runs and restarts the timer. What if the component unmounts? Cleanup clears the timer.

### 6.2 `useFetch` with cancellation and error handling

```tsx
import { useEffect, useState } from 'react';

type FetchState<T> = { data: T | null; loading: boolean; error: Error | null };

export function useFetch<T>(url: string): FetchState<T> {
  const [state, setState] = useState<FetchState<T>>({ data: null, loading: true, error: null });

  useEffect(() => {
    const controller = new AbortController();
    setState({ data: null, loading: true, error: null });

    fetch(url, { signal: controller.signal })
      .then(async (res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return (await res.json()) as T;
      })
      .then((data) => setState({ data, loading: false, error: null }))
      .catch((error: unknown) => {
        if (error instanceof DOMException && error.name === 'AbortError') return;
        setState({ data: null, loading: false, error: error instanceof Error ? error : new Error('Unknown error') });
      });

    return () => controller.abort();
  }, [url]);

  return state;
}
```

**Follow-ups:** Use a data library for caching/dedupe; add retry/timeout; avoid race conditions; handle 204/no-content; don't set state after unmount (abort handles it).

### 6.3 Autocomplete hook (debounce + abort + cache)

```tsx
import { useEffect, useState, useDeferredValue } from 'react';

type Product = { id: string; name: string };
const cache = new Map<string, Product[]>();

export function useProductSearch(query: string) {
  const deferredQuery = useDeferredValue(query.trim());
  const [results, setResults] = useState<Product[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    if (!deferredQuery) {
      setResults([]);
      setError(null);
      setLoading(false);
      return;
    }

    const cached = cache.get(deferredQuery);
    if (cached) {
      setResults(cached);
      setError(null);
      setLoading(false);
      return;
    }

    const controller = new AbortController();
    setLoading(true);

    fetch(`/api/search?q=${encodeURIComponent(deferredQuery)}`, { signal: controller.signal })
      .then(async (res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return (await res.json()) as Product[];
      })
      .then((data) => {
        cache.set(deferredQuery, data);
        setResults(data);
        setError(null);
      })
      .catch((err: unknown) => {
        if (err instanceof DOMException && err.name === 'AbortError') return;
        setError(err instanceof Error ? err : new Error('Search failed'));
      })
      .finally(() => {
        if (!controller.signal.aborted) setLoading(false);
      });

    return () => controller.abort();
  }, [deferredQuery]);

  return { results, loading, error };
}
```

**Follow-ups:** Cap the cache (LRU), expire entries, handle stale responses, debounce if needed (deferred value is not a debounce), announce result count for accessibility.

### 6.4 Accessible modal with native `<dialog>`

```tsx
import { useEffect, useRef, type ReactNode } from 'react';

type ModalProps = {
  open: boolean;
  onClose: () => void;
  title: string;
  children: ReactNode;
};

export function Modal({ open, onClose, title, children }: ModalProps) {
  const dialogRef = useRef<HTMLDialogElement>(null);

  useEffect(() => {
    const dialog = dialogRef.current;
    if (!dialog) return;
    if (open && !dialog.open) dialog.showModal();
    if (!open && dialog.open) dialog.close();
  }, [open]);

  return (
    <dialog ref={dialogRef} onClose={onClose} aria-labelledby="modal-title" className="modal">
      <h2 id="modal-title">{title}</h2>
      <div>{children}</div>
      <button type="button" onClick={() => dialogRef.current?.close()}>Close</button>
    </dialog>
  );
}
```

**Follow-ups:** Native `<dialog>` gives focus trapping, Escape and focus restoration in modern browsers; test Safari/Firefox/assistive tech. For a custom modal, implement focus trap, `aria-modal`, `inert` background, restore focus, and body scroll lock. Style `::backdrop`. Ensure the close button has an accessible name.

### 6.5 LRU cache

```ts
export class LRUCache<K, V> {
  private map = new Map<K, V>();

  constructor(private readonly capacity: number) {
    if (capacity <= 0) throw new Error('capacity must be positive');
  }

  get(key: K): V | undefined {
    if (!this.map.has(key)) return undefined;
    const value = this.map.get(key)!;
    this.map.delete(key);
    this.map.set(key, value); // re-insert to mark as most recently used
    return value;
  }

  put(key: K, value: V): void {
    if (this.map.has(key)) this.map.delete(key);
    this.map.set(key, value);
    if (this.map.size > this.capacity) {
      const oldestKey = this.map.keys().next().value;
      if (oldestKey !== undefined) this.map.delete(oldestKey);
    }
  }

  has(key: K): boolean { return this.map.has(key); }
  get size(): number { return this.map.size; }
}
```

**Complexity:** O(1) get/put using `Map` insertion order. **Follow-up:** TTL cache, or use `quick-lru`.

### 6.6 `Promise.all` polyfill

```ts
export function promiseAll<T>(iterable: Iterable<T | PromiseLike<T>>): Promise<T[]> {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    const results = new Array<T>(items.length);
    let remaining = items.length;

    if (remaining === 0) {
      resolve(results);
      return;
    }

    items.forEach((item, index) => {
      Promise.resolve(item).then(
        (value) => {
          results[index] = value;
          remaining -= 1;
          if (remaining === 0) resolve(results);
        },
        (error) => reject(error),
      );
    });
  });
}
```

**Follow-ups:** Preserve order; reject on first rejection; handle thenables via `Promise.resolve`; empty iterable resolves immediately; non-iterable throws (in a real polyfill you'd check). `Promise.allSettled` variant returns statuses.

### 6.7 Deep clone (with cycle handling)

```ts
export function deepClone<T>(value: T, seen = new WeakMap<object, unknown>()): T {
  if (value === null || typeof value !== 'object') return value;

  const objectValue = value as object;
  if (seen.has(objectValue)) return seen.get(objectValue) as T;

  if (value instanceof Date) return new Date(value.getTime()) as unknown as T;
  if (value instanceof RegExp) return new RegExp(value.source, value.flags) as unknown as T;

  if (value instanceof Map) {
    const copy = new Map<unknown, unknown>();
    seen.set(objectValue, copy);
    value.forEach((v, k) => copy.set(deepClone(k, seen), deepClone(v, seen)));
    return copy as unknown as T;
  }

  if (value instanceof Set) {
    const copy = new Set<unknown>();
    seen.set(objectValue, copy);
    value.forEach((v) => copy.add(deepClone(v, seen)));
    return copy as unknown as T;
  }

  const copy: Record<PropertyKey, unknown> | unknown[] = Array.isArray(value)
    ? []
    : Object.create(Object.getPrototypeOf(value));
  seen.set(objectValue, copy);

  for (const key of Reflect.ownKeys(objectValue)) {
    const descriptor = Object.getOwnPropertyDescriptor(objectValue, key);
    if (!descriptor) continue;
    if ('value' in descriptor) {
      descriptor.value = deepClone((objectValue as Record<PropertyKey, unknown>)[key], seen);
    }
    Object.defineProperty(copy, key, descriptor);
  }

  return copy as T;
}
```

**Follow-ups:** `structuredClone` is the built-in for structured data; it throws on functions/DOM nodes and does not preserve class prototypes. Mention `JSON.parse(JSON.stringify())` limitations. For interviews, a simpler recursive version plus discussion of cycles/Map/Set is often enough.

### 6.8 Flatten an object

```ts
export function flattenObject(
  input: Record<string, unknown>,
  prefix = '',
  output: Record<string, unknown> = {},
): Record<string, unknown> {
  for (const [key, value] of Object.entries(input)) {
    const path = prefix ? `${prefix}.${key}` : key;
    if (value !== null && typeof value === 'object' && !Array.isArray(value) && !(value instanceof Date)) {
      flattenObject(value as Record<string, unknown>, path, output);
    } else {
      output[path] = value;
    }
  }
  return output;
}
```

**Follow-ups:** Arrays can be flattened by index if required; empty objects may be dropped or kept; keys containing dots can collide (escape or use a different separator); cycle detection if input may be cyclic.

### 6.9 Typed event bus

```ts
type Handler<T> = (payload: T) => void;

export class EventBus<Events extends Record<string, unknown>> {
  private handlers: { [K in keyof Events]?: Set<Handler<Events[K]>> } = {};

  on<K extends keyof Events>(event: K, handler: Handler<Events[K]>): () => void {
    const set = this.handlers[event] ?? new Set<Handler<Events[K]>>();
    set.add(handler);
    this.handlers[event] = set;
    return () => { set.delete(handler); };
  }

  emit<K extends keyof Events>(event: K, payload: Events[K]): void {
    this.handlers[event]?.forEach((handler) => handler(payload));
  }
}

// Usage
type BasketEvents = {
  'basket:add': { productId: string; quantity: number };
  'basket:remove': { productId: string };
};
const bus = new EventBus<BasketEvents>();
const off = bus.on('basket:add', ({ productId }) => console.log(productId));
bus.emit('basket:add', { productId: '123', quantity: 1 });
off();
```

**Follow-ups:** Error isolation (one handler throwing shouldn't block others), `once`, wildcard events, async handlers, memory leaks (unsubscribe), versioned payloads. For MFE, wrap `window.dispatchEvent`/`CustomEvent` with a typed contract and validate at boundaries.

### 6.10 Virtualized list (fixed height)

```tsx
import { useState, type ReactNode } from 'react';

type VirtualListProps<T> = {
  items: T[];
  itemHeight: number;
  height: number;
  overscan?: number;
  renderItem: (item: T) => ReactNode;
};

export function VirtualList<T>({ items, itemHeight, height, overscan = 3, renderItem }: VirtualListProps<T>) {
  const [scrollTop, setScrollTop] = useState(0);
  const start = Math.floor(scrollTop / itemHeight);
  const visibleCount = Math.ceil(height / itemHeight);
  const from = Math.max(0, start - overscan);
  const to = Math.min(items.length, start + visibleCount + overscan);

  return (
    <div
      role="list"
      style={{ height, overflowY: 'auto', position: 'relative' }}
      onScroll={(event) => setScrollTop(event.currentTarget.scrollTop)}
    >
      <div style={{ height: items.length * itemHeight, position: 'relative' }}>
        {items.slice(from, to).map((item, index) => {
          const absoluteIndex = from + index;
          return (
            <div
              key={absoluteIndex}
              role="listitem"
              style={{
                position: 'absolute',
                top: absoluteIndex * itemHeight,
                height: itemHeight,
                left: 0,
                right: 0,
              }}
            >
              {renderItem(item)}
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

**Follow-ups:** Use a stable ID key, not index, if items have IDs; variable heights require measurement (ResizeObserver) or a library like TanStack Virtual; virtualized lists can hide content from screen readers — provide `aria-rowcount`/`aria-setsize` or a non-virtualized fallback; throttle scroll updates with `requestAnimationFrame`. This is a teaching implementation; production uses TanStack Virtual/react-window.

### 6.11 Infinite scroll hook

```tsx
import { useEffect, useRef } from 'react';

export function useInfiniteScroll(onIntersect: () => void, rootMargin = '200px') {
  const sentinelRef = useRef<HTMLDivElement | null>(null);
  const callbackRef = useRef(onIntersect);

  useEffect(() => { callbackRef.current = onIntersect; }, [onIntersect]);

  useEffect(() => {
    const node = sentinelRef.current;
    if (!node) return;
    const observer = new IntersectionObserver(
      (entries) => {
        const entry = entries[0];
        if (entry?.isIntersecting) callbackRef.current();
      },
      { rootMargin },
    );
    observer.observe(node);
    return () => observer.disconnect();
  }, [rootMargin]);

  return sentinelRef;
}
```

**Follow-ups:** Prevent duplicate fetches while loading; stop when no next page; handle errors with retry; ensure a "Load more" button alternative for keyboard/AT; preserve scroll position when prepending; `rootMargin` prefetches before the sentinel is visible.

### 6.12 Retry with exponential backoff and jitter

```ts
export async function retry<T>(
  operation: () => Promise<T>,
  options: { attempts?: number; baseDelayMs?: number; shouldRetry?: (error: unknown) => boolean } = {},
): Promise<T> {
  const { attempts = 3, baseDelayMs = 200, shouldRetry = () => true } = options;
  let lastError: unknown;

  for (let attempt = 0; attempt < attempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;
      if (attempt === attempts - 1 || !shouldRetry(error)) break;
      const delay = baseDelayMs * 2 ** attempt + Math.random() * baseDelayMs;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
  throw lastError;
}
```

**Follow-ups:** Retry only transient/idempotent failures; respect `Retry-After`; cap delay; support cancellation; avoid retrying 4xx except 408/429; don't retry non-idempotent POST without an idempotency key.

### 6.13 `useLocalStorage` (SSR-safe)

```tsx
import { useEffect, useState } from 'react';

export function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    if (typeof window === 'undefined') return initialValue;
    try {
      const stored = window.localStorage.getItem(key);
      return stored === null ? initialValue : (JSON.parse(stored) as T);
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch {
      // quota exceeded or storage disabled
    }
  }, [key, value]);

  return [value, setValue] as const;
}
```

**Follow-ups:** Hydration mismatch if the server renders `initialValue` and the client renders stored value on first render; use `useEffect` to sync after mount or `useSyncExternalStore`. Storage events for cross-tab sync. Never store tokens/secrets.

### 6.14 `usePrevious`

```tsx
import { useEffect, useRef } from 'react';

export function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T | undefined>(undefined);
  useEffect(() => { ref.current = value; }, [value]);
  return ref.current;
}
```

**Follow-ups:** It returns the value from the previous committed render; don't read/write refs during render (except initialisation) to stay concurrent-safe.

### 6.15 React 19 form with `useActionState`

```tsx
import { useActionState } from 'react';

type FormState = { error?: string; ok?: boolean };

async function submitReview(_prev: FormState, formData: FormData): Promise<FormState> {
  const rating = Number(formData.get('rating'));
  const title = String(formData.get('title') ?? '').trim();
  if (!title) return { error: 'Title is required' };
  if (!Number.isInteger(rating) || rating < 1 || rating > 5) return { error: 'Pick a rating' };
  await saveReview({ rating, title });
  return { ok: true };
}

export function ReviewForm() {
  const [state, formAction, isPending] = useActionState(submitReview, {});
  return (
    <form action={formAction} noValidate>
      <label htmlFor="title">Title</label>
      <input id="title" name="title" aria-invalid={Boolean(state.error)} aria-describedby="title-error" />
      {state.error && <p id="title-error" role="alert">{state.error}</p>}
      <label htmlFor="rating">Rating</label>
      <select id="rating" name="rating" defaultValue="5">
        {[5, 4, 3, 2, 1].map((n) => <option key={n} value={n}>{n}</option>)}
      </select>
      <button disabled={isPending}>{isPending ? 'Submitting…' : 'Submit'}</button>
    </form>
  );
}
```

**Follow-ups:** In a real app, use a Server Action or call an API with proper error handling; validate on the server too; the action receives previous state and `FormData`; `isPending` for UX; don't rely on `noValidate` for accessibility.

### 6.16 `useOptimistic`

```tsx
import { useOptimistic, useTransition } from 'react';

type Item = { id: string; name: string; pending?: boolean };

export function useAddItem(items: Item[], addItem: (name: string) => Promise<void>) {
  const [optimisticItems, addOptimisticItem] = useOptimistic(
    items,
    (current, name: string) => [...current, { id: `temp-${name}`, name, pending: true }],
  );
  const [isPending, startTransition] = useTransition();

  function add(name: string) {
    startTransition(async () => {
      addOptimisticItem(name);
      await addItem(name);
    });
  }

  return { items: optimisticItems, add, isPending };
}
```

**Follow-ups:** Use a unique temp ID; reconcile with the server response; don't use for irreversible/high-risk actions; handle failures (rollback is automatic when the action throws); test with delayed promises.

### 6.17 `useIntersectionObserver`

```tsx
import { useEffect, useRef, useState } from 'react';

export function useIntersectionObserver<T extends Element>(
  options: IntersectionObserverInit = { threshold: 0.1 },
) {
  const ref = useRef<T | null>(null);
  const [entry, setEntry] = useState<IntersectionObserverEntry | null>(null);

  useEffect(() => {
    const node = ref.current;
    if (!node) return;
    const observer = new IntersectionObserver(([visibleEntry]) => {
      setEntry(visibleEntry ?? null);
    }, options);
    observer.observe(node);
    return () => observer.disconnect();
  }, [options.threshold, options.root, options.rootMargin]);

  return { ref, entry, isIntersecting: entry?.isIntersecting ?? false };
}
```

**Follow-ups:** Destructure options to avoid re-creating the observer every render; use for lazy images, analytics visibility, infinite scroll; handle unsupported browsers with a fallback.

### 6.18 `groupBy`

```ts
export function groupBy<T, K extends PropertyKey>(items: T[], getKey: (item: T) => K): Record<K, T[]> {
  return items.reduce((groups, item) => {
    const key = getKey(item);
    (groups[key] ??= []).push(item);
    return groups;
  }, {} as Record<K, T[]>);
}
```

**Follow-ups:** `Object.groupBy` is now available in modern runtimes; handle prototype pollution if keys are user-controlled (`Object.create(null)` or `Map`); preserve order.

### 6.19 `memoize`

```ts
export function memoize<Args extends unknown[], Result>(fn: (...args: Args) => Result): (...args: Args) => Result {
  const cache = new Map<string, Result>();
  return (...args: Args) => {
    const key = JSON.stringify(args);
    const cached = cache.get(key);
    if (cached !== undefined) return cached;
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}
```

**Follow-ups:** Only pure functions; `JSON.stringify` key collisions/order issues; cache memory growth (LRU); `undefined` results; use `WeakMap` for object keys; don't memoise functions with side effects.

### 6.20 Quick coding patterns to know

- **Array dedupe:** `[...new Set(items)]` or `Map` by key.
- **Flatten array:** `array.flat(Infinity)` or recursive reduce.
- **Chunk array:** loop with `slice(i, i + size)`.
- **Shuffle:** Fisher–Yates.
- **Random ID:** `crypto.randomUUID()`.
- **Capitalise:** `s.charAt(0).toUpperCase() + s.slice(1)`.
- **Range:** `Array.from({ length: n }, (_, i) => i)`.
- **Object pick/omit:** `Object.fromEntries(Object.entries(obj).filter(...))`.
- **Debounced search with cancellation:** debounce + `AbortController` + request sequence.
- **Two-sum:** `Map` of complement → O(n).
- **Anagram/group:** sort letters or count frequency.
- **Deep equal:** recursive with type checks, `Object.is` for primitives, handle arrays/objects/Date/RegExp/cycles.
- **LRU:** `Map` order (above).
- **Event emitter:** above.
- **Currying:** `fn(a)(b)` via closure; `fn.length`.
- **Compose/pipe:** reduce over functions right-to-left / left-to-right.

---

# 07 — Agentic AI, Behavioural and Leadership

---

**Previous:** [05 — Testing, Tooling, State, APIs and Agile](05%20—%20Testing,%20Tooling,%20State,%20APIs%20and%20Agile.md) · **Next:** [07 — Agentic AI, Behavioural and Leadership](07%20—%20Agentic%20AI,%20Behavioural%20and%20Leadership.md) · [Index](../../Tesco-Interview-Prep.md)
