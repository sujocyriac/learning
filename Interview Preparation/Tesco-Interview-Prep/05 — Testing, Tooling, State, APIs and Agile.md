# 05 — Testing, Tooling, State, APIs and Agile

> [← Back to index](../../Tesco-Interview-Prep.md)

---

## 1. Testing

### 1.1 Test strategy

The test pyramid is a useful starting point, but the modern emphasis is on **confidence per test cost**:

| Layer | Purpose | Tools | Typical share | What to test |
|---|---|---|---|---|
| Static | Types, lint, formatting | TypeScript, ESLint, Prettier | — | Correctness, conventions, accessibility lint |
| Unit | Pure logic, hooks, small components | Jest/Vitest, RTL | ~50–60% | Reducers, utilities, hooks, component states |
| Integration | Component + API/mocks, routing, forms | RTL + MSW, Storybook play functions | ~25–35% | User flows within a feature/page |
| E2E | Critical journeys in a real browser | Playwright/Cypress | ~5–10% | Search → add to basket → checkout; auth; payment |
| Visual | Layout/style regressions | Percy/Chromatic | per component/page | Four viewports, themes, states |
| Contract | Shell ↔ remote / API contracts | Pact, schema tests, type tests | per boundary | Props/events/routes, API request/response |
| Accessibility | Automated checks | jest-axe, axe-core/Playwright, Lighthouse, Evinced | per component/page | Violations; manual keyboard/screen reader still required |
| Performance | Budgets/regressions | Lighthouse CI, WebPageTest, Autocannon | per PR/release | LCP/INP/CLS, bundle size, API latency |
| Manual/exploratory | The unexpected | Humans | — | Keyboard, screen reader, edge content, slow network |

**Coverage target:** the JD says 90%. Configure coverage on changed files and ideally globally:

```js
// jest.config.js (Jest)
module.exports = {
  collectCoverageFrom: ['src/**/*.{ts,tsx}', '!src/**/*.d.ts', '!src/**/index.ts'],
  coverageThreshold: {
    global: { branches: 90, functions: 90, lines: 90, statements: 90 },
  },
  setupFilesAfterEnv: ['<rootDir>/src/test/setup.ts'],
  testEnvironment: 'jsdom',
};
```

**Senior caveat:** coverage is a floor, not a goal. 100% coverage can still miss behaviour. Test user-visible behaviour and edge cases; use mutation testing (Stryker) if you need confidence in test quality.

### 1.2 React Testing Library

Principles:

- Test the component like a user, not its implementation.
- Query by role/label/text before `data-testid`; `getByRole('button', { name: /add to basket/i })`.
- Use `userEvent` over `fireEvent` for realistic interactions.
- Use `findBy*`/`waitFor` for async; avoid arbitrary sleeps.
- Test loading, empty, error, success, disabled and boundary states.
- Avoid snapshot tests for everything; they break on irrelevant markup changes.
- Mock at boundaries (network, router, auth), not deep internals.
- Use MSW (Mock Service Worker) to mock HTTP at the network layer.

```tsx
// Button.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Button } from './Button';

test('calls onClick and exposes an accessible name', async () => {
  const user = userEvent.setup();
  const onClick = jest.fn();
  render(<Button onClick={onClick}>Add to basket</Button>);

  const button = screen.getByRole('button', { name: /add to basket/i });
  await user.click(button);

  expect(onClick).toHaveBeenCalledTimes(1);
});
```

```tsx
// SearchResults.test.tsx with MSW
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { http, HttpResponse } from 'msw';
import { setupServer } from 'msw/node';

const server = setupServer(
  http.get('/api/search', ({ request }) => {
    const q = new URL(request.url).searchParams.get('q');
    return HttpResponse.json([{ id: '1', name: `Milk for ${q}` }]);
  }),
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

test('shows results after typing', async () => {
  const user = userEvent.setup();
  render(<SearchBox />);
  await user.type(screen.getByRole('searchbox', { name: /search/i }), 'milk');
  expect(await screen.findByText('Milk for milk')).toBeInTheDocument();
});
```

