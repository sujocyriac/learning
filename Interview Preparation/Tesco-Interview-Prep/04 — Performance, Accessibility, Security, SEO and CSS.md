# 04 — Performance, Accessibility, Security, SEO and CSS

> [← Back to index](../../Tesco-Interview-Prep.md)

This is where senior candidates separate themselves. The JD asks for **Core Web Vitals, 95+ Lighthouse, production performance baselines, WCAG AA, CSP, SEO, caching, four viewports and responsive layout**. Have numbers and a repeatable process.

---

## 1. Core Web Vitals

### 1.1 The three metrics

| Metric | Measures | Good (p75) | Needs improvement | Poor | Main causes |
|---|---|---|---|---|---|
| **LCP** — Largest Contentful Paint | Loading: when the largest image/text block is visible | ≤ 2.5 s | ≤ 4.0 s | > 4.0 s | Slow TTFB, render-blocking CSS/JS, slow image, lazy-loaded hero, font delay, client-rendered content |
| **INP** — Interaction to Next Paint | Responsiveness: latency of interactions across the page life | ≤ 200 ms | ≤ 500 ms | > 500 ms | Long tasks, heavy hydration, large JS bundles, expensive event handlers, third-party scripts, layout thrash |
| **CLS** — Cumulative Layout Shift | Visual stability | ≤ 0.1 | ≤ 0.25 | > 0.25 | Images/video without dimensions, ads/embeds, late banners, web fonts, dynamic content above the fold |

**Measure at p75** of page loads, segmented by mobile/desktop. Field data (RUM/CrUX) is the source of truth; lab data (Lighthouse/WebPageTest) is for diagnosis. **TTFB** (good ≤ 0.8s) and **FCP** (good ≤ 1.8s) are supporting diagnostics. **TBT** is a lab proxy for INP; **SI** (Speed Index) measures visual completeness.

### 1.2 LCP optimisation checklist

- Identify the LCP element (usually hero image, product image, or H1). Don't guess; use Lighthouse/DevTools.
- **TTFB:** CDN, edge caching, efficient SSR, avoid slow upstream calls on the critical path, stream the shell, cache catalog data, connection reuse.
- **Images:** modern formats (AVIF/WebP), responsive `srcset`/`sizes`, correct dimensions, CDN image resizing, `fetchpriority="high"` on the LCP image, `preload` if discovered late, **don't lazy-load** the LCP image (`loading="eager"`), avoid huge uncompressed images.
- **CSS:** critical CSS inline or early, defer non-critical CSS, remove unused CSS, avoid `@import` chains, use `preload` for key fonts.
- **JS:** reduce client JS with RSC, code-split, defer non-critical scripts, avoid hydration of above-the-fold content where possible, use streaming SSR.
- **Fonts:** `font-display: swap`/`optional`, preload the primary font, subset/woff2/variable fonts, `size-adjust`/fallback metrics to reduce CLS.
- **Server rendering:** render above-the-fold content on the server; avoid client-only hero; ensure the RSC/SSR payload isn't blocked by a slow data call; stream with Suspense.
- **Third parties:** defer, facade (video/chat), consent-gate, self-host where possible.

### 1.3 INP optimisation checklist

- Break up long tasks (>50ms); yield with `scheduler.yield()` where available or `setTimeout(0)`; use `startTransition` for non-urgent updates.
- Reduce hydration cost: RSC, smaller client components, fewer client-only wrappers, partial/selective hydration, lazy hydration for below-the-fold widgets.
- Code-split by route and interaction; load heavy libraries on demand (date pickers, charts, rich text).
- Avoid large synchronous computations in event handlers; move to a Web Worker.
- Debounce/throttle input; use `useDeferredValue` for slow lists; virtualise long lists.
- Trim third-party scripts and tag managers; load analytics after interaction/idle.
- Optimise event handlers: avoid repeated state updates, batch, use `requestAnimationFrame` for visual updates, avoid layout thrash (read/write separation).
- Reduce DOM size; avoid unnecessary re-renders; memoise expensive components.
- For React: use the Profiler, check `useMemo`/`memo`, context splits, selectors; React Compiler if adopted.

