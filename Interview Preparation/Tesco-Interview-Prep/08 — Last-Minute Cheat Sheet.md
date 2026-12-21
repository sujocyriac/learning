# 08 — Last-Minute Cheat Sheet

> [← Back to index](../../Tesco-Interview-Prep.md)

Use this on 29–30 December. If you can explain each line in a sentence, you're ready.

---

## 1. Numbers to remember

| Metric | Good | Needs improvement | Poor |
|---|---|---|---|
| **LCP** | ≤ 2.5 s | ≤ 4.0 s | > 4.0 s |
| **INP** | ≤ 200 ms | ≤ 500 ms | > 500 ms |
| **CLS** | ≤ 0.1 | ≤ 0.25 | > 0.25 |
| **TTFB** | ≤ 0.8 s | — | — |
| **FCP** | ≤ 1.8 s | — | — |

- Measured at **p75** of page loads, mobile and desktop.
- **Lighthouse** is lab; **RUM/CrUX** is field. Optimise field, diagnose lab.
- **WCAG AA contrast:** 4.5:1 normal text; 3:1 large text (18pt/14pt bold) and UI components.
- **WCAG 2.2 target size:** 24×24 CSS px minimum; 44×44 recommended.
- **Touch targets:** 44px is a safe design target.
- **Breakpoints:** mobile 320–639, tablet 640–1023, desktop 1024–1439, wide 1440+ (align to Tesco's design system).
- **Test coverage:** 90% branches/functions/lines/statements — a floor, not a goal.
- **Test pyramid:** ~60% unit, ~30% integration, ~10% E2E (varies).
- **HTTP cache:** hashed assets `Cache-Control: public, max-age=31536000, immutable`; HTML short TTL/`no-cache`; personalized `private`.
- **Semver:** MAJOR breaking, MINOR feature, PATCH fix.
- **Status codes:** 200 OK, 201 Created, 204 No Content, 301/304, 400/401/403/404/409/422/429, 500/502/503.
- **CSP:** nonce + `strict-dynamic`; no `unsafe-inline`/`unsafe-eval`; `object-src 'none'`; `base-uri 'self'`; `frame-ancestors 'none'`.
- **OAuth:** Authorization Code + PKCE; OIDC for identity.

---

## 2. Top one-liners

**React 19 / RSC**

1. **React 19 headline:** Actions, `useActionState`, `useFormStatus`, `useOptimistic`, `use`, RSC stable, Server Actions, ref as prop, Context as provider, document metadata, resource preloading, better hydration errors.
2. **RSC:** components rendered only on the server; zero client JS; can be async; no state/effects/browser APIs; output is a serialized RSC/Flight payload; needs a framework/bundler.
3. **RSC vs SSR:** SSR sends HTML and hydrates components that still ship JS; RSC sends a server-only component tree and ships no JS for those components. They complement each other.
4. **`"use client"`:** marks the boundary; the module and its imports become client code. Server can import client; client cannot import server directly, but can receive server-rendered `children` as props.
5. **RSC props:** serializable only; functions not allowed except Server Actions; never pass secrets.
6. **`use`:** reads a promise or context; can be conditional; suspends; needs Suspense and an error boundary; promise must be stable.
7. **`useActionState`:** `[state, formAction, isPending]`; action gets previous state + `FormData`.
8. **`useFormStatus`:** reads parent form status (`pending`, `data`, `method`, `action`); must be inside the form.
9. **`useOptimistic`:** temporary optimistic state during an action; rolls back on failure.
10. **Ref as prop:** no `forwardRef` needed; ref callback can return cleanup.
11. **Context:** `<Context value>`; still re-renders all consumers when value changes; split contexts, memoise, use selectors for high-frequency state.
12. **Hooks rules:** top level only, React functions only, same order every render.
13. **`useEffect` vs `useLayoutEffect`:** after paint vs before paint; layout effect for DOM measurement; both need cleanup.
14. **Stale closure:** closure captures old render values; use functional updates, correct deps, or a ref.
15. **Keys:** stable identity; index keys break on reorder/state; don't use random keys.
16. **Error boundary:** catches render/lifecycle errors, not event handlers/async/SSR; use per-route/per-remote boundaries.
17. **Suspense:** fallback while lazy/`use`/RSC streams; use transitions for non-urgent updates.
18. **Controlled vs uncontrolled:** React state vs DOM state; controlled for validation/derived UI; uncontrolled simpler for large forms.
19. **Context vs Redux/Zustand:** context is dependency injection; a store has selectors and fine-grained subscriptions.
20. **Memoisation:** measure first; `useMemo` for values, `useCallback` for functions, `memo` for components; not free.
21. **Reconciliation:** render phase is pure and interruptible; commit phase mutates DOM; Fiber enables concurrency.
22. **Hydration mismatch:** server and first client render differ; fix `window`/`Date`/random/HTML nesting; don't suppress casually.
23. **React Compiler:** build-time auto-memoisation; opt-in; still follows Rules of React; not a substitute for architecture.
24. **React 19 upgrade:** remove legacy APIs, `forwardRef` optional, `propTypes`/`defaultProps` removed for function components, fix ref cleanup and tests.

**JavaScript / TypeScript**

25. **Event loop:** sync → microtasks (promises) → macrotasks (timers/I/O) → render.
26. **Closure:** function + lexical environment; per-render closures explain stale props/state.
27. **`this`:** depends on call site; arrow captures lexical `this`; `bind`/`call`/`apply` explicit.
28. **`==` vs `===`:** coercion vs strict; use `===`, except `x == null`.
29. **Promises:** `all` (reject fast), `allSettled`, `race`, `any`; no cancellation — use `AbortController`.
30. **Debounce vs throttle:** wait for pause vs at most once per interval.
31. **`structuredClone`:** built-in deep clone for structured data; fails on functions/DOM; JSON clone loses types.
32. **Map vs object:** any key type, insertion order, better for frequent add/delete; WeakMap for object metadata.
33. **ESM vs CJS:** static/live bindings/tree-shakeable vs dynamic/synchronous; dynamic `import()` for code splitting.
34. **TS `unknown` vs `any`:** `unknown` requires narrowing; `any` disables checking.
35. **Discriminated union:** tag field narrows; `never` for exhaustiveness.
36. **`satisfies`:** validates a value without widening its literal types; `as const` preserves literals/readonly.
37. **Utility types:** `Partial`, `Required`, `Readonly`, `Pick`, `Omit`, `Record`, `Exclude`, `Extract`, `NonNullable`, `ReturnType`, `Parameters`, `Awaited`, `ComponentProps`.
38. **TS is erased:** validate API/form/storage data at runtime with Zod/Valibot or guards.

**Micro frontends**

39. **MFE:** independently developed/deployed domain slices composed into one UX; benefits autonomy; costs runtime complexity, version skew, performance.
40. **Module Federation:** host loads `remoteEntry.js`, imports exposed modules, shares singletons (React, React DOM, design system).
41. **React singleton:** two Reacts break hooks/context; verify with CI/bundle analysis.
42. **Version skew:** semver ranges, `requiredVersion`, compatibility matrix, N-1 support, canary, rollback.
43. **Failure isolation:** per-remote Error Boundary + Suspense + timeout + fallback + telemetry + flag.
44. **CSS isolation:** CSS Modules, layers, prefixes, scoped root; Shadow DOM only when justified.
45. **Routing:** shell owns top-level router; remotes expose routes; deep links/SSR must work; coordinate 404/redirects/scroll/focus.
46. **Cross-MFE state:** URL, props, typed events, minimal shared store, BFF; avoid shared global store for domain internals.
47. **Auth:** shell/BFF owns auth; HttpOnly/Secure/SameSite cookies; no tokens in props/localStorage; CSP/CORS.
48. **RSC + MFE:** not trivial; needs server runtime/composition; use server composition/multi-zones for RSC, client Federation for interactive remotes.
49. **MFE SEO:** server-render SEO content; avoid iframes for indexable content; shell coordinates metadata.
50. **When not MFE:** small team/app, no independent deploy need; modular monolith is simpler.

**Performance / caching**

51. **LCP fixes:** TTFB/CDN, preload LCP image with `fetchpriority=high`, modern responsive images, no lazy-load hero, critical CSS, reduce JS, fonts.
52. **INP fixes:** break long tasks, reduce hydration/JS, code split, defer third parties, transitions, virtualise lists, web workers.
53. **CLS fixes:** dimensions/aspect-ratio, reserve space, font metrics, transform animations, no late content injection.
54. **Lighthouse 95+:** lab score; TBT/LCP/CLS dominate; fix unused JS, images, render-blocking resources, caching; enforce budgets in CI.
55. **Baseline:** define p75 metrics/segments → RUM + lab → budgets → dashboards/alerts → diagnose → fix → canary → update baseline.
56. **Caching layers:** browser HTTP, CDN/edge, service worker, server/RSC cache, React Query, memoisation, GraphQL cache.
57. **Invalidation:** versioned assets and tags; short TTL + stale-while-revalidate; purge; never cache personalized HTML publicly.
58. **Cache stampede:** TTL jitter, request coalescing/single-flight, stale-while-revalidate.
59. **Autocannon:** HTTP load benchmark (req/s, latency, throughput, errors). **SlapperX:** load/performance testing category; script scenario, measure p50/p95/error rate vs baseline.
60. **Streaming SSR:** flush shell early, stream Suspense boundaries; better TTFB/FCP/LCP; needs server runtime/error handling.

**Accessibility / CSS / security / SEO**

61. **POUR:** Perceivable, Operable, Understandable, Robust.
62. **Native HTML first:** button/a/label/nav/main; ARIA only when needed — "no ARIA is better than bad ARIA".
63. **Keyboard:** Tab order, Enter/Space, Escape, arrows; no traps; visible focus; skip link; restore focus.
64. **Modal:** native `<dialog>` with `showModal()` handles focus trap/Escape/restoration in modern browsers; label it; test AT.
65. **Live regions:** `aria-live="polite"` for status, `role="alert"` for errors; don't over-announce.
66. **A11y testing:** automated catches ~30–50%; manual keyboard, NVDA/VoiceOver, zoom 200/400%, contrast, reduced motion.
67. **Flexbox vs Grid:** 1D vs 2D; gap; `repeat(auto-fit, minmax(...))`; container queries for components; `clamp()` for fluid type.
68. **WCAG 2.2 additions:** focus not obscured, target size 24px, dragging alternative, consistent help, redundant entry, accessible authentication.
69. **XSS:** React escapes text; danger is `dangerouslySetInnerHTML`/innerHTML/`eval`/javascript URLs; sanitize, CSP, Trusted Types.
70. **CSRF:** tokens, SameSite cookies, origin checks, no state-changing GETs.
71. **Auth tokens:** HttpOnly/Secure/SameSite cookies + BFF; avoid localStorage; short-lived; refresh rotation.
72. **CSP:** nonce + `strict-dynamic`; report-only first; `object-src 'none'`; `frame-ancestors 'none'`; monitor reports.
73. **SEO:** SSR/SSG/RSC indexable HTML, metadata, canonical, sitemap, JSON-LD, hreflang, CWV, test with Search Console.
74. **MFE SEO:** server-render critical content, avoid iframes, coordinate metadata/canonical, ensure remote failure doesn't remove primary content.

**Testing / tooling / state / APIs / Agile**

75. **RTL:** query by role/label; `userEvent`; `findBy` for async; tests behaviour, not implementation.
76. **Playwright:** critical journeys, role locators, auto-wait, auth fixtures, traces, cross-browser, a11y checks.
77. **Coverage:** statements/branches/functions/lines; enforce thresholds; coverage ≠ quality.
78. **Visual regression:** Percy/Chromatic at four viewports/themes/states; stabilise fonts/data; review diffs.
79. **Webpack:** entry/output, loaders, plugins, splitChunks, tree shaking, ModuleFederationPlugin, source maps.
80. **ESLint:** typescript-eslint, react-hooks, jsx-a11y; flat config; Prettier for formatting.
81. **CI:** install → lint → typecheck → unit/integration → build → bundle budget → Lighthouse → E2E → visual → deploy; cache; required checks.
82. **Git:** trunk-based short branches, rebase vs merge, squash, small PRs, revert/bisect, protected main.
83. **State:** local state → URL → server state (TanStack Query/RTK Query/RSC) → global client state (Zustand/Redux Toolkit) → context for low-frequency.
84. **Zustand:** selectors, slices, persist/devtools; minimal boilerplate; not a server-state cache.
85. **Redux Toolkit:** createSlice/Immer, RTK Query, selectors/Reselect, DevTools; scalable, more boilerplate.
86. **REST vs GraphQL:** resources/HTTP caching vs client-specified data/aggregation; GraphQL has N+1/caching complexity.
87. **Axios interceptors:** auth refresh (single-flight), correlation ID, error normalisation; avoid loops; use AbortController.
88. **Retries:** exponential backoff + jitter, max attempts, only transient/idempotent, respect `Retry-After`.
89. **Agile:** Scrum cadence/roles/artifacts vs Kanban flow/WIP limits; stories INVEST; acceptance criteria Given/When/Then; DoD.
90. **JIRA:** epic → story/task → sub-task; acceptance criteria; bug severity; link PR/design/test; Confluence for RFCs/runbooks.

**Agentic AI**

91. **Workflow:** spec → context (`AGENTS.md`) → plan → small diffs → tests/lint/types → review → CI → measure.
92. **Good agent tasks:** scaffolding, codemods, tests, docs, type fixes, Storybook stories, migrations.
93. **Keep human:** architecture, ambiguous requirements, auth/payment/security, final review, customer data/secrets.
94. **Guardrails:** enterprise tools, no secrets/customer data, permission prompts, sandbox, license/security scans, human accountability.
95. **Measure:** cycle time, review rework, defects, coverage, Lighthouse, bundle size — not lines of code.
96. **Prompt injection:** treat retrieved content as untrusted; limit tools; approvals; sandbox.
97. **Skills/agents:** reusable instructions and specialized roles; standardise and share in the team.
98. **50% framing:** well-specified, repetitive tasks see large gains; ambiguous design work less; measure honestly.

---

## 3. Answer templates

**Trade-off answer**

> "There are two main options: A and B. A gives us X but costs Y; B gives us Z but costs W. Given our constraints — [scale, teams, SEO, performance, deadline] — I'd choose A because… I'd mitigate Y by… I'd measure success by…"

**Unknown answer**

> "I haven't used that in production. My mental model is… I'd verify it by reading the docs, building a small spike, and checking [metrics/tests]. The risk I'd watch is…"

**Behavioural answer**

> "Situation… Task… I did A, B, C… Result: [number]. What I learned / would change:…"

**System design answer**

> "Let me clarify requirements first… I'd estimate scale… Here's the high-level architecture… The hard part is… I'd handle failure by… Trade-offs are… Rollout would be…"

**AI answer**

> "I use a spec-first workflow. I write acceptance criteria and constraints, give repo context, ask for a plan, implement in small diffs, run lint/types/tests/a11y/visual, and review every change. I keep architecture, security and final accountability human. I measure cycle time and quality."

---

## 4. Final 24 hours

- [ ] Read this cheat sheet and your two project one-pagers only.
- [ ] Say your 60-second intro, two project stories and three STAR stories aloud.
- [ ] Review the architecture diagram of your last MFE/React project; be able to draw it in 2 minutes.
- [ ] Prepare 3 questions for each interviewer (see [00 — Start Here](00%20—%20Start%20Here.md)).
- [ ] Check camera/mic/internet/backup hotspot; quiet room; water; notepad.
- [ ] Confirm time/timezone/link; join 5 minutes early.
- [ ] Sleep. Do not cram a new topic the night before.

**During the interview:** clarify, think aloud, state assumptions, name trade-offs, use numbers, be honest, and close the loop. You are being assessed as a senior engineer — how you reason matters more than remembering a definition.

---

**Previous:** [07 — Agentic AI, Behavioural and Leadership](07%20—%20Agentic%20AI,%20Behavioural%20and%20Leadership.md) · [Index](../../Tesco-Interview-Prep.md)
