# 03 — Micro Frontends and Large-Scale UI Systems

> [← Back to index](../../Tesco-Interview-Prep.md)

Tesco explicitly asks for **4 years of Micro Front Ends using React**, large-scale UI systems, SSR + CSR, design-system alignment and 4 viewports. This section gives you the architecture vocabulary and the failure stories senior interviewers look for.

---

## 1. What is a micro frontend?

A micro frontend splits a web application into **independently developed, tested, deployed and owned vertical slices**, each owned by a team and composed into one user experience. The boundary should follow **business domains** (search, product, basket, checkout, account, recommendations), not technical layers (header service, button service).

**Benefits**

- Team autonomy and independent release cadence.
- Smaller, domain-focused codebases.
- Incremental migration from a legacy monolith.
- Failure isolation if one remote is down.
- Different domains can choose different rendering strategies (SSR, CSR, RSC) if the composition layer supports it.

**Costs (say these before the interviewer asks)**

- Runtime composition adds complexity: shared dependencies, version skew, bundle duplication.
- Cross-MFE state, routing, auth and analytics need explicit contracts.
- CSS and design-system consistency can drift.
- Testing and debugging span multiple deployments.
- Performance can suffer if remotes duplicate dependencies or load too much JS.
- Local development is harder.
- Not worth it for a small team or a simple app. A **modular monolith** is often the right first step.

**Senior framing:** "MFE is an organisational and architectural choice. I'd adopt it when team autonomy and independent deployment are the bottleneck, and I'd start with a shell and one or two domain remotes, not a big-bang split."

---

## 2. Integration approaches

| Approach | How it works | Strengths | Weaknesses | When to use |
|---|---|---|---|---|
| **Module Federation** (Webpack 5, Vite plugin, Rspack) | Host loads `remoteEntry.js` at runtime and imports exposed modules; shared dependencies negotiated | Runtime composition, independent deploys, shared deps, good React fit | Webpack/build coupling, version skew, shared singleton pitfalls, SSR complexity | Client-side MFEs, platform migration, shared design system |
| **Single-spa** | Lifecycle-based orchestration of multiple frameworks | Framework-agnostic, mature | Routing/lifecycle complexity, smaller ecosystem | Polyglot MFEs, incremental migration |
| **Iframes** | Each MFE is an independent document embedded in the page | Strong isolation (JS/CSS/security), independent deployment | Poor UX/SEO, sizing/scroll/focus issues, slow, communication overhead | Payments, highly untrusted third-party content, legacy isolation |
| **Web Components** | Custom elements with Shadow DOM | Framework-agnostic, style isolation | Shadow DOM styling/accessibility/event complexity, SSR/hydration support uneven | Cross-framework widgets, design-system elements |
| **Server-side composition / ESI / edge includes** | Server or CDN stitches HTML fragments | Fast first paint, SEO, no client JS for composition | Shared layout coupling, caching complexity, harder interactivity | Content-heavy pages, SSR-first architectures |
| **Multi-zones / reverse proxy** | Separate apps behind one domain/path, composed by proxy | Independent deploy, SSR, simple mental model | Full-page navigation gaps, shared header/footer duplication, routing coordination | Next.js multi-zone apps, incremental migration |
| **Build-time packages** | Shared npm packages composed at build | Simple, type-safe, no runtime loader | No independent deploy of the composition; whole app rebuilds | Design systems, shared libraries, small teams |

**Likely question:** *"How would you choose?"* Answer with constraints: team topology, release cadence, SEO, performance, security, framework diversity, SSR/RSC needs, and the cost of coordination. For a React-first Tesco platform with a design system and independent domain teams, **Module Federation for client-side remotes + an SSR shell** is a plausible baseline; if SEO and RSC dominate, **server composition/multi-zones** may be better.

---

## 3. Module Federation in practice

### 3.1 Minimal Webpack 5 setup

**Shell / host**

```js
// webpack.config.js (shell)
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  output: { publicPath: 'auto', uniqueName: 'tesco_shell' },
  plugins: [
    new ModuleFederationPlugin({
      name: 'shell',
      remotes: {
        products: 'products@https://cdn.tesco.example/products/remoteEntry.js',
        basket: 'basket@https://cdn.tesco.example/basket/remoteEntry.js',
      },
      shared: {
        react: { singleton: true, requiredVersion: '^19.0.0' },
        'react-dom': { singleton: true, requiredVersion: '^19.0.0' },
        '@tesco/design-system': { singleton: true, requiredVersion: '^3.0.0' },
      },
    }),
  ],
};
```