### 1.4 CLS optimisation checklist

- Set `width`/`height` or `aspect-ratio` on images/video; use `srcset`.
- Reserve space for ads, embeds, banners, cookie notices, dynamic recommendations; skeleton dimensions match final content.
- Don't inject content above existing content after load; use placeholders.
- Fonts: preload, `font-display`, fallback metrics, avoid late font swap jumps.
- Animations: use `transform`/`opacity`, not `top`/`left`/width/height; respect `prefers-reduced-motion`.
- Avoid layout-triggering JavaScript during load; batch reads/writes.
- Check mobile and slow networks; CLS often appears after images/fonts load.

### 1.5 Lighthouse 95+ — what it actually takes

- Lighthouse is a **lab** score with weighted audits. Performance weights are roughly: TBT, LCP, CLS dominate, with FCP/Speed Index smaller. A 95+ requires excellent lab metrics across the board — it is not just "good CWV".
- Mobile Lighthouse is stricter (CPU/network throttling). Aim for 95+ on the mobile profile for the pages you own; run desktop too.
- Run Lighthouse in CI (`lighthouse-ci`) with budgets and assertions; compare against a baseline; avoid flaky thresholds by running multiple times and using medians or budgets.
- The score can be gamed; the real target is field p75 CWV and user outcomes. Say this in the interview.
- Common score killers: unused JS, render-blocking CSS, huge images, third-party scripts, long main-thread tasks, missing image dimensions, font loading, large DOM, cache policy.

### 1.6 Establishing a production performance baseline

1. **Define the metrics and segments:** p75 LCP, INP, CLS, TTFB; mobile/desktop; key routes; logged-in vs guest; geographies.
2. **Collect field data:** `web-vitals` library → RUM endpoint/analytics; or CrUX if available. Include page type, release version, connection type, device.
3. **Collect lab data:** Lighthouse CI on PRs, WebPageTest for deep dives, bundle size, request count, JS bytes.
4. **Set budgets:** e.g. LCP p75 ≤2.5s, INP p75 ≤200ms, CLS ≤0.1, JS ≤170KB gzipped for the route, Lighthouse ≥95 on key pages.
5. **Track and alert:** dashboards by release; regression alerts; compare canary vs baseline.
6. **Diagnose:** RUM → route → release → device; lab → network waterfall, main-thread, LCP element, layout shifts.
7. **Iterate:** fix the largest contributor; verify with a canary/A-B; update the baseline.

**Tools named in the JD:** Lighthouse, Wave, Evinced, VoiceOver, NVDA (accessibility); Percy (visual); Autocannon and SlapperX (load/performance testing). Know what each is for:
- **Autocannon:** Node HTTP benchmarking tool; measures requests/sec, latency, throughput, errors. Use for BFF/API load.
- **SlapperX:** treat as a load/performance testing tool in the same category; be ready to describe scripting a scenario, measuring p50/p95 latency, throughput and error rate, and comparing to a baseline.
- **RUM/web-vitals:** field measurement; essential for "production baseline".

### 1.7 Caching

| Layer | What it caches | Key controls | Watch-outs |
|---|---|---|---|
| **Browser HTTP cache** | Static assets, API GETs | `Cache-Control`, `ETag`, `Last-Modified`, `Vary` | Stale content; personalization; cache key collisions |
| **CDN/edge** | HTML, assets, API responses, fragments | Cache-Control, surrogate keys, purge, TTL, stale-while-revalidate | Personalized pages; cache poisoning; purge latency |
| **Service worker** | Offline shell, assets, API responses | Workbox strategies, versioned caches | Update flow; stale data; scope; debugging |
| **Server data cache (RSC/Next/Redis)** | Catalog, CMS, search results | Tags, revalidate, TTL, per-request `cache()` | Invalidation; user-specific data; memory |
| **Client query cache (TanStack Query)** | Server state in the browser | `staleTime`, `gcTime`, `queryKey`, invalidation | Stale UI; duplicate requests; optimistic rollback |
| **Memoisation** | Computed values/components | `useMemo`, `useCallback`, `memo`, `cache()` | Memory; referential equality; not a substitute for architecture |
| **GraphQL/REST client cache** | Normalized entities | Apollo cache/urql | Normalisation bugs; cache invalidation |
| **Application-level** | Feature flags, config, auth | TTL, events | Security; cross-user leakage |