**React 19/Suspense testing:** wrap in `<Suspense fallback="loading">`; use `await screen.findBy...`; for `use(promise)`, pass a controlled deferred promise and resolve it inside `act`. Test error boundaries with a component that throws and assert the fallback.

### 1.3 Playwright

- E2E for critical user journeys, not every component.
- Use role-based locators (`getByRole`, `getByLabel`) for resilience and accessibility.
- Use `expect(locator).toBeVisible()` auto-waiting; avoid hard sleeps.
- Auth state via `storageState`/fixtures; isolated test data; API seeding.
- Run across Chromium/Firefox/WebKit and mobile viewports; parallelise; retries for flakes with investigation.
- Trace viewer, screenshots, video on failure.
- Visual comparisons (`toHaveScreenshot`) or Percy for visual regression.
- Network mocking with `page.route` for edge cases; use real APIs for critical paths.
- Accessibility: `@axe-core/playwright`.

```ts
// e2e/search.spec.ts
import { test, expect } from '@playwright/test';

test('guest can search and see results', async ({ page }) => {
  await page.goto('/');
  const search = page.getByRole('searchbox', { name: /search/i });
  await search.fill('milk');
  await page.getByRole('button', { name: /search/i }).click();
  await expect(page.getByRole('link', { name: /milk/i }).first()).toBeVisible();
});
```

**Flake control:** deterministic data, no arbitrary waits, stable selectors, isolate state, avoid shared accounts, retry only after root-cause analysis, run in parallel with unique data, mock time/randomness, record traces.

### 1.4 Visual testing (Percy)

- Capture component/page snapshots in CI at four viewports, themes and states (default, hover, focus, error, loading, empty).
- Percy uploads snapshots and compares against approved baselines; reviewers approve changes.
- Stabilise fonts/images/data; wait for network idle and fonts; disable animations.
- Use for design-system components, layout changes, MFE composition, CSS isolation checks.
- Don't rely on visual tests alone; they don't verify semantics or behaviour.

### 1.5 Accessibility testing (repeat from [section 04](04%20—%20Performance,%20Accessibility,%20Security,%20SEO%20and%20CSS.md))

- Automated: `jest-axe`, `@axe-core/playwright`, Lighthouse, WAVE, Evinced.
- Manual: keyboard-only, screen reader (NVDA/VoiceOver), zoom 200%/400%, contrast, reduced motion.
- Add accessibility checks to the Definition of Done and CI; but automated tools catch only a subset.

### 1.6 Testing an MFE

- Unit/component tests inside each remote.
- Contract tests: props, events, route paths, design tokens; schema validation; TypeScript type tests.
- Integration/E2E with the shell and real remote bundles; test remote-down fallback, version mismatch, slow remote, route conflicts, CSS leaks.
- Visual regression on the composed page at four viewports.
- Version matrix: current shell + current and previous remote versions.
- Performance tests on the composed page; RUM.

### 1.7 Testing rapid-fire

- **Jest vs Vitest:** Jest is mature, widely used; Vitest is Vite-native, faster, ESM-friendly. The concepts are similar; know your company's stack.
- **Mock vs stub vs spy:** mocks record calls and set expectations; stubs return canned answers; spies wrap real functions to observe calls. In practice, "mock" is used loosely.
- **`getBy` vs `queryBy` vs `findBy`:** `getBy` throws if absent; `queryBy` returns null (for asserting absence); `findBy` waits for appearance.
- **`fireEvent` vs `userEvent`:** `userEvent` simulates real user interaction (focus, keyboard, paste) more faithfully.
- **`act`:** wraps updates that cause React state changes; RTL handles most cases; use when testing hooks or manual updates.
- **Snapshot testing:** useful for small, stable output; brittle for large components; avoid as the primary test.
- **Code coverage types:** statements, branches, functions, lines; branch coverage is usually the most meaningful; enforce thresholds.
- **Mutation testing:** mutates code to see if tests fail; measures test effectiveness; slower.
- **Contract testing:** verifies that two services/components agree on an interface without full integration; useful for MFE/API boundaries.
- **Test doubles:** replace dependencies to isolate; prefer boundary mocks (network, time, auth) over internal mocks.
- **E2E flakiness:** usually timing, data, environment or selectors; fix the cause, don't just retry.
- **TDD:** write a failing test, make it pass, refactor; useful for logic and bugs; not a religion.
- **What not to test:** third-party library internals, implementation details, trivial markup, everything via E2E.