**Remote**

```js
// webpack.config.js (products remote)
const { ModuleFederationPlugin } = require('webpack').container;

module.exports = {
  output: { publicPath: 'auto', uniqueName: 'tesco_products' },
  plugins: [
    new ModuleFederationPlugin({
      name: 'products',
      filename: 'remoteEntry.js',
      exposes: {
        './ProductGrid': './src/ProductGrid.tsx',
        './routes': './src/routes.tsx',
      },
      shared: {
        react: { singleton: true, requiredVersion: '^19.0.0' },
        'react-dom': { singleton: true, requiredVersion: '^19.0.0' },
        '@tesco/design-system': { singleton: true, requiredVersion: '^3.0.0' },
      },
    }),
  ],
};
```

- The host imports a remote module with `import('products/ProductGrid')`; wrap it in `React.lazy` + `Suspense` or a dynamic import.
- `remoteEntry.js` is the manifest/loader; cache it carefully (short TTL or versioned URL), because it points to the current remote build.
- `singleton: true` ensures one React instance; **two Reacts in one page break hooks and context**. Share `react` and `react-dom`; also pay attention to `react/jsx-runtime` and `react-dom/client` if your setup requires them.
- Use `requiredVersion` and a compatible semver range. With `strictVersion: true`, a mismatch becomes a hard error; without it, you may silently fall back. Decide deliberately.
- Vite uses `@module-federation/vite` (or a similar plugin) with a similar `name`, `filename`, `exposes`, `shared`, `remotes` config. The concepts are the same.
- Module Federation 2.0 adds runtime plugins, manifests, type generation and devtools; mention if relevant, but don't claim you've used features you haven't.

### 3.2 Runtime flow

1. Shell loads its own bundle.
2. Shell's federation runtime reads the remote entry for `products`.
3. It fetches the remote chunk(s) needed for the exposed module.
4. Shared dependencies are resolved against the host's shared scope; React is reused.
5. The remote component mounts inside the shell, ideally inside an Error Boundary and Suspense boundary.
6. The remote can be deployed independently; the host picks it up on the next load (or via a versioned manifest).

### 3.3 Failure isolation

A remote can fail in many ways: network, bad deploy, version mismatch, render error, hydration error, CSS leak, route conflict, auth mismatch.

- Wrap every remote in an **Error Boundary** with a useful fallback and telemetry.
- Wrap loading in **Suspense** with a skeleton (avoid layout shift).
- Add a **timeout** for remote loading; if the remote doesn't load, show a fallback and retry.
- **Version the manifest**; don't break the contract for in-flight hosts. Support N-1 for at least one release.
- **Health checks and canary releases**; a bad remote should be rolled back quickly.
- **Feature flags** to disable a remote or switch to a fallback.
- **Contract tests** between shell and remote: props, events, route paths, design tokens.
- **Observability**: tag errors with the remote name/version; collect RUM for each remote; add correlation IDs.

### 3.4 CSS isolation

Options:

- **CSS Modules** for component-scoped class names (good default).
- **Design-system tokens** and components; avoid ad-hoc colours/spacing.
- **CSS Layers (`@layer`)** to control cascade order (reset, tokens, base, components, utilities).
- **Prefixes** for Tailwind/utility CSS; configure a prefix per remote.
- **Scoped selectors** with a root class/data attribute per remote.
- **Shadow DOM** for strong isolation, but beware: global design tokens need CSS custom properties inheritance; events retarget; focus/aria and SSR complexity; testing tools may need adaptation. Use only when isolation justifies the cost.
- **No global resets** in remotes; the shell owns the reset and base styles.
- **Avoid global element selectors** (`button { ... }`, `* { ... }`).
- **Version tokens**; visual regression tests catch leaks.

### 3.5 Routing

- The **shell owns the top-level router** and the URL contract.
- Remotes expose **route modules or page components**, not their own routers. If a remote must own a router, make it a nested router with a clear base path and avoid duplicate history listeners.
- Coordinate 404s, redirects, query params, scroll restoration and focus management.
- Use route-level code splitting and prefetching for remotes likely to be visited next.
- Deep links must work on first load (SSR/proxy must route to the shell and hydrate the right remote).
- Multi-zone alternative: each app owns its path prefix behind the proxy; shared navigation must use full page loads or a shared client router.