**Caching patterns and pitfalls**

- **Cache-Control:** `public, max-age=31536000, immutable` for hashed assets; `no-cache` or short TTL for HTML; `private` for user-specific; `stale-while-revalidate` for background refresh.
- **Cache keys:** include path, query, locale, device, auth state if personalized; `Vary: Accept-Encoding, Cookie` can destroy CDN hit rate; avoid caching personalised HTML at shared edges.
- **Stampede/thundering herd:** randomize TTLs, use request coalescing/locks, stale-while-revalidate, single-flight.
- **Invalidation:** prefer explicit tags/versioned assets; purge on publish; don't rely on TTL alone for critical data.
- **Security:** don't cache authenticated responses publicly; strip `Set-Cookie`; watch for cache poisoning via unkeyed inputs; use `Vary` carefully.
- **RSC/framework:** know the difference between the data cache, full route cache, client router cache and CDN; revalidate tags; don't mix personalized and shared data.

### 1.8 Rendering and delivery patterns

- **Streaming SSR:** flush the shell early; Suspense boundaries stream slower parts. Improves TTFB/FCP/LCP; requires a server runtime and careful error handling.
- **Selective/partial hydration:** hydrate only interactive islands; RSC reduces the client tree; lazy hydration for below-the-fold widgets.
- **Progressive enhancement:** forms/actions work before hydration where possible (React 19 Server Actions + form actions); great for resilience and INP.
- **Edge rendering:** closer to users; lower TTFB; cautious with personalization and long-lived caches.
- **Static generation + revalidation:** best for stable catalog/marketing pages; CDN-friendly; ISR/revalidate tags.
- **Prefetching:** prefetch next route/remote on hover/viewport; be careful with data usage and wasted requests.
- **Resource hints:** `preconnect` to critical origins, `dns-prefetch`, `preload` fonts/LCP image, `prefetch` for next navigation; don't overdo.

---

## 2. Accessibility — WCAG 2.2 AA

### 2.1 The framework: POUR

- **Perceivable:** text alternatives, captions, contrast, resize/reflow, distinguishable content.
- **Operable:** keyboard, no traps, focus visible, enough time, no seizures, navigable, pointer gestures, target size.
- **Understandable:** readable, predictable, input assistance, error identification, labels, consistent help.
- **Robust:** compatible with assistive technology; valid name/role/value; status messages.

### 2.2 High-value criteria for React apps

| Area | What to do | Common failure |
|---|---|---|
| **Semantic HTML** | Use `button`, `a`, `nav`, `main`, `header`, `footer`, `ul`, `label`, `table` correctly | `div onClick` instead of `button`; heading for styling |
| **Keyboard** | Everything works with Tab/Shift+Tab/Enter/Space/Escape/Arrow keys; no keyboard trap; logical order | Custom dropdowns/modals with no keyboard support |
| **Focus** | Visible focus indicator; manage focus on route change/open modal; restore focus on close; `:focus-visible` | `outline: none` without replacement; focus lost after modal |
| **Labels** | Every input has a programmatic label (`<label for>` or `aria-label`); icon buttons need accessible names | Placeholder used as label; icon-only buttons |
| **Images** | `alt` meaningful for informative images; empty `alt=""` for decorative; complex images described | Missing `alt`; alt text like "image" |
| **Contrast** | 4.5:1 normal text, 3:1 large text and UI components; don't use colour alone | Grey-on-white; colour-only error states |
| **Forms** | Error text associated with `aria-describedby`; `aria-invalid`; fieldset/legend for groups; error summary | Errors only shown visually; no announcement |
| **ARIA** | Use only when native semantics aren't enough; `aria-expanded`, `aria-controls`, `aria-selected`, `aria-live`, `aria-current` | "No ARIA is better than bad ARIA"; redundant/invalid roles |
| **Dynamic content** | `aria-live="polite"` for status, `role="alert"` for errors; don't overuse | Toast/basket count changes not announced |
| **Modal** | `role="dialog"`, `aria-modal="true"`, labelled; focus trap; Escape; restore focus; background inert | Modal is just a div; focus escapes behind it |
| **Target size (2.2)** | Minimum 24×24 CSS px (WCAG 2.5.8); 44×44 recommended for touch | Tiny close icons / adjacent links |
| **Dragging (2.2)** | Provide a single-pointer alternative for drag operations | Drag-only reorder |
| **Focus not obscured (2.2)** | Focused element not hidden behind sticky header/footer | Sticky header covers focused field |
| **Consistent help / redundant entry (2.2)** | Help in a consistent place; don't ask for the same info twice | Multi-step forms re-ask data |
| **Accessible auth (2.2)** | Don't rely on cognitive tests; allow paste/password managers; offer alternatives | Blocking paste; puzzle-only login |
| **Motion** | Respect `prefers-reduced-motion`; no autoplay >5s without controls; pause/stop | Autoplaying carousel |
| **Zoom/reflow** | 200% zoom and 400% reflow without horizontal scroll (except data tables); text spacing | Fixed-width layouts; `user-scalable=no` |
| **Language** | `<html lang="en">`; mark language changes | Missing lang |