---

## 2. Build tooling and code quality

### 2.1 npm / package management

- `package.json`: dependencies vs devDependencies vs peerDependencies; scripts; engines; packageManager.
- Lockfile (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`): commit it; use `npm ci` in CI for reproducible installs.
- Semver: `^1.2.3` (minor updates), `~1.2.3` (patch), exact pin for critical deps; understand peer deps for React/design system.
- `npm audit`, Dependabot/Renovate, lockfile review, license checks.
- Workspaces/monorepo: npm workspaces, pnpm workspaces, Nx, Turborepo; task caching; shared design system package.
- Avoid duplicate React: `npm ls react`, `overrides`/`resolutions` if needed; check bundles.

### 2.2 Webpack / Babel / Vite

**Webpack concepts**

- **Entry:** starting module(s).
- **Output:** filename, path, publicPath, chunk names, hashing.
- **Loaders:** transform files (`babel-loader`/`ts-loader`, `css-loader`, `style-loader`, `sass-loader`, `asset modules` for images/fonts).
- **Plugins:** `HtmlWebpackPlugin`, `MiniCssExtractPlugin`, `DefinePlugin`, `ModuleFederationPlugin`, `BundleAnalyzerPlugin`.
- **Optimisation:** `splitChunks`, `runtimeChunk`, `treeShaking` (production mode), `minimizer`, `cache`, `moduleIds: 'deterministic'`.
- **Code splitting:** dynamic `import()`, route-based chunks, `React.lazy`.
- **Source maps:** `eval-source-map` dev, `hidden-source-map`/`source-map` production (careful not to expose source).
- **Dev server:** HMR, proxy, history API fallback.
- **Module Federation:** see [section 03](03%20—%20Micro%20Frontends%20and%20Large-Scale%20UI%20Systems.md).

**Babel:** JavaScript compiler; presets (`@babel/preset-env`, `@babel/preset-react`, `@babel/preset-typescript`), plugins, browserslist targets. Many modern stacks use SWC/esbuild instead; the concepts are the same (transpile, polyfill, syntax transform).

**Vite:** dev server with native ESM and fast HMR; production build uses Rollup (or Rolldown in newer versions); `vite.config.ts`; plugins; `import.meta.env`; environment variables only exposed with `VITE_` prefix (never put secrets there).

**Tree shaking:** remove unused ESM exports; requires static imports, side-effect-free modules, production mode; check bundle analyzer.

**Bundle analysis:** `webpack-bundle-analyzer`, `rollup-plugin-visualizer`, `source-map-explorer`; find large dependencies, duplicates, moment/lodash full imports, icon packs, polyfills.

### 2.3 ESLint, Prettier, TypeScript

- ESLint catches bugs and enforces conventions; `typescript-eslint`, `react-hooks`, `jsx-a11y`, `import` plugins.
- Flat config (`eslint.config.js`) is the modern format; share a config package across repos.
- Prettier handles formatting; don't fight it in ESLint.
- TypeScript strict mode; `tsc --noEmit` in CI; path aliases; `skipLibCheck` trade-offs.
- Pre-commit hooks (Husky + lint-staged) for fast checks; CI runs the full suite.
- Don't disable rules broadly; use targeted disables with a reason.

### 2.4 Git, GitHub and CI/CD

**Git**

- **Branching:** trunk-based development with short-lived feature branches and feature flags is common at scale; GitFlow for release-train products. Know both.
- **Rebase vs merge:** rebase feature branch on main for linear history; merge preserves branch context; never rebase shared/public branches.
- **Merge conflicts:** understand both sides, run tests, communicate; don't blindly accept theirs/ours.
- **Squash vs merge commits:** squash for a clean main history; merge commits preserve individual commits; follow team convention.
- **PRs:** small, focused, clear description, screenshots, test plan, linked ticket; review promptly; separate refactor from behaviour change.
- **Useful commands:** `git status`, `diff`, `log --oneline --graph`, `revert`, `cherry-pick`, `bisect`, `stash`, `reflog`, `blame`.
- **Protected main:** required reviews, status checks, no force-push.

**CI/CD pipeline (GitHub Actions example)**

```yaml
name: ci
on: [pull_request]
jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test -- --coverage
      - run: npm run build
      - run: npx size-limit
      - run: npx lighthouse-ci autorun
      - run: npx playwright test
```

- Stages: install → lint → typecheck → unit/integration → build → bundle budget → Lighthouse → E2E → visual → deploy.
- Cache dependencies and build artifacts; fail fast; parallelise independent jobs; required checks on PRs.
- Preview deployments per PR; canary/progressive rollout; rollback plan.
- Secrets in CI secret stores, not in repo; least privilege; pin actions to SHAs for supply-chain security.
- Artifacts: coverage reports, Lighthouse reports, Playwright traces, visual snapshots.

### 2.5 Tooling rapid-fire

- **npm vs pnpm:** pnpm uses a content-addressable store and symlinked node_modules; faster, disk-efficient; stricter dependency resolution.
- **Webpack vs Vite:** Webpack is mature and configurable, great for Module Federation; Vite is faster in dev and simpler, with a Rollup/Rolldown build. Module Federation is available in both.
- **Babel vs SWC/esbuild:** all transpile; SWC/esbuild are faster (Rust/Go); Babel has the largest plugin ecosystem.
- **ESLint vs Prettier:** ESLint catches code quality/bugs; Prettier formats. Use both.
- **`npm ci` vs `npm install`:** `ci` is reproducible from lockfile, deletes node_modules first; use in CI.
- **Semver:** major.minor.patch; breaking.feature.fix.
- **Peer dependency:** a dependency the consuming project must provide (e.g. React for a component library); avoids duplicate React.
- **Lockfile:** records exact resolved versions; commit it.
- **Monorepo:** one repo, many packages; benefits shared tooling/atomic changes; costs CI scale and ownership; use Nx/Turborepo.
- **CI vs CD:** continuous integration (merge frequently, verify) vs continuous delivery/deployment (always releasable / auto-deploy).
- **Feature flag:** decouples deploy from release; supports canary/kill switch; clean up flags.
- **Trunk-based development:** short-lived branches, frequent merge to main, feature flags; reduces integration pain.

---

## 3. State management

### 3.1 Decision framework

| Kind of state | Examples | Best tool |
|---|---|---|
| Local UI state | input value, open/closed, selected tab | `useState`/`useReducer` |
| URL state | filters, search, pagination, sort, selected tab | Router/search params |
| Server state | product data, user profile, orders | TanStack Query, RTK Query, framework loader/RSC, GraphQL client |
| Global client state | theme, locale, auth user, feature flags, basket summary | Context (low frequency), Zustand, Redux Toolkit |
| Form state | values, validation, touched, errors | React Hook Form + Zod, form actions |
| Machine/complex flow | checkout steps, multi-step wizards | XState or a reducer |
| High-frequency external state | mouse position, websocket stream, media player | `useSyncExternalStore`, refs, external store |

**Rule:** keep state as close as possible to where it is used. Lift only when needed. Don't put server data in a global client store by default.

### 3.2 Zustand

```ts
import { create } from 'zustand';

type BasketState = {
  items: Record<string, number>;
  add: (id: string) => void;
  remove: (id: string) => void;
  count: () => number;
};

export const useBasketStore = create<BasketState>((set, get) => ({
  items: {},
  add: (id) => set((state) => ({ items: { ...state.items, [id]: (state.items[id] ?? 0) + 1 } })),
  remove: (id) => set((state) => {
    const next = { ...state.items };
    delete next[id];
    return { items: next };
  }),
  count: () => Object.values(get().items).reduce((sum, n) => sum + n, 0),
}));
```

- Minimal boilerplate; hooks-based; selectors avoid re-renders: `useBasketStore((s) => s.items[id])`.
- Use `useShallow` for selecting multiple values; avoid selecting a new object/array every render.
- Middleware: `persist`, `devtools`, `immer`, `subscribeWithSelector`.
- Slices for large stores; keep actions close to state.
- Good for global client state; not a replacement for server-state caching.

### 3.3 Redux Toolkit

```ts
import { configureStore, createSlice, type PayloadAction } from '@reduxjs/toolkit';

type BasketState = { items: Record<string, number> };
const basketSlice = createSlice({
  name: 'basket',
  initialState: { items: {} } as BasketState,
  reducers: {
    add(state, action: PayloadAction<string>) {
      state.items[action.payload] = (state.items[action.payload] ?? 0) + 1; // Immer
    },
    remove(state, action: PayloadAction<string>) {
      delete state.items[action.payload];
    },
  },
});

export const { add, remove } = basketSlice.actions;
export const store = configureStore({ reducer: { basket: basketSlice.reducer } });
```

- Redux Toolkit includes Immer, Redux Thunk, DevTools; RTK Query for server state.
- Predictable, scalable, great DevTools; more boilerplate than Zustand.
- Use selectors (`createSelector`/Reselect) to avoid re-renders; normalise entities; keep reducers pure.
- Middleware for logging, analytics, side effects; RTK Query for caching/invalidation.
- When to use: large team, complex state transitions, time-travel debugging, many contributors; not for simple local state.
- Common mistakes: putting non-serialisable data in the store, duplicating server state, over-using global state, selecting whole state.

### 3.4 Context vs store

- Context is a dependency injection mechanism, not a state manager. It re-renders all consumers on value change.
- Use context for stable/low-frequency values: theme, locale, auth user, feature flags, design-system config.
- Split contexts: `UserContext` (changes rarely) vs `ThemeContext` vs `ActionsContext` (stable functions).
- For high-frequency state or many consumers with different needs, use a selector-based store.

### 3.5 Server state and data fetching

- **TanStack Query:** `useQuery` with `queryKey`, `queryFn`, `staleTime`, `gcTime`, `enabled`, `select`; `useMutation` with `onSuccess` invalidation and optimistic updates. Handles caching, dedupe, retries, background refetch, pagination/infinite queries.
- **RTK Query:** endpoints, cache tags, invalidation; integrates with Redux.
- **Framework loaders/RSC:** fetch on the server, stream with Suspense; mutations via actions.
- **GraphQL clients:** Apollo/urql; normalized cache; fragments; policies.
- **Don't** fetch in `useEffect` for every component without cancellation/caching; you'll get waterfalls, duplicate requests and race conditions.
- **Optimistic updates:** update UI immediately, roll back on error, reconcile with server response; use `useOptimistic` or query cache APIs.
- **Error handling:** distinguish network, auth, validation and server errors; show actionable messages; retry only idempotent/safe operations.

### 3.6 State rapid-fire

- **Redux vs Zustand:** Redux Toolkit is opinionated, scalable, DevTools/ecosystem; Zustand is minimal, hooks-first, less boilerplate. Choose based on team size, complexity and consistency.
- **Redux vs Context:** Redux is a store with reducers/selectors/middleware; Context just propagates a value. Context re-renders all consumers; Redux selectors can subscribe to slices.
- **RTK Query vs TanStack Query:** both server-state caches; RTK Query integrates with Redux store and cache tags; TanStack Query is framework-agnostic, very popular with React.
- **What is normalisation?** Storing entities by ID in a map and referencing IDs, avoiding duplication and inconsistent updates.
- **What is a selector?** A function that derives data from state; memoised selectors avoid recomputation and unnecessary renders.
- **What is optimistic UI?** Updating the UI before the server confirms, with rollback on failure; improves perceived speed.
- **Where should form state live?** Local to the form (React Hook Form, `useState`, form actions); server only needs the submitted payload; validate with the same schema on the client and server.
- **Where should URL state live?** Search/filters/sort/pagination/tab; shareable, back-button friendly.
- **What is state colocation?** Keep state near where it is used; lift only when siblings need it.

---

## 4. APIs: REST, GraphQL, middleware, Axios

### 4.1 REST

- Resources and verbs: GET (safe), POST (create), PUT (replace), PATCH (partial), DELETE.
- Status codes: 200/201/204, 301/304, 400/401/403/404/409/422/429, 500/502/503.
- Idempotency: GET/PUT/DELETE should be idempotent; use idempotency keys for POST/payments.
- Pagination: offset/limit or cursor; return next cursor; stable sort.
- Filtering/sorting: query params; validate.
- Caching: ETag/If-None-Match, Cache-Control; conditional GETs.
- Versioning: URL version or header; deprecation policy.
- Errors: consistent shape (`{ error: { code, message, details } }`); don't leak stack traces.
- Security: auth on every endpoint, rate limiting, input validation, output encoding, CORS allowlist.
- BFF: aggregate multiple services, shape data for the UI, handle auth/cookies, cache, rate limit. Avoid exposing internal APIs directly.

### 4.2 GraphQL

- Schema/types; queries, mutations, subscriptions; fragments; variables.
- Resolvers; avoid N+1 with DataLoader/batching; pagination (cursor/connection).
- Client caching: normalized cache; `fetchPolicy`; cache updates after mutations; fragments.
- Query complexity/depth limits, rate limiting, persisted queries; introspection disabled in production if appropriate.
- Errors: GraphQL errors array; partial data; handle field-level errors.
- Federation: multiple subgraphs, gateway; schema ownership; versioning.
- When to use: many entities, client-specified data, multiple clients; cost: complexity, caching, N+1, learning curve.
- When REST is better: simple resources, heavy HTTP caching, file uploads/downloads, streams.

### 4.3 Axios / middleware

```ts
import axios from 'axios';

export const api = axios.create({
  baseURL: '/api',
  timeout: 10000,
  withCredentials: true,
  headers: { 'Content-Type': 'application/json' },
});

// Request interceptor: correlation ID, auth refresh coordination
api.interceptors.request.use((config) => {
  config.headers['X-Correlation-ID'] = crypto.randomUUID();
  return config;
});

// Response interceptor: unwrap data, normalise errors, retry once on 401 after refresh
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const original = error.config;
    if (error.response?.status === 401 && !original._retry) {
      original._retry = true;
      await refreshSession(); // single-flight refresh
      return api(original);
    }
    return Promise.reject(normalizeApiError(error));
  },
);