### 3.6 Cross-MFE state and communication

**Principles:** keep cross-MFE state minimal; prefer URL, props and events over a shared global store; version contracts.

Options:

1. **URL / query params** — shareable, back-button friendly; good for filters, search, selected tab.
2. **Props from shell** — shell owns the contract; typed; explicit.
3. **Custom events / event bus** — `window.dispatchEvent(new CustomEvent('basket:add', { detail }))` or a typed pub/sub. Use for loose coupling (basket count, notifications). Include event version and validate payload.
4. **Shared store (Zustand/Redux Toolkit)** — only for truly global, low-churn state (auth user, basket summary, feature flags). Namespace slices; avoid coupling to remote internals; expose selectors/actions; be careful with duplicated store instances and React context.
5. **BFF/shared API** — server is the source of truth; each remote reads/writes via APIs and invalidates caches. Best for consistent data.

**Anti-pattern:** a shared Redux store where every remote writes into every other remote's state. It recreates the monolith's coupling at runtime.

**Example typed event contract**

```ts
// shared/contracts/basket.ts
export type BasketAddEvent = { type: 'basket:add'; version: 1; productId: string; quantity: number };
export type BasketEvent = BasketAddEvent;

export function onBasketEvent(handler: (event: BasketEvent) => void) {
  const listener = (e: Event) => handler((e as CustomEvent<BasketEvent>).detail);
  window.addEventListener('tesco:basket', listener);
  return () => window.removeEventListener('tesco:basket', listener);
}

export function emitBasketEvent(event: BasketEvent) {
  window.dispatchEvent(new CustomEvent('tesco:basket', { detail: event }));
}
```

Validate the event payload at the boundary; events cross trust boundaries between separately deployed code.

### 3.7 Auth and security across MFEs

- **Shell owns authentication** (OIDC/OAuth 2.0 Authorization Code + PKCE with the BFF). It exposes the signed-in user and auth state to remotes via a minimal context/props, not raw tokens.
- Prefer **HttpOnly, Secure, SameSite cookies** and a BFF that holds the tokens. Avoid storing access tokens in `localStorage` (XSS exfiltration risk).
- If remotes call APIs, they call the same BFF/edge with cookies; CORS should allow only trusted origins.
- Do not pass secrets or tokens through props or the RSC payload.
- Each remote must be treated as untrusted code from a security standpoint: CSP, SRI where applicable, dependency scanning, least-privilege, regular audits.
- CSP for MFE: `script-src` must allow the shell and remote origins (or use nonce/hashes/strict-dynamic); `frame-ancestors`; `connect-src`; report-only first; watch for inline scripts injected by remotes.
- Consider Trusted Types to prevent DOM XSS in a shared shell.

### 3.8 SSR, CSR and RSC across MFEs

**Client-side MFE (CSR):** shell loads remotes at runtime. Simple, but initial HTML may be empty; SEO and LCP depend on shell SSR. Good for logged-in, interactive parts (basket, account) and for a shell that renders a fast skeleton.

**Server-side MFE (SSR):** each remote has a server or is composed by the shell's server. Options:
- Shell server fetches fragments/JSON/RSC payloads and composes HTML.
- Multi-zones: each app serves its own routes behind a proxy; each SSRs its page.
- Edge-side includes: CDN stitches fragments; caching per fragment; personalization tricky.
- Streaming: shell flushes the layout early; slow remotes stream into Suspense boundaries.

**RSC:** RSC remotes need a server runtime and a composition layer that understands the Flight payload. Client remotes can still be client components. Don't promise "RSC + Module Federation at runtime" without knowing the integration; discuss it as an open architectural problem and propose server composition/multi-zones or a framework-level solution.

**Hybrid pattern:**

- Shell: SSR/streaming layout, navigation, auth, design-system provider.
- Product/search: RSC or SSR for SEO and fast LCP.
- Basket/account: CSR or client components hydrated after shell; user-specific, no SEO need.
- Recommendations: streamed server component; fallback skeleton.
- Checkout/payment: isolated iframe or separate secure app for compliance.

This "rendering strategy per domain" answer is strong for a senior role.

### 3.9 Shared dependencies and version skew