### 2.3 ARIA patterns to know

- **Button:** native `<button>`; if custom, `role="button"`, `tabindex="0"`, Enter/Space handling.
- **Disclosure/accordion:** `aria-expanded`, `aria-controls`; button inside heading; panel region.
- **Tabs:** `role="tablist"`, `role="tab"`, `aria-selected`, `aria-controls`, `role="tabpanel"`; arrow-key navigation; roving `tabindex`.
- **Menu:** `role="menu"`, `menuitem`, arrow keys, Escape; don't use for navigation links (use a nav/list).
- **Combobox/autocomplete:** `role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`, listbox/option; keyboard support; announce results count.
- **Dialog:** native `<dialog>` with `showModal()` gives focus trap/Escape/backdrop in modern browsers; style `::backdrop`; test screen readers. If custom, implement focus trap and `inert` on background.
- **Live regions:** `aria-live="polite"` for non-urgent updates (basket count, search results); `role="alert"` for immediate errors. Don't announce every keystroke.

### 2.4 Testing workflow

**Automated (catch maybe 30–50%)**

- ESLint `jsx-a11y` rules.
- `jest-axe` / `@axe-core/react` in component tests.
- Playwright + `@axe-core/playwright` on key pages/states.
- Lighthouse accessibility audit.
- WAVE browser extension, axe DevTools, Accessibility Insights.
- Evinced (automated accessibility SDK/scanning) as part of CI or manual audit.

**Manual (essential)**

- Keyboard-only: Tab through the page, check focus order, focus visibility, Escape, Enter/Space, arrow keys, skip link, no traps.
- Screen reader: NVDA + Firefox/Chrome on Windows; VoiceOver + Safari on macOS/iOS. Check reading order, names, roles, states, live announcements, form errors.
- Zoom: 200% and 400% reflow; text spacing; high contrast/forced colors; reduced motion.
- Colour contrast: tool + design review.
- Content: alt text, headings, link text, error messages, plain language.
- Test the four viewports and touch targets.

**Embed in the Definition of Done:** semantic review in PR, a11y tests in CI, design review for new components, manual keyboard test before release, accessibility acceptance criteria in stories.

### 2.5 Accessibility rapid-fire