export async function getProducts(signal?: AbortSignal) {
  const { data } = await api.get<Product[]>('/products', { signal });
  return data;
}
```

- **Interceptors:** cross-cutting concerns (auth, correlation IDs, logging, error normalisation). Keep them small; beware of infinite loops and retries on 401.
- **Cancellation:** `AbortController`/`AbortSignal`; cancel on unmount/navigation or when a new request supersedes an old one.
- **Retries:** only for idempotent/transient failures (network, 5xx, 429); exponential backoff + jitter; respect `Retry-After`; max attempts; don't retry 400/401/403/404.
- **Timeouts:** set them; don't let requests hang.
- **Auth refresh:** single-flight refresh; queue pending requests; avoid stampede; on refresh failure, logout/redirect.
- **Middleware in Node/BFF:** logging, auth, rate limiting, error handling, request ID, body parsing, CORS, security headers.
- **Caching:** HTTP cache headers, CDN, query cache, in-memory cache with TTL/LRU; avoid caching user-specific data across users.
- **Error normalisation:** consistent error object for UI; map status codes to messages; don't expose internals.

### 4.4 API rapid-fire

- **REST vs GraphQL:** REST is resource/HTTP-cache friendly; GraphQL lets the client ask for exactly what it needs and aggregate, at the cost of complexity and caching/N+1.
- **PUT vs PATCH:** PUT replaces the resource; PATCH partially updates.
- **Idempotent:** repeated calls have the same effect; GET/PUT/DELETE; POST is not, unless idempotency key.
- **403 vs 401:** 401 unauthenticated; 403 authenticated but not authorised.
- **CORS preflight:** `OPTIONS` request for non-simple methods/headers; server must allow method/headers/origin.
- **Axios interceptor use:** auth token/refresh, correlation ID, error normalisation, logging; keep idempotent and avoid loops.
- **AbortController:** cancels fetch/Axios requests; prevents race conditions and wasted work.
- **Retry strategy:** exponential backoff + jitter, max attempts, only for transient/idempotent failures, respect Retry-After.
- **BFF:** backend-for-frontend; tailored API for a UI; reduces chatter; adds a hop; good place for auth/caching/aggregation.
- **GraphQL N+1:** one resolver per item causing N queries; use DataLoader/batching or query planning.
- **API versioning:** URL/header; deprecate with notice; support old clients; contract tests.

---

## 5. Agile, Scrum, Kanban, JIRA/Confluence

### 5.1 Scrum

- **Roles:** Product Owner (value/backlog), Scrum Master (process/coaching), Developers (delivery).
- **Artifacts:** Product Backlog, Sprint Backlog, Increment; Definition of Done.
- **Events:** Sprint Planning, Daily Scrum, Sprint Review, Sprint Retrospective; Sprint (usually 2 weeks).
- **Stories:** user story format "As a… I want… so that…"; INVEST criteria; acceptance criteria.
- **Estimation:** story points/relative sizing; planning poker; velocity is a forecast, not a target.
- **Definition of Ready/Done:** includes tests, accessibility, performance, security, observability, documentation, deployment.
- **Sprint review:** demo working increment; stakeholder feedback.
- **Retro:** inspect process; action items with owners.

### 5.2 Kanban

- Visualise work; limit WIP; manage flow; measure cycle time/lead time/throughput; continuous delivery; pull system.
- Policies explicit; classes of service; blockers; flow efficiency.
- Good for operations/support/platform teams and continuous delivery; Scrum is cadence-based.

### 5.3 JIRA/Confluence concepts

- **Epic:** large body of work, multiple stories.
- **Story:** user-visible increment; **Task:** technical work; **Sub-task:** breakdown.
- **Acceptance criteria:** testable conditions; Given/When/Then for scenarios.
- **Definition of Done:** team-wide quality bar (tested, reviewed, accessible, documented, deployed).
- **Bug vs task:** bug is a defect vs expected behaviour; include repro steps, severity, impact.
- **Confluence:** living docs, RFCs, runbooks, decision records, meeting notes.
- **Workflow:** backlog → ready → in progress → review → QA → done; WIP limits; blocked flag.
- **Linking:** story ↔ PR ↔ design ↔ test plan ↔ release; traceability.

### 5.4 Writing good stories and acceptance criteria

```
Story: As a guest, I want to filter product results by dietary preference so that I can find suitable products faster.