- **React and React DOM must be singletons.** Check with `npm ls react` and runtime checks; a duplicated React causes "Invalid hook call" and broken context.
- Share the **design system** as a singleton or ensure CSS/tokens are versioned; duplicated design systems can bloat bundles and produce inconsistent visuals.
- Share utility libraries only when they are truly common; sharing everything creates version coupling.
- **Semver** and `requiredVersion`; test the host against multiple remote versions; publish a compatibility matrix.
- **Strict vs loose versioning:** strict catches incompatibility early but can break deploys; loose degrades gracefully but hides bugs. Choose per dependency.
- **Runtime fallback:** if a shared dependency is missing, have a fallback; log a clear error; don't let the page crash silently.
- **Bundle analysis** per remote; watch for duplicate React, date libraries, icon packs, CSS.

### 3.10 Testing an MFE

- **Unit/component tests** inside each remote (Jest + RTL).
- **Contract tests** for props/events/routes between shell and remote (Pact, schema validation, type tests).
- **Integration tests** with the shell + real remote bundles (Playwright) for critical journeys.
- **Visual regression** (Percy/Chromatic) for design-system and layout changes across the four viewports.
- **Accessibility tests** per remote and composed page; keyboard/focus across boundaries.
- **Performance tests** for the composed page, not just each remote.
- **Version matrix** in CI: latest shell with current and previous remote versions.
- **Smoke tests** after deploy; canary; synthetic monitoring.

### 3.11 Observability

- Errors tagged with `remote`, `remoteVersion`, `shellVersion`, `route`.
- RUM metrics per remote and for the composed page: LCP, INP, CLS, TTFB, JS bytes.
- Distributed tracing for BFF calls; correlation ID propagated from browser to server.
- Feature flags/experiments tied to metrics.
- Dashboards and alerts for remote load failures, version mismatches, error rate, Core Web Vitals.

### 3.12 Deployment and release

- Independent pipelines per remote; versioned artifacts; immutable CDN paths; `remoteEntry.js` pointer updated atomically.
- **Backward-compatible contracts**; support old hosts for at least one release.
- **Canary/percentage rollout**; feature flags; kill switch.
- **Rollback** a remote without redeploying the shell.
- **Change log and migration guide** for shell teams.
- **Release train** for the shared design system; avoid breaking changes in patch versions.
- **Cache headers:** immutable hashed JS/CSS; short TTL for `remoteEntry.js` or use a versioned manifest; service worker caution.

---

## 4. Design system and component libraries

Tesco asks for "Component Libraries to build applications" and "deliver Tesco Digital Design System aligned web experiences for 4 main viewports."

### 4.1 What a design system includes

- **Design tokens:** colour, typography, spacing, radius, shadow, motion, breakpoints, z-index. Exported as CSS custom properties, JS/TS objects, and platform outputs.
- **Components:** accessible, composable, themeable; variants and sizes; loading/disabled/error states; responsive behaviour.
- **Patterns:** forms, page templates, navigation, empty/error/loading states.
- **Documentation:** usage, do/don't, accessibility notes, code examples, Storybook.
- **Tooling:** build (TS, ESM/CJS, CSS), tests, visual regression, a11y checks, changelog, semver, release automation.
- **Governance:** contribution model, RFC/design review, deprecation policy, adoption metrics.

### 4.2 Likely questions

**"How do you keep four viewports consistent?"**
Define breakpoints and layout primitives in tokens; use a responsive grid and container queries; build components with fluid sizing (`clamp()`), min/max widths and logical properties; test at representative widths (e.g. 320, 768, 1024, 1440) plus zoom 200/400%; use visual regression at each viewport; avoid fixed heights and absolute positioning; make touch targets ≥44px (WCAG 2.2 minimum 24px, but 44px is a safer touch target); design content-first, not device-first.

**"How do you handle theming?"**
CSS custom properties on a root/data attribute; tokens map to semantic roles (`--color-text-primary`, not `--blue-500` in components); support light/dark/high-contrast; ensure contrast; avoid hard-coded colours; test with forced colours and `prefers-color-scheme`.

**"How do you version a design system?"**
Semver; breaking changes in major; deprecation warnings and codemods; support at least one major for a migration window; changelog; visual regression; release notes; adoption dashboard. Share tokens and components as a package; in MFE, share the design system as a singleton or ensure version compatibility.

**"How do you drive adoption?"**
Make the right thing easy: good docs, Storybook, templates, codemods, office hours, design reviews, lint rules, and metrics (percentage of pages using the system). Find champions in each team. Don't mandate without support.