- **WCAG vs Section 508 vs ADA:** WCAG is the international standard; 508/ADA reference it in the US. Know WCAG 2.2 AA for this role.
- **AA vs AAA:** AA is the usual legal/product target; AAA is stricter (higher contrast, sign language, etc.) and not required everywhere.
- **ARIA:** Accessible Rich Internet Applications; roles/states/properties for custom widgets. Native HTML first.
- **`aria-hidden` vs `hidden`:** `aria-hidden` hides from assistive tech but still visible; `hidden` removes from layout and a11y tree. Don't focus `aria-hidden` elements.
- **`tabindex`:** `0` natural order; `-1` programmatic focus; positive values disrupt order — avoid.
- **Screen reader test tools:** NVDA (Windows), JAWS (Windows), VoiceOver (macOS/iOS), TalkBack (Android); browsers differ.
- **Colour contrast:** 4.5:1 normal text, 3:1 large text (18pt/14pt bold) and UI components/graphics.
- **Focus visible:** don't remove outlines; style `:focus-visible`; ensure contrast.
- **Accessible name:** label, aria-label, aria-labelledby, title; icon buttons need one.
- **Live region:** `aria-live="polite"` / `"assertive"` (use sparingly); `role="status"` / `"alert"`.
- **Reduced motion:** `@media (prefers-reduced-motion: reduce)`.
- **Zoom:** test 200%/400%; use relative units; avoid fixed heights; allow reflow.

---

## 3. Responsive design and CSS

### 3.1 Four viewports

Define the target ranges with your design team. A common model:

- **Mobile:** 320–639px (small phone 320, modern phone 375–430).
- **Tablet:** 640–1023px.
- **Desktop:** 1024–1439px.
- **Wide/large desktop:** 1440px+.

Test at least 320, 768, 1024, 1440; also test landscape, 200%/400% zoom, and long content. Use **mobile-first** CSS: base styles for mobile, `min-width` media queries for larger. Don't assume device; use content-based breakpoints where possible.

### 3.2 Flexbox vs Grid

- **Flexbox:** one-dimensional layout (row or column); distributing space, alignment, wrapping; good for nav bars, toolbars, button groups, card internals.
- **CSS Grid:** two-dimensional layout (rows and columns); page templates, card grids, dashboards; `grid-template-columns: repeat(auto-fit, minmax(240px, 1fr))`; named areas.
- **Subgrid:** aligns child tracks to parent grid; good for card content alignment across rows; check support.
- **Gap:** works in Flexbox and Grid; avoids margin hacks.
- **Container queries:** style based on container width, not viewport; ideal for design-system components that appear in different layouts (`@container (min-width: 400px)`); use `container-type: inline-size`.
- **Fluid sizing:** `clamp(min, preferred, max)` for typography/spacing; `min()`, `max()`; avoid dozens of breakpoints.
- **Aspect ratio:** `aspect-ratio: 16 / 9`; `object-fit: cover` for images.
- **Logical properties:** `margin-inline`, `padding-block`, `inset-inline-start` for RTL/i18n.
- **Units:** `rem` for typography/spacing; `px` for borders; `%`, `vw/vh` carefully; `dvh` for mobile viewport; avoid `100vh` mobile issues.
- **Touch targets:** ≥24px minimum (WCAG 2.2), 44px recommended.

### 3.3 CSS preprocessors and architecture

- **SASS/LESS:** variables, nesting, mixins, functions, imports/partials. Modern CSS has custom properties, nesting and `color-mix()`; preprocessors still useful for tooling but don't over-nest (specificity, perf, readability).
- **CSS custom properties:** runtime theming, design tokens, no rebuild for theme changes; beware of inheritance and fallbacks.
- **CSS Modules:** local scope by default; good for component styles; compose with design tokens.
- **CSS-in-JS:** runtime cost and hydration considerations; prefer build-time/static extraction (vanilla-extract, Linaria, Tailwind) where performance matters.
- **Tailwind:** utility-first; configure prefix for MFEs; purge/content config; design tokens; avoid arbitrary values that bypass the system.
- **CSS layers:** `@layer reset, tokens, base, layout, components, utilities;` controls cascade; good for MFE isolation and design systems.
- **Naming:** BEM if not using modules; semantic class names; avoid IDs for styling.
- **Specificity:** keep flat; avoid `!important`; use layers; component-scoped styles.
- **Performance:** avoid huge selectors, expensive `filter`/`box-shadow` animations, layout thrash; use `contain` where appropriate; critical CSS inline.

### 3.4 Design tools (Figma)

- Read tokens/variables, spacing, typography, color styles.
- Use Dev Mode/inspect for measurements; understand Auto Layout constraints to infer responsiveness.
- Check component variants/properties and states (hover, focus, disabled, error, loading, empty).
- Ask for accessibility annotations: focus order, labels, error text, keyboard behaviour, contrast ratios.
- Compare implementation to Figma at each viewport; don't copy absolute positions.
- Use visual regression (Percy/Chromatic) to catch drift.