Acceptance criteria:
- Given the Results page, when I select "Vegetarian", then only matching products are shown and the URL reflects the filter.
- Given a filter is applied, when I refresh the page, then the filter and results are restored from the URL.
- Given no products match, then an empty state with a clear message and a "clear filters" action is shown.
- Given a screen reader is active, then filter changes are announced via a polite live region.
- Performance: LCP p75 for the results page remains ≤2.5s; INP ≤200ms.
```

**INVEST:** Independent, Negotiable, Valuable, Estimable, Small, Testable.

### 5.5 Agile rapid-fire

- **Scrum vs Kanban:** cadence/roles/artifacts vs continuous flow/WIP limits; both are agile.
- **Sprint goal:** the single objective for the sprint; helps prioritise.
- **Velocity:** amount of work completed per sprint; use for forecasting, not performance review.
- **Story points vs hours:** relative complexity/effort/uncertainty; not time.
- **Definition of Done:** shared quality bar; include accessibility, tests, performance, security, docs.
- **Acceptance criteria vs DoD:** per-story conditions vs team-wide quality bar.
- **Retrospective:** inspect and adapt; action items.
- **Blocked work:** flag early; escalate; swarm; unblock.
- **Tech debt:** make it visible in backlog; quantify impact; reserve capacity; link to business risk.
- **Estimation uncertainty:** spike, split, refine; use ranges; don't pretend certainty.

---

# 06 — System Design and Coding Exercises

---

**Previous:** [04 — Performance, Accessibility, Security, SEO and CSS](04%20—%20Performance,%20Accessibility,%20Security,%20SEO%20and%20CSS.md) · **Next:** [06 — System Design and Coding Exercises](06%20—%20System%20Design%20and%20Coding%20Exercises.md) · [Index](../../Tesco-Interview-Prep.md)