**"How do you handle Figma handoff?"**
Use Figma variables/tokens mapped to code tokens; inspect spacing/typography; use Auto Layout to understand responsiveness; check component properties/variants; ask designers for interaction and accessibility annotations (focus, error, loading, empty); don't pixel-push without understanding the responsive behaviour; use visual regression to compare.

### 4.3 Component API principles

- Composition over configuration: `children`, slots, compound components (`Tabs`, `Tabs.List`, `Tabs.Panel`).
- Sensible defaults; escape hatches via `className`/`...rest` but avoid leaking implementation.
- Controlled and uncontrolled support where appropriate.
- Forward refs (`ref` as prop in React 19) and native props.
- Accessibility built in: semantic element, labels, keyboard behaviour, focus styles, ARIA only where needed.
- TypeScript types that guide usage (discriminated props, required labels for icon buttons).
- Test states and viewports, not just the happy path.

---

## 5. Model answer: "Design a Tesco product listing page as micro frontends"

Use this as a template; adapt to the interviewer's prompts.

**1. Clarify**

- Users: guests and signed-in customers; mobile-first; four viewports.
- Page: category/product listing with search, filters, sorting, product cards, add-to-basket, recommendations, pagination/infinite scroll.
- Non-functional: SEO-critical, LCP ≤2.5s on p75 mobile, INP ≤200ms, CLS ≤0.1, WCAG 2.2 AA, 95+ Lighthouse lab target, resilient to a remote failure, independently deployable domains.

**2. High-level architecture**

```
Browser
  └── CDN / Edge cache
        └── Shell (SSR/streaming, React 19, App Router or equivalent)
              ├── Header / navigation (client or server component)
              ├── Search + filters (remote: search)
              ├── Product grid (remote: products, RSC/SSR for LCP + SEO)
              ├── Add-to-basket (client island)
              ├── Recommendations (remote, streamed)
              └── Basket summary (remote: basket, CSR)
                    │
                    └── BFF (GraphQL/REST aggregation)
                          ├── Catalog service
                          ├── Search service
                          ├── Pricing/stock
                          └── Basket service
```

- **Shell** owns layout, routing, auth context, design-system provider, error boundaries, analytics, and the page-level SEO metadata.
- **Remotes** own domains and expose typed modules/routes/events. Each has its own repo, pipeline and version.
- **BFF** aggregates backend calls, handles auth, caching and rate limiting; avoids chatty browser requests and hides backend topology.
- **Design system** package provides tokens/components; shared singleton in the federation runtime; visual regression at four viewports.

**3. Rendering strategy**

- Product grid and SEO content: **RSC/SSR** and streamed; server components fetch catalog data directly; client islands for filters, add-to-basket.
- Shell: **SSR/streaming** with Suspense boundaries; shell HTML and critical CSS arrive early.
- Basket/account: **CSR/client components** after hydration; user-specific, no SEO requirement.
- Recommendations: streamed server component with skeleton; fallback if slow.
- Cache: CDN for static assets and shared fragments; per-request/server cache for catalog with tags; no personalized data at the edge without user-aware keys.

**4. State and communication**

- URL owns search query, filters, sort, page; shareable and back-button friendly.
- Shell owns auth user and basket count; remotes read via minimal context and emit typed events (`basket:add`).
- Product grid owns its local UI state; filters use URL + server data; no shared global store for domain internals.
- BFF is the source of truth; invalidate caches after basket mutations.

**5. Performance**

- LCP: server-render the first product row; preload the LCP image; responsive `srcset`; fetchpriority; no lazy-loading above the fold; CDN/TTFB budget; avoid render-blocking CSS/JS.
- INP: keep hydration small (RSC), defer third-party scripts, break long tasks, virtualize long grids if needed, use transitions for filters.
- CLS: reserve image/card dimensions, skeleton sizes match final layout, font metrics fallback, no late banners.
- JS budget per route/remote; analyze bundles; share React/design system; no duplicate libraries.
- RUM p75 + Lighthouse CI + budgets; canary; rollback.

**6. Reliability and security**

- Error boundary per remote; timeout/fallback; feature flags; remote health checks.
- Auth via shell/BFF; HttpOnly cookies; no tokens in props; CSP with nonces/strict-dynamic; `connect-src` restricted; dependency scanning; SRI for third-party.
- Contract tests and version compatibility; support N-1; canary and rollback.
- Observability: RUM per remote, error tags, tracing, dashboards.