---

## 4. Security for frontend engineers

### 4.1 XSS

- React escapes text by default. The danger is `dangerouslySetInnerHTML`, `innerHTML`, `eval`, `new Function`, `javascript:` URLs, and unsanitized third-party content.
- Sanitize rich text with DOMPurify on the server/boundary; allowlist tags/attributes; don't trust CMS content blindly.
- CSP and Trusted Types as defence in depth.
- Encode output in server templates/HTML fragments; validate input server-side.
- Avoid putting user content into `href`/`src` without scheme validation (`http:`, `https:` only).

### 4.2 CSRF, CORS, auth

- **CSRF:** anti-CSRF tokens or SameSite cookies + origin checks; avoid state-changing GET; use POST/PUT/DELETE with CSRF protection.
- **CORS:** server controls `Access-Control-Allow-Origin`; don't use `*` with credentials; allowlist origins; handle preflight; don't rely on CORS for auth.
- **Auth:** OAuth 2.0 Authorization Code + PKCE; OIDC for identity; short-lived access tokens; refresh token rotation; BFF pattern with HttpOnly, Secure, SameSite cookies; avoid `localStorage` for tokens; logout and revocation; MFA for sensitive actions.
- **Session fixation/rotation:** rotate session on login; set secure cookie flags; `__Host-` prefix where appropriate.
- **Open redirects:** validate `returnUrl` against an allowlist.
- **IDOR:** authorization checks on every API endpoint; don't trust client-side role checks.
- **SSRF** (BFF): validate URLs, allowlist, block metadata IPs.
- **Dependency security:** lockfiles, `npm audit`/Dependabot, SCA, review transitive deps; pin versions; SBOM.
- **Secrets:** never in client bundles, env vars exposed via `VITE_`/`NEXT_PUBLIC_`, source maps, or logs; use server-side secret stores; rotate.
- **Supply chain:** SRI for third-party scripts; audit third-party tags; sandbox iframes; CSP restrictions.

### 4.3 Content Security Policy (CSP)

**What it is:** an HTTP header (or meta tag) that restricts which resources the browser can load and execute. It mitigates XSS, data injection and some clickjacking.

**Key directives**

```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-<random>' 'strict-dynamic' https:;
  style-src 'self' 'nonce-<random>' https:;
  img-src 'self' data: https://cdn.tesco.example;
  font-src 'self' https://fonts.tesco.example;
  connect-src 'self' https://api.tesco.example;
  frame-src 'self' https://pay.tesco.example;
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';
  object-src 'none';
  upgrade-insecure-requests;
  report-uri /csp-report;
```

- `default-src 'self'` is a safe baseline.
- `script-src` with a per-request **nonce** and `'strict-dynamic'` lets trusted scripts load further scripts; avoid `'unsafe-inline'` and `'unsafe-eval'`.
- `'strict-dynamic'` ignores host allowlists in modern browsers; include a fallback for older browsers.
- `object-src 'none'`, `base-uri 'self'`, `frame-ancestors 'none'` close common holes.
- **Report-only first:** `Content-Security-Policy-Report-Only` to collect violations without breaking; then enforce.
- **Reporting:** `report-to`/`report-uri`; monitor; fix violations; don't just add sources blindly.
- **MFE considerations:** shell and remote origins; nonce propagation; third-party scripts; inline scripts injected by frameworks; iframes; `frame-src`/`frame-ancestors`; style nonces for CSS-in-JS.
- **SEO:** CSP doesn't directly affect ranking, but blocking scripts can break rendering; test with crawlers.
- **Trusted Types:** `require-trusted-types-for 'script'` to prevent DOM XSS sinks; requires refactoring; adopt incrementally.

**Likely question:** *"How would you roll out CSP on a large React app?"* Answer: inventory scripts/styles/connections; start report-only; add nonces for SSR inline scripts; remove inline handlers/`eval`; add third-party allowlists with strict-dynamic; monitor reports; enforce per route; test MFE/iframes; keep an exception process.

### 4.4 Other security headers

- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`.
- `X-Content-Type-Options: nosniff`.
- `Referrer-Policy: strict-origin-when-cross-origin`.
- `Permissions-Policy` for camera/microphone/geolocation.
- `Cross-Origin-Opener-Policy` / `Cross-Origin-Resource-Policy` / `Cross-Origin-Embedder-Policy` where appropriate.
- `X-Frame-Options` deprecated in favour of CSP `frame-ancestors`.

---

## 5. SEO for React apps

### 5.1 Technical SEO checklist

- **Server-render or statically generate** indexable content. Client-only rendering can be crawled by modern Google but is riskier for other crawlers, social previews and performance.
- **Metadata:** unique `<title>`, meta description, canonical URL, robots meta, Open Graph/Twitter cards. React 19 can hoist `<title>`/`<meta>`/`<link>`.
- **Semantic HTML:** one H1, logical heading hierarchy, links with descriptive text, alt text, structured landmarks.
- **URLs:** clean, stable, lowercase, hyphenated; avoid query-param duplicates; canonicalize.
- **Sitemap and robots.txt:** XML sitemap; robots directives; noindex for cart/checkout/account pages.
- **Structured data:** JSON-LD (Product, BreadcrumbList, Organization, Review) where applicable; validate with Rich Results Test.
- **Internationalization:** `hreflang`, locale-specific URLs, translated metadata.
- **Core Web Vitals:** page experience; LCP/INP/CLS; mobile-first.
- **Crawlability:** internal links, no orphan pages, no infinite spaces, avoid blocked resources in robots.txt; check `view-source` and Search Console.
- **JavaScript SEO:** ensure content is in the initial HTML or reliably rendered; test with Google Search Console URL Inspection/Live Test; avoid content behind interactions; ensure proper HTTP status codes (404/301) for missing/renamed pages.
- **MFE SEO:** server-render the shell's SEO content; avoid iframe for indexable content; coordinate canonical/meta from the shell; ensure remote failures don't remove primary content.
- **Hydration:** mismatches can cause Google to see different content; fix them.
- **Analytics/consent:** don't block LCP with tag managers; consent mode.

### 5.2 Likely SEO questions

- **"How do you make a React SPA SEO-friendly?"** SSR/SSG with a framework (Next.js/Remix/React Router), metadata, sitemap, canonical, structured data, Core Web Vitals, prerender dynamic routes, test with Search Console.
- **"Does React hurt SEO?"** Not inherently; client-only rendering can. SSR/SSG/RSC solves the content and performance issues.
- **"How do you handle dynamic product pages?"** SSR/ISR with revalidation; stable URLs; canonical; product structured data; sitemap generation; 404/410 for removed products; avoid infinite facet URLs with canonical/robots.
- **"What is LCP's role in SEO?"** Core Web Vitals are a page-experience signal; LCP is one of them. Don't overstate; content and links still matter.
- **"How do you avoid duplicate content?"** Canonical tags, one URL per product, parameter handling, hreflang, redirects, sitemap.

---

## 6. Rapid-fire: performance, accessibility, security

**Q: What is the difference between lab and field data?**
Lab is a controlled test (Lighthouse/WebPageTest) useful for debugging; field is real-user data (RUM/CrUX) and is the truth for CWV. Optimise for field p75, diagnose with lab.

**Q: Why p75?**
It reflects the experience of the slower three-quarters of users, not just the median; Google uses p75 for CWV "good" thresholds.

**Q: LCP vs FCP vs TTFB?**
TTFB is time to first byte; FCP is first content painted; LCP is the largest content block painted. LCP is the loading KPI; TTFB is a contributing factor.

**Q: INP vs TBT?**
INP is a field metric of interaction latency; TBT is a lab metric of main-thread blocking. TBT is a useful proxy but not identical.

**Q: What is CLS?**
Layout shift score summed over the page life (excluding shifts within 500ms of input). Fix with dimensions, reserved space, font metrics, stable layout.

**Q: How do you improve Lighthouse score?**
Identify the weighted audits; fix LCP, TBT (JS execution), CLS; eliminate render-blocking resources; optimise images/fonts; reduce unused JS; cache; run mobile. Don't chase the score at the expense of users.

**Q: What is a performance budget?**
A limit on metrics (JS bytes, images, LCP, TBT) enforced in CI/design; prevents regressions. E.g. 170KB gzipped JS, LCP ≤2.5s, Lighthouse ≥95.

**Q: What is cache busting?**
Hashing filenames (`app.abc123.js`) with long `max-age, immutable`; HTML references the new hash, so users get fresh assets without stale cache.

**Q: What is `Vary`?**
A response header that tells caches which request headers change the response (e.g. `Vary: Accept-Encoding`, `Vary: Cookie`). Overuse kills CDN hit rate.

**Q: What is a CDN?**
A network of edge servers that cache content near users, reducing latency/TTFB and offloading origin. Use for static assets, images, HTML/fragments where cacheable.

**Q: What is `stale-while-revalidate`?**
Serve stale content immediately while revalidating in the background; improves perceived latency at the cost of brief staleness.

**Q: What is an accessible name?**
The name announced by assistive tech: `<label>`, `aria-label`, `aria-labelledby`, `title`, or text content. Every interactive element needs one.

**Q: What is the accessible name computation?**
The browser/AT algorithm that derives the name from `aria-labelledby`, `aria-label`, label, text content, etc. Use it to debug with the accessibility tree.

**Q: What is a live region?**
An area whose changes are announced by screen readers (`aria-live`, `role="status"`, `role="alert"`). Use sparingly and correctly.

**Q: What is `prefers-reduced-motion`?**
A media query for users who want reduced motion; disable/reduce animations, parallax, autoplay.

**Q: What is CSP?**
A header that restricts resource loading/execution; mitigates XSS. Use nonces/hashes, strict-dynamic, report-only rollout, avoid unsafe-inline/eval.

**Q: CSP vs CORS?**
CSP is a browser-enforced policy for what a page can load/execute; CORS is a server-controlled mechanism that lets a browser make cross-origin requests. Different problems.

**Q: What is XSS?**
Cross-site scripting: injecting executable script into a page. Prevent with output encoding, React escaping, sanitization, CSP, Trusted Types, secure cookies.

**Q: What is CSRF?**
Cross-site request forgery: a malicious site makes the user's browser send an authenticated request. Prevent with CSRF tokens, SameSite cookies, origin checks, no state-changing GETs.

**Q: Where do you store tokens?**
Preferably not in JS-accessible storage. Use HttpOnly, Secure, SameSite cookies with a BFF; if you must use bearer tokens in the browser, understand XSS risk and keep them short-lived. Never in URLs/logs.

**Q: What is SRI?**
Subresource Integrity: a hash in the `<script>`/`<link>` tag that makes the browser reject a modified third-party file. Useful for static third-party scripts; doesn't protect against a compromised origin serving a new hash.

**Q: What is `frame-ancestors`?**
CSP directive controlling who can embed the page in an iframe (clickjacking protection). `'none'` blocks all framing; allowlist trusted partners.

**Q: What is a same-site cookie?**
A cookie with `SameSite=Lax/Strict/None`; Lax sends on top-level navigation, Strict only same-site, None requires `Secure`. Helps CSRF but isn't a complete defence.

**Q: What is an open redirect?**
A redirect to a user-supplied URL that attackers use for phishing. Validate `returnUrl` against an allowlist.

**Q: How do you handle third-party scripts securely and performantly?**
Consent, facade, defer/async, self-host critical ones, SRI, CSP allowlist, sandbox iframes, load after interaction/idle, monitor with RUM. Don't let marketing tags block LCP/INP.

---

# 05 — Testing, Tooling, State, APIs and Agile

---

**Previous:** [03 — Micro Frontends and Large-Scale UI Systems](03%20—%20Micro%20Frontends%20and%20Large-Scale%20UI%20Systems.md) · **Next:** [05 — Testing, Tooling, State, APIs and Agile](05%20—%20Testing,%20Tooling,%20State,%20APIs%20and%20Agile.md) · [Index](../../Tesco-Interview-Prep.md)