**7. Rollout**

- Start with shell + product grid remote; keep existing page as fallback behind a flag.
- Migrate one route, compare metrics and errors, then expand.
- Design-system adoption and accessible components first.
- Run load tests (Autocannon/k6) on BFF and SSR; measure p95; capacity plan for peak (e.g. Black Friday).

**8. Trade-offs to state**

- MFE gives team autonomy and independent deploys, but adds runtime complexity and version skew.
- SSR/RSC improves LCP/SEO but increases server cost and caching complexity.
- Shared design system improves consistency but creates a release dependency.
- BFF simplifies the client but adds a hop and a new failure point.
- If the team is small and the page is not SEO-critical, a modular monolith with SSR may be simpler.

---

## 6. MFE rapid-fire

**Q: What is Module Federation?**
A Webpack 5 (and Vite/Rspack via plugins) feature that lets a host application load exposed modules from independently deployed remotes at runtime, with shared dependency negotiation. It enables runtime micro frontends without rebuilding the host for each remote change.

**Q: What is a remote entry?**
A small manifest/loader file (`remoteEntry.js`) that tells the host which modules a remote exposes and how to load them. It must be discoverable at runtime and cached carefully.

**Q: Why is a shared singleton React important?**
Hooks, context and the reconciler rely on one React instance. Two copies break hooks ("Invalid hook call"), context, and state. Share `react` and `react-dom` as singletons and verify in CI.

**Q: What is version skew?**
Host and remotes disagree on the version of a shared dependency or contract. Handle with semver ranges, compatibility matrices, contract tests, N-1 support, canary and rollback. Don't assume every remote is always on the latest.

**Q: How do you isolate CSS?**
CSS Modules, prefixes, layers, scoped root attributes; Shadow DOM only when strong isolation is worth the cost. Shell owns reset and tokens; remotes don't inject global resets.

**Q: How do remotes communicate?**
URL, typed props, custom events/pub-sub, minimal shared store, or the BFF. Keep contracts versioned and validate payloads. Avoid shared global state that couples domains.

**Q: How do you handle routing?**
Shell owns top-level routing; remotes expose routes/pages; avoid multiple routers; ensure deep links and SSR work; coordinate 404s, redirects, scroll and focus.

**Q: What happens if a remote is down?**
Error boundary + Suspense + timeout + fallback + telemetry + feature flag/kill switch. The page should degrade, not blank.

**Q: How do you test MFEs?**
Unit tests per remote, contract tests, integration/E2E with real bundles, visual regression at 4 viewports, accessibility tests, performance tests, version matrix.

**Q: Can you use RSC inside a Module Federation remote?**
Not trivially. RSC needs a server runtime and a composition layer that understands the Flight payload. You can use server composition/multi-zones for RSC pages and client Federation for interactive remotes; be honest about the integration work and test it.

**Q: When would you not use MFEs?**
Small team, simple app, no independent deploy need, low coordination overhead; a modular monolith or a single Next.js app is simpler and faster.

**Q: How do you prevent bundle duplication?**
Shared singletons for React/design system; bundle analysis per remote and composed page; avoid sharing everything; dedupe common libraries; set budgets; check `npm ls` and runtime module graph.

**Q: How do you handle auth in MFEs?**
Shell owns auth; BFF/session cookies; minimal user context; no token props; each remote calls BFF with credentials; CSP and CORS; least privilege.

**Q: What about SEO for MFEs?**
Server-render the SEO-critical content in the shell/SSR or RSC; avoid client-only rendering and iframes for indexable content; coordinated metadata, canonical, sitemap; test with a crawler and view-source.

**Q: What metrics would you track for the MFE platform?**
Remote load failure rate, error rate by remote/version, p75 LCP/INP/CLS, JS bytes per route, deploy frequency/lead time, rollback rate, contract test pass rate, accessibility violations, design-system adoption.

---

# 04 — Performance, Accessibility, Security, SEO and CSS

---

**Previous:** [02 — JavaScript and TypeScript](02%20—%20JavaScript%20and%20TypeScript.md) · **Next:** [04 — Performance, Accessibility, Security, SEO and CSS](04%20—%20Performance,%20Accessibility,%20Security,%20SEO%20and%20CSS.md) · [Index](../../Tesco-Interview-Prep.md)
