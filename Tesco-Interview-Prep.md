# Tesco SDE III — React 19 / Micro Frontends Interview Prep

**Interview:** 30 December 2026 · **Role:** Software Development Engineer III · **Location:** Tesco India, Bengaluru · **Mode:** Hybrid

> **What this pack is.** A focused, practical study guide built from the job description and the typical Tesco senior engineering interview loop. It covers the exact areas the JD names: React 19, React Server Components, TypeScript, Micro Frontends, performance, accessibility, testing, security, Agentic AI, and SDE III leadership.
>
> **One caveat.** The live Glassdoor/AmbitionBox/Indeed pages blocked automated access from this environment, so the round-by-round process below is a likely structure, not a confirmed agenda. Confirm the exact rounds and format with your recruiter, then use the relevant sections.

---

## 1. How to use this pack

1. **Read the role decode and the 12-day plan first.** Know what they are testing before you study.
2. **Study one topic at a time and say answers out loud.** Senior interviews reward clarity and trade-offs, not memorised definitions.
3. **Build two small demos if you can.** A React 19 + RSC app and a Module Federation shell with two remotes will do more for your confidence than ten more blog posts.
4. **Prepare stories from your own experience.** The behavioural section has templates and examples; replace the details with real projects and real numbers.
5. **Use the cheat sheet on the last two days.** It is the fast-revision layer, not a substitute for understanding.

Files in this pack:

| File | What it covers |
|---|---|
| `00-start.md` | Role decode, process, narrative, 12-day plan, interview-day checklist |
| `01-react-19-rsc.md` | React 19, RSC, hooks, lifecycle, rendering, state, common traps |
| `02-javascript-typescript.md` | JavaScript and TypeScript rapid-fire questions |
| `03-micro-frontends.md` | MFE architecture, Module Federation, SSR/CSR, design systems, 4 viewports |
| `04-performance-a11y-security.md` | Core Web Vitals, Lighthouse, caching, WCAG 2.2 AA, SEO, CSP |
| `05-testing-tooling-state.md` | Testing, build tooling, CI/Git, state management, APIs, Agile |
| `06-system-design-coding.md` | System design prompts and hands-on coding solutions |
| `07-agentic-ai-behavioral.md` | Agentic AI questions, STAR stories, leadership, Tesco values |
| `08-cheat-sheet.md` | Last-minute revision sheet |

---

## 2. Decode the job description

The JD is unusually explicit. Treat every line as an interview topic.

| JD requirement | What they will probe | Proof you should bring |
|---|---|---|
| React 19, TypeScript, RSC | Why React 19? What changed? RSC vs SSR vs CSR. When would you *not* use RSC? | A project where you chose a rendering strategy and can defend the trade-off |
| 4 years of Micro Front Ends using React | Module Federation, shared dependencies, version skew, CSS isolation, routing, cross-MFE state, independent deploys | A concrete MFE architecture you designed or evolved, with a failure story |
| Large-scale UI systems | Design system, component library, design tokens, versioning, governance, adoption | Metrics: components shipped, teams onboarded, bundle or velocity impact |
| UI polyglot: SSR and CSR | Streaming SSR, hydration, islands, selective hydration, RSC payload | How you improved TTFB/FCP/LCP and kept interactivity |
| DOM, Virtual DOM, advanced manipulation | Reconciliation, keys, batching, portals, event delegation, browser APIs | A debugging story where understanding the DOM/VDOM mattered |
| GraphQL/REST, Middleware, Axios | BFF, caching, retries, cancellation, auth refresh, error handling, GraphQL N+1 | API integration pattern you standardised |
| React principles, hooks, Context, lifecycles | Rules of hooks, stale closures, effect ordering, context re-renders, class vs hooks lifecycle | A custom hook or state architecture you are proud of |
| JavaScript and TypeScript, ES6+ | Event loop, closures, promises, immutability, generics, unions, utility types, strictness | Clean, typed code in the live coding round |
| Caching | HTTP, CDN, React Query, memoisation, RSC/framework caches, invalidation, cache keys | A caching change with hit-rate or latency numbers |
| Zustand, Redux Toolkit | When to use which, selectors, slices, normalisation, avoiding re-renders | A state migration or a clear decision framework |
| OpenCode, Claude Code, Tabnine, Agentic AI | Spec-driven workflow, skills/agents, verification, guardrails, how you measure 50% | A specific AI-assisted workflow and its measurable result |
| Production performance baseline | RUM vs lab, p75, budgets, regression detection, SlapperX/Autocannon | A before/after dashboard or Lighthouse CI gate |
| Core Web Vitals, 95+ Lighthouse | LCP, INP, CLS definitions and fixes; score weighting; lab vs field | A page you moved from poor to good, with numbers |
| Flexbox, CSS Grid, SASS/LESS | Layout choices, responsive systems, tokens, container queries, 4 viewports | A responsive component or layout system you built |
| Accessibility AA | WCAG principles, semantic HTML, ARIA, keyboard, screen readers, tools | An audit/fix story and how you embedded a11y in the Definition of Done |
| Jest, Playwright, RTL, 90% coverage, Percy | Test strategy, what to mock, flake control, visual regression, coverage limits | A test suite or CI gate you introduced |
| Evinced, Wave, Lighthouse, VoiceOver, NVDA | Manual vs automated testing, screen-reader workflow, common failures | A specific accessibility defect you found and fixed |
| npm, Webpack/Babel, ESLint | Bundling, code splitting, tree shaking, Module Federation, lint rules, flat config | A build or lint improvement with bundle/time numbers |
| Git, GitHub, CI pipelines | Trunk-based vs GitFlow, rebase, conflict resolution, PR size, pipeline gates | How you review and ship safely |
| SEO and CSP | SSR/SSG for crawlers, metadata, canonical, structured data, CSP directives, nonces, report-only | A CSP rollout or SEO fix with a measurable outcome |
| Figma | Design handoff, tokens, Auto Layout, Dev Mode, accessibility annotations | How you turn a Figma spec into a resilient component |
| Agile, Scrum/Kanban, JIRA/Confluence, epics/stories | Story splitting, acceptance criteria, Definition of Done, estimation, flow | How you run or improve delivery |
| SDE III leadership | Scope beyond your team, anticipation, competing priorities, coaching, hiring | Two stories where your impact crossed team boundaries |

**The SDE III differentiator.** They are not only checking whether you can build a React page. They are checking whether you can:

- own a domain and anticipate where the product is going;
- make architectural decisions with trade-offs, not just follow patterns;
- raise the bar across teams through design systems, standards, reviews and mentoring;
- use AI aggressively *and* responsibly;
- connect engineering decisions to customer outcomes, performance, accessibility and cost.

---

## 3. Likely interview process

Tesco India hiring for senior IC engineering roles usually looks like this. Treat it as a planning assumption and ask the recruiter to confirm.

| Stage | Likely format | What they assess | How to prepare |
|---|---|---|---|
| 1. Recruiter / TA screen | 20–30 min call | Motivation, experience fit, notice period, salary expectations, location/hybrid | 2-minute story; know why Tesco; know your numbers |
| 2. Online assessment or screening coding | HackerRank/CodeSignal or a take-home, or a short live exercise | JavaScript/TypeScript fundamentals, React, problem solving, code quality | Practice JS utility problems and React component building out loud |
| 3. Technical deep dive | 60–90 min with 1–2 engineers | React internals, hooks, RSC, TypeScript, MFE, performance, testing, project deep dive | Be able to draw your architecture and defend decisions |
| 4. System design / architecture | 60–75 min whiteboard or shared doc | Large-scale UI systems, MFE boundaries, SSR/CSR, caching, observability, rollout | Use the design framework in `06-system-design-coding.md` |
| 5. Hiring manager / leadership & values | 45–60 min | Ownership, influence, competing priorities, mentoring, hiring, inclusion, customer focus | Prepare STAR stories with metrics; align to Tesco's purpose |
| 6. Bar-raiser / cross-functional panel (possible) | 45–60 min | Depth, collaboration, values, whether you raise the bar | Expect "tell me about a time…" and "what would you do differently?" |

**Practical notes**

- Some loops combine stages 3–4 or add a panel. Ask the recruiter: *"How many rounds, who will I meet, is there a coding exercise, and is it live or take-home?"*
- For a senior role, the project deep dive matters as much as trivia. Prepare two projects: one **technical architecture** project and one **leadership/impact** project.
- Prepare questions for each round. Interviewers notice candidates who ask about trade-offs, team structure and success measures.

---

## 4. Your 60-second introduction

Use this structure. Keep it to 45–60 seconds and end with why you are here.

> "I'm a senior frontend engineer with **X years** building large React and TypeScript applications. Most recently at **[company]**, I **[owned/led]** the frontend for **[product/domain]**, where I **[one signature achievement with a number: performance, MFE migration, design system, accessibility, reliability]**. Before that I **[second proof point: scale, team, technology]**. I like working close to the customer and taking ownership from architecture through production. I'm interested in this role because Tesco's scale and the chance to work on React 19, RSC and a design-system-driven micro-frontend platform is exactly the kind of problem I want to own — and the SDE III scope, including mentoring and hiring, fits where I am in my career."

**Before the interview, fill in the blanks with real numbers.** If you do not have a number, use scope: team size, number of teams, users, services, components, markets, release cadence.

**Follow-up questions to expect:**

- "Which part of that are you most proud of?"
- "What was the hardest trade-off?"
- "What would you do differently?"
- "How did you influence people outside your team?"

---

## 5. Two project deep dives to prepare

Use **CAR/STAR** for each: Context → Action → Result, then add a "what I learned / what I'd change" line.

### Project A — Technical architecture

Pick the project closest to this JD: MFE platform, design system, React upgrade, SSR/RSC migration, performance rescue, or a large TypeScript migration.

Prepare answers for:

- **Scale:** users, markets, teams, components, bundles, requests per second, number of viewports.
- **Problem:** why the old approach hurt (performance, coupling, release risk, accessibility debt).
- **Options considered:** monolith vs MFE; SSR vs CSR vs RSC; Module Federation vs iframe vs multi-zones; Zustand vs Redux Toolkit; CSS Modules vs Tailwind vs Shadow DOM.
- **Decision and why:** constraints, team topology, migration cost, risk.
- **Architecture:** draw it from memory: shell, remotes, BFF, CDN, auth, observability, CI/CD, design system.
- **Hard parts:** version skew, shared React, cross-MFE state, auth, caching, hydration, testing.
- **Result:** release frequency, bundle size, LCP/INP, incident reduction, coverage, adoption.
- **What you'd change:** the honest retrospective.

### Project B — Leadership and impact

Pick a project where your work changed how other teams work.

Prepare answers for:

- How you influenced without authority.
- How you handled disagreement or competing priorities.
- How you mentored or coached someone.
- How you made a hiring or interviewing contribution.
- How you measured the outcome.
- What you would do differently.

---

## 6. Twelve-day study plan (18–29 December)

Adjust around work and holidays. The minimum effective version is **2 hours on weekdays and 4–5 hours on weekends**. Do not just read: write, speak and build.

| Date | Focus | Concrete tasks | Output |
|---|---|---|---|
| **Thu 18 Dec** | React 19 + RSC | Read `01-react-19-rsc.md`. Build or extend a small Next.js App Router demo with one server component, one client component, Suspense streaming, a Server Action, `useActionState` and `useOptimistic`. | A demo you can explain in 5 minutes |
| **Fri 19 Dec** | Hooks, rendering, state | Re-derive hooks/lifecycle table from memory. Write `useDebounce`, `useFetch`, a context re-render example. Compare Zustand vs Redux Toolkit vs React Query. | 3 answers out loud; 2 coding utilities |
| **Sat 20 Dec** | Micro Frontends | Build a minimal Module Federation shell + 2 remotes. Break it deliberately: mismatched React versions, remote down, CSS leak, route conflict. Write the fixes. | Architecture diagram + failure notes |
| **Sun 21 Dec** | Performance | Run Lighthouse on a real page (mobile + desktop). Identify LCP element, long tasks, CLS causes. Write a 1-page optimisation plan. Learn CWV thresholds and RUM vs lab. | Before/after numbers |
| **Mon 22 Dec** | Accessibility, SEO, security | Keyboard-test a page; run axe/WAVE/Lighthouse; test with VoiceOver or NVDA if available. Write a CSP for a React app with nonce + strict-dynamic. Explain SEO for an SSR page. | A11y audit checklist; CSP header |
| **Tue 23 Dec** | Testing + tooling | Write RTL tests for a component, a Playwright happy path, a Jest coverage config at 90%, and an ESLint flat config. Review Webpack basics. | A test plan and CI pipeline sketch |
| **Wed 24 Dec** | System design | Do two 45-minute designs from `06-system-design-coding.md` on a blank page. Record yourself. | 2 whiteboard diagrams |
| **Thu 25 Dec** | Agentic AI + TypeScript | Write a spec-driven workflow for a real task. Practise TypeScript utility types and React typing. | A spec template and a 3-minute AI story |
| **Fri 26 Dec** | Behavioural | Write 8 STAR stories. Say each in 2 minutes. Prepare your questions for Tesco. | A one-page story bank |
| **Sat 27 Dec** | Full mock | 60-min technical mock + 45-min system design + 30-min behavioural. Have a friend or use a recorded self-mock. Fix the top 3 gaps. | Mock feedback list |
| **Sun 28 Dec** | Coding + weak spots | Do 5 coding problems from `06-system-design-coding.md`. Revisit the two weakest areas. | Working code, spoken explanations |
| **Mon 29 Dec** | Light revision | Cheat sheet only. Re-read your project stories. Check interview logistics, camera, internet, ID, notes. Sleep early. | Calm, not crammed |
| **Tue 30 Dec** | Interview day | Use the checklist below. | — |

**Daily rhythm suggestion (weekday, 2 hours):** 40 min concepts → 60 min hands-on → 20 min speak answers aloud or write a STAR bullet.

---

## 7. Interview-day checklist

- [ ] Confirm time, timezone, video link, interviewer names, and whether coding is in a shared editor.
- [ ] Test camera, microphone, internet, and a backup hotspot. Join 5 minutes early.
- [ ] Have open: `08-cheat-sheet.md`, your two project one-pagers, your STAR story bank, a blank notes page.
- [ ] Water, notepad, and a quiet room. Tell housemates the slot.
- [ ] For coding: think aloud, restate inputs/outputs, discuss edge cases, write small, test by hand, then optimise.
- [ ] For design: clarify requirements, state assumptions, draw the simplest architecture first, then add depth.
- [ ] For behavioural: use STAR, say "I" for your actions, give numbers, and end with what you learned.
- [ ] Ask 2–3 thoughtful questions in every round.
- [ ] Within 24 hours: send a short thank-you note to the recruiter/interviewers if appropriate.

---

## 8. Questions to ask Tesco

Pick 2–3 per round; tailor to the interviewer.

**For engineers / tech lead**

- How is the micro-frontend platform governed today — who owns the shell, the design system and the remotes?
- Which parts of the stack are on React 19 and RSC now, and what is still on older patterns?
- How do you decide between SSR, CSR and RSC for a new page?
- What does your performance budget and accessibility gate look like in CI?
- How are remotes versioned and deployed? How do you handle breaking changes and rollback?
- What does on-call or production support look like for frontend?
- Where does Agentic AI help most today, and where have you deliberately not used it?

**For the hiring manager**

- What would success look like in the first 6 months for this role?
- What is the biggest technical debt or architectural decision the team needs to make in the next year?
- How do you balance feature delivery with platform work like performance, accessibility and design-system adoption?
- How does the team make decisions and handle disagreement?
- How do you support mentoring and hiring at SDE III level?
- What is the team structure across Bengaluru and the UK, and how do you collaborate across time zones?

**For the recruiter**

- What are the exact rounds and the format of the coding exercise?
- Who will I meet, and will any round be a panel?
- What is the timeline after this interview?
- Is there anything from my background you would like me to emphasise?

---

## 9. What strong answers sound like

- **Structured:** "I'd split that into three parts…" or "There are two main approaches; let me compare them on performance, complexity and team autonomy."
- **Trade-off aware:** "RSC gives us less client JS and better data colocation, but it adds framework coupling and caching complexity. For this page I'd choose X because…"
- **Evidence-based:** "We measured p75 LCP before and after; it went from 3.4s to 2.1s."
- **Customer-connected:** "That mattered because the product page is where most sessions start, and a slow LCP hurts conversion."
- **Honest:** "I haven't used that in production. My mental model is… and I'd validate it by…"
- **AI-responsible:** "I use agents for speed, but I review every diff and rely on tests, types and security checks for correctness."
- **Leadership-scoped:** "My team owned the shell, but the change affected four teams, so I ran a design review, wrote an RFC and paired with two teams on the migration."

---

## 10. Ground rules for the technical rounds

1. **Clarify before solving.** Ask about requirements, users, constraints, scale and success criteria.
2. **Think aloud.** The interviewer is evaluating your reasoning, not just the final answer.
3. **Start simple, then deepen.** A working baseline beats a clever half-built solution.
4. **Name trade-offs.** There is rarely one right answer at senior level.
5. **Use numbers.** Users, requests, bundle KB, p75, coverage, percentages, time saved.
6. **Don't bluff.** Say what you know, what you'd verify, and how you'd verify it.
7. **Close the loop.** Summarise what you built/designed and what you'd do next.

---

# 01 — React 19 and React Server Components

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

**Likely TypeScript questions:** `type` vs `interface`, `unknown` vs `any`, discriminated unions, generics, `satisfies`, `as const`, utility types, `ReactNode` vs `JSX.Element`, event types, typing `useRef`, typing a generic component, and how to type a `useActionState` action. Details are in `02-javascript-typescript.md`.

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

### 1.5 Accessibility testing (repeat from section 04)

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
- **Module Federation:** see section 03.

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

## 1. Agentic AI in the JD

The JD says the role will "work on a day-to-day basis with Agentic AI to leverage spec, skills and agents to do 50% of their work across development, documentation and testing" and names **OpenCode, ClaudeCode or Tabnine**.

This is not a buzzword check. They want to know:

- Do you actually use agentic tools in a disciplined way?
- Can you write a spec that an agent can execute?
- Do you understand what to delegate and what to keep?
- Can you verify AI output?
- Can you measure the impact?
- Do you handle security, IP, licensing and data privacy?
- Can you raise the team's capability, not just your own productivity?

### 1.1 How to talk about the tools

- **OpenCode:** open-source agentic coding tool/CLI; can read/edit/run commands in a repo, use different models, and be extended with tools/skills. Good for terminal-centric, model-flexible workflows.
- **Claude Code:** Anthropic's agentic CLI; reads the repo, plans, edits files, runs tests, uses tools/MCP; strong at multi-file changes and test loops.
- **Tabnine:** AI coding assistant with emphasis on enterprise privacy/compliance and code completion/chat; can be self-hosted/private. Good for autocomplete and enterprise constraints.
- Don't claim deep expertise you don't have. Say which you've used and for what. If you've used Cursor, Copilot or Codex instead, say that and map the concepts.

### 1.2 The workflow that gets you to "50%"

The 50% is not "the agent writes half the code while I watch". It is a **task-level productivity gain** from a repeatable workflow.

**Step 1 — Write a spec**

```md
# Feature spec: Quick add to basket on product cards

## Goal
Let a customer add a product to the basket from the product listing without leaving the page.

## Non-goals
- Changing the basket page
- Guest checkout changes
- New pricing logic

## Acceptance criteria
- Given a product card, when I select "Add to basket", then the item is added and the basket count updates within 1s.
- While the request is pending, the button shows a pending state and is disabled.
- On failure, an error message is shown and the optimistic update is rolled back.
- The control is keyboard accessible and has an accessible name that includes the product name.
- Works at 320, 768, 1024, 1440; no horizontal scroll; CLS does not regress.
- Unit tests cover success, failure, pending, and keyboard interaction.

## Contracts
- `POST /api/basket/items` body `{ productId, quantity }`, 201/409/422.
- Emits `basket:add` event with `{ productId, quantity }`.
- Uses `Button` and `Badge` from `@tesco/design-system`.

## Constraints
- React 19, TypeScript strict, no new runtime dependencies.
- No secrets or customer data in prompts.
- Accessibility WCAG 2.2 AA.
- Bundle budget: +2KB gzipped max.

## Test plan
- Unit/RTL, MSW for API, Playwright happy path, axe check.
```

**Step 2 — Give context**

- `AGENTS.md`/`CLAUDE.md` with repo conventions, commands, architecture, do/don't, testing strategy, design-system usage.
- Relevant files and examples of similar features.
- Constraints: no new dependencies, no changes outside scope, follow accessibility patterns.
- For large tasks, ask for a plan first (read-only exploration), review it, then implement in small increments.

**Step 3 — Plan and decompose**

Ask the agent to produce a plan: files to change, data flow, tests, risks. Review the plan. Split into PR-sized tasks. This is where senior engineers add most value: **the spec and the decomposition**.

**Step 4 — Implement in small diffs**

- Ask for one small change at a time.
- Require tests with each change.
- Run lint/typecheck/tests after each step.
- Review the diff like any other PR; don't accept code you can't explain.

**Step 5 — Verify**

- Run the full CI: lint, typecheck, unit, integration, E2E, accessibility, visual regression, bundle budget.
- Read the code. Check edge cases, error handling, security, accessibility.
- Check licensing and provenance; avoid copying code from unknown sources.
- Ask the agent to review its own diff against the spec, then review again yourself.
- For docs/tests, verify accuracy against the implementation.

**Step 6 — Measure**

- Cycle time per task, PR lead time, review rework, defect rate, coverage, Lighthouse, bundle size, accessibility violations.
- Compare with a baseline; be honest about where it helped and where it didn't.
- Don't use lines of code as a metric.

**Step 7 — Capture what worked**

- Add reusable skills/prompts/specs to the team repo.
- Update `AGENTS.md` with conventions; share patterns in a guild/Confluence.
- Create specialized agents/commands (test writer, reviewer, a11y auditor, migration codemod) and document them.

### 1.3 Where agents help most

**Development**

- Scaffolding components and tests from a design + spec.
- Codemods and repetitive refactors (React 19 upgrade, remove `forwardRef`, rename props, migrate import paths).
- Boilerplate for new remotes/routes/APIs.
- Writing type definitions and fixing type errors.
- Generating Storybook stories and test cases.
- Explaining unfamiliar code, summarising a repo, finding usages.
- Writing migration plans and risk lists.

**Documentation**

- Drafting README/ADR/RFC from a spec and diff.
- Summarising decisions and changelogs.
- Updating usage docs after API changes.
- Reviewing docs for clarity and consistency.

**Testing**

- Generating unit/integration/E2E test cases from acceptance criteria.
- Finding edge cases and test data.
- Writing MSW handlers, fixtures, Playwright specs.
- Accessibility test cases and manual test scripts.
- Mutation testing suggestions / coverage gap analysis.

**What to keep human**

- Architecture and trade-off decisions.
- Ambiguous product requirements.
- Security-critical code and auth.
- Final review and accountability.
- Performance trade-offs with business impact.
- Anything with customer data, secrets or legal exposure.
- Complex debugging where the agent may hallucinate causes.

### 1.4 Risks and guardrails

| Risk | Mitigation |
|---|---|
| Hallucinated APIs/patterns | Typecheck, tests, docs lookup, small diffs, review |
| Outdated code | Give current versions/examples; enforce lint/type rules; check changelogs |
| Security vulnerabilities | SAST/SCA, secret scanning, threat review for auth/payment, no secrets in prompts |
| Data leakage/privacy | Use approved enterprise tools; no customer data/secrets; data-processing agreements; local/private models where required |
| License/provenance | License scanning, avoid copying unknown code, track generated code policy |
| Over-reliance | Pair with real understanding; review every diff; don't let agents own architecture |
| Prompt injection | Treat retrieved content as untrusted; limit tool permissions; review commands; sandbox; allowlists |
| Scope creep | Explicit spec and non-goals; small PRs; review plan before execution |
| Inconsistent style | `AGENTS.md`, examples, lint/format; agent review; team conventions |
| Test theater | Require meaningful assertions; mutation/coverage review; E2E for critical journeys |
| Agents running destructive commands | Permission prompts, sandbox, read-only exploration, no production access, backups |

**A strong phrase:** "I treat the agent as a fast junior pair who can read the whole repo, not as an authority. I own the spec, the plan, the review and the production outcome."

### 1.5 Measuring the "50%"

- Pick a baseline: time per task, PR cycle time, review iterations, defect escape rate, test coverage, Lighthouse.
- Measure tasks where you used the workflow versus similar tasks without it.
- Be specific: "A 40-component migration took 9 days instead of my estimate of 3 weeks; review found 2 issues; coverage went from 78% to 91%; bundle size unchanged."
- Acknowledge overhead: writing specs and reviewing takes time; the gain is on repeatable, well-defined tasks.
- Don't claim universal 50%; say "for well-specified tasks in this workflow, I've seen roughly X% reduction in cycle time."

### 1.6 Sample answers

**"How do you use Agentic AI in your day-to-day work?"**

> "I use a spec-first workflow. For a feature or migration, I write a short spec with acceptance criteria, contracts, constraints and a test plan. I give the agent repo context — `AGENTS.md`, relevant files and an example of the pattern I want — and ask for a plan before code. Then I implement in small diffs with tests, run lint/typecheck/unit/E2E/a11y/visual checks, and review every change. I use it most for scaffolding, codemods, tests and docs, and least for architecture, auth and ambiguous product decisions. I measure cycle time and quality, not lines of code."
>
> "For example, on a design-system migration I wrote a spec and a codemod task, had the agent generate the changes and tests component by component, and reviewed each PR. We migrated 40 components in about 9 days versus a 3-week estimate; coverage went from 78% to 91%, and review caught two edge cases before release. The biggest win was the codemod and the tests, not the component code itself."
>
> "Guardrails: no customer data or secrets in prompts, enterprise-approved tools, license checks, permission prompts for shell commands, and human review for anything touching auth, payments or production configuration."

**"How do you ensure AI-generated code is correct?"**

> "Layers: types and lint catch syntax/API issues; unit/integration/E2E tests verify behaviour; manual review checks design, edge cases, security and accessibility; CI gates enforce coverage and performance budgets; and I read the diff. For critical code, I write the tests first or require the agent to explain the change and list risks. I also check the generated code against current docs because agents can hallucinate APIs or use outdated patterns."

**"How do you write a good spec?"**

> "Problem and user outcome; scope and non-goals; acceptance criteria in Given/When/Then; API/event contracts; design tokens/components; constraints (versions, dependencies, accessibility, performance, security); test plan; rollout/feature flag; open questions. A good spec lets a different engineer — or an agent — implement it without guessing. I keep it short, but precise."

**"What do you not delegate to AI?"**

> "Architecture decisions and trade-offs, ambiguous requirements, auth/payment/security-critical logic without deep review, final code review, performance decisions with business impact, and anything involving customer data or secrets. I also don't let an agent run destructive commands or deploy to production without explicit permission."

**"How do you measure 50%?"**

> "I baseline the task type, then measure cycle time, review iterations, defects and coverage for similar tasks with and without the workflow. I report the result honestly, including where the agent didn't help. For repetitive migrations and test generation the gain is large; for ambiguous design work it's small."

**"How do you prevent prompt injection / data leakage?"**

> "Use approved enterprise tools with appropriate data controls; never paste customer data, secrets or credentials; treat retrieved content as untrusted; limit tool permissions and require approval for shell/destructive commands; sandbox where possible; review what the agent reads/writes; and have a policy for generated code and third-party licenses."

### 1.7 Agentic AI rapid-fire

- **Agent vs autocomplete:** an agent can plan, read files, run commands and edit multiple files; autocomplete suggests the next tokens. Agentic tools need more review and guardrails.
- **MCP:** Model Context Protocol; a standard way to expose tools/data to models; useful for repo/docs/issue tracker access. Know the concept.
- **Skills:** reusable instruction/workflow packages (e.g. how to write tests, how to do a migration) that an agent can load; keeps prompts consistent.
- **Spec-driven development:** write the spec/acceptance criteria first; use it as the contract for implementation and tests.
- **Context engineering:** give the right files, examples, constraints and commands; keep context small and relevant; use `AGENTS.md`; ask for a plan; reset when the agent drifts.
- **Hallucination:** plausible but wrong output; mitigate with docs, types, tests, small steps, review.
- **Prompt injection:** malicious instructions in content the agent reads (web pages, issues, code comments); limit tools, treat content as data, require approvals.
- **Evaluation:** measure output quality on a set of tasks; don't assume; compare models/tools.
- **Cost:** token usage, model choice, caching, batching; not the main interview point, but know it exists.
- **IP/licensing:** generated code can resemble training data; use enterprise tools with indemnities, license scanning, code review; follow company policy.
- **Tabnine vs Claude Code:** Tabnine is more completion/enterprise privacy; Claude Code/OpenCode are agentic repo-level tools. Use the right tool for the task.

---

## 2. Behavioural interviews at SDE III

### 2.1 What they assess

- **Ownership:** you own outcomes, not just tickets.
- **Scope:** impact beyond your team; influence without authority.
- **Technical leadership:** design reviews, standards, mentoring, hiring.
- **Prioritisation:** competing priorities, ambiguity, trade-offs.
- **Collaboration:** product/design/backend, disagreement, feedback.
- **Customer focus:** Tesco's purpose — serve customers, communities and planet a little better every day.
- **Inclusion:** working with diverse teams, accessibility, psychological safety.
- **Learning:** fast learner, humility, retrospectives.
- **Execution:** delivery, quality, incidents, metrics.

### 2.2 STAR + reflection

Use **Situation → Task → Action → Result**, then add **Learning/What I'd change**. Keep to 2 minutes. Say "I" for your actions and "we" for the team. Quantify results. Be honest about your role and the trade-offs.

**Structure**

- **S:** context in 1–2 sentences (company, team, product, scale).
- **T:** the challenge and your specific responsibility.
- **A:** 3–5 actions you took; include influence, trade-offs, communication.
- **R:** outcome with numbers/timeframes; what changed.
- **L:** what you learned or would do differently.

### 2.3 Eight stories to prepare

Write your own version of each. The samples below are **illustrative — replace details with your real experience**.

#### Story 1 — Cross-team technical leadership / MFE or platform migration

**Question:** *Tell me about a time you led a technical change that affected multiple teams.*

**Sample:**
> "**S:** Our product pages were a monolith owned by one team; four domain teams needed to ship independently and the release train was a bottleneck. **T:** I was asked to propose the frontend architecture and get four teams aligned. **A:** I wrote an RFC comparing Module Federation, multi-zones and a modular monolith; ran a design review with all four teams; chose Module Federation with an SSR shell because the product and search pages were SEO-critical while basket/account were CSR. I defined the remote contract, shared React/design-system singletons, version compatibility, error boundaries and a contract-test suite. I paired with two teams on the first remotes and ran a weekly platform guild. **R:** We shipped the shell and three remotes in one quarter; release frequency went from monthly to weekly for those domains; p75 LCP stayed under 2.5s and no P0 incidents from composition. **L:** I'd invest earlier in a local-dev harness and a version compatibility matrix; we built those after the first painful integration."

**Follow-ups:** Why not multi-zones? How did you handle version skew? What did teams push back on? How did you measure success?

#### Story 2 — Performance rescue

**Question:** *Tell me about a time you improved performance with measurable impact.*

**Sample:**
> "**S:** The product listing page had p75 mobile LCP of 4.1s and INP of 320ms; conversion was below target. **T:** I owned a performance investigation and fix within a quarter. **A:** I instrumented RUM with `web-vitals`, found the LCP was a lazily loaded hero image and a blocking third-party tag; the main thread was blocked by hydration of a large filter tree. I prioritised: preload the LCP image, switch to responsive AVIF/WebP, defer the tag behind consent/idle, move filters to client islands with `useDeferredValue`, and add Lighthouse CI budgets. I also added a canary dashboard. **R:** p75 LCP dropped to 2.2s, INP to 140ms, CLS from 0.18 to 0.06, Lighthouse mobile from 71 to 96; conversion improved by 2.1% in the A/B. **L:** I'd set budgets before the regression, not after. We made performance budgets part of the definition of done."

**Follow-ups:** How did you isolate the cause? What did you choose not to fix? How did you avoid regressions?

#### Story 3 — Production incident / reliability

**Question:** *Tell me about a time you handled a production issue.*

**Sample:**
> "**S:** A remote deploy caused the basket page to fail for a subset of users on older Chrome; errors spiked and add-to-basket was broken. **T:** I was on-call and led the mitigation. **A:** I declared an incident, rolled back the remote via the feature flag, confirmed recovery, then investigated with source maps and the module graph. The root cause was a shared dependency version mismatch plus a Canvas API feature not polyfilled. I added a compatibility check to CI, a remote health check, a canary step, and a post-incident review with action items. **R:** Mitigated in 12 minutes; no orders lost; error rate back to baseline; the compatibility gate prevented two later incidents. **L:** We should have had the version matrix and feature detection before the deploy. I wrote the runbook and shared it across the platform guild."

**Follow-ups:** How did you communicate? What was your specific action vs team? What did you change?

#### Story 4 — Accessibility

**Question:** *Tell me about a time you improved accessibility or inclusive design.*

**Sample:**
> "**S:** An audit found the checkout form had keyboard traps in the address modal, unlabelled inputs and low-contrast error text. **T:** I led the remediation across three teams. **A:** I ran a manual keyboard and VoiceOver/NVDA audit with the design team, triaged issues by severity, fixed the modal with native `<dialog>` and focus restoration, added labels/error announcements, and changed the design token for error contrast. I added `jest-axe` and Playwright axe checks to CI, and a manual keyboard check to the Definition of Done. I ran a short training session for the teams. **R:** All P1 issues fixed before the release; automated a11y violations down from 48 to 4; the pattern was adopted by two other teams. **L:** Accessibility needs to be in the design and acceptance criteria from day one; retrofitting is expensive."

**Follow-ups:** How did you prioritise? How did you test with screen readers? How did you influence designers?

#### Story 5 — Mentoring / raising capability

**Question:** *Tell me about a time you mentored someone or raised the team's capability.*

**Sample:**
> "**S:** A mid-level engineer was strong in React but lacked testing and architecture experience; the team had inconsistent test quality. **T:** I wanted to raise both the individual and the team's bar. **A:** I set a weekly pairing session, reviewed their PRs with a teaching lens, paired on a design for a feature, and created a testing guide with examples. I ran a monthly frontend guild on testing/performance and made the engineer present one session. I gave them ownership of a small MFE end-to-end with support. **R:** Within six months they were leading a feature and reviewing others' tests; team coverage went from 62% to 88%; the testing guide became onboarding material. **L:** The best mentoring is real ownership plus safe feedback; I should have started with explicit goals and a feedback loop earlier."

**Follow-ups:** How did you give feedback? How did you measure growth? What would you do differently?

#### Story 6 — Disagreement / influencing priorities

**Question:** *Tell me about a time you disagreed with a product owner or manager and how you handled it.*

**Sample:**
> "**S:** Product wanted to ship a new recommendations carousel in two weeks; my analysis showed it would add 120KB JS and push LCP over budget on mobile. **T:** I needed to protect performance while still meeting the business goal. **A:** I presented the data: bundle impact, RUM p75, and an A/B estimate; proposed a server-rendered lightweight fallback for the first release and a lazy-loaded personalised version behind a flag for a later iteration. I ran a quick prototype to validate the smaller version's metrics. **R:** We shipped the lightweight version on time; LCP stayed at 2.3s; the personalised version shipped a month later after optimization and improved CTR by 6%. **L:** Bring options, not just objections; quantify the trade-off and propose a phased path."

**Follow-ups:** How did you handle the relationship? What if you had been overruled?

#### Story 7 — Failure / missed deadline

**Question:** *Tell me about a time you failed or missed a commitment.*

**Sample:**
> "**S:** I underestimated a React 19/RSC migration because of hidden dependencies on legacy context and a shared library. **T:** I committed to a date that I couldn't meet. **A:** I flagged the risk as soon as I saw the burn-down, explained the cause, proposed a phased plan (routes with lowest risk first), and renegotiated the date. I added a dependency audit and a spike to the plan. **R:** We shipped two weeks later than originally planned, with no production regressions; the phased approach became the template for the next migration. **L:** I now timebox a discovery spike and list hidden dependencies before committing; I communicate slippage early."

**Follow-ups:** How did you communicate? What did you learn? How did you regain trust?

#### Story 8 — Hiring / interviewing contribution

**Question:** *Tell me about your contribution to hiring or interviewing.*

**Sample:**
> "**S:** The team needed to grow and interview quality was inconsistent. **T:** I helped design and run the frontend interview loop. **A:** I created a structured coding exercise with a rubric covering React, TypeScript, accessibility, performance and communication; trained three interviewers; introduced a candidate feedback form; and reviewed the loop for bias (consistent questions, evidence-based notes, no culture-fit guesswork). I also mentored candidates from underrepresented groups through a meetup. **R:** We interviewed 30+ candidates, improved interviewer consistency, and reduced offer-decline due to process confusion; two hires became strong contributors. **L:** Structured rubrics and interviewer training improve both fairness and signal; I'd add a work-sample option earlier."

**Follow-ups:** How do you avoid bias? What do you look for? How do you give candidate feedback?

### 2.4 More behavioural questions to rehearse

- Tell me about yourself.
- Why Tesco? Why this role?
- Why are you leaving your current role?
- What are your strengths and weaknesses?
- Describe a time you had to make a decision with incomplete information.
- Describe a time you had conflicting priorities.
- Describe a time you simplified something complex.
- Describe a time you pushed back on a bad technical decision.
- Describe a time you had to influence without authority.
- Describe a time you received difficult feedback.
- Describe a time you gave difficult feedback.
- Describe a time you dealt with an underperforming teammate.
- Describe a time you improved a process.
- Describe a time you had to learn a new technology quickly.
- Describe a time you balanced quality with speed.
- Describe a time you owned a problem outside your area.
- Describe a time you anticipated a future problem and acted on it.
- How do you keep your technical skills current?
- How do you approach code reviews?
- How do you make time for mentoring while delivering?
- What does "raising the bar" mean to you?

### 2.5 Tesco values and purpose

Tesco's purpose is **"to serve our customers, communities and planet a little better every day"** — "Every Little Helps". The JD also emphasises inclusion, fairness, treating people how they want to be treated, and a Disability Confident Committed employer.

Use this in answers, genuinely:

- **Customer:** connect technical decisions to customer outcomes (speed, accessibility, availability, trust).
- **Community/planet:** efficient code and caching reduce energy/cost; accessibility expands who can shop; inclusive design.
- **One team:** influence across teams, shared standards, no blame in incidents.
- **Ownership:** you own outcomes end-to-end, including production.
- **Inclusion:** accessible products, inclusive hiring, psychological safety, diverse perspectives.
- **Integrity:** security, privacy, honest reporting of risks and slippage.

**"Why Tesco?" sample:**

> "Tesco serves millions of customers every week, and the product page or basket is where that relationship happens. I want my engineering work to be measured by customer outcomes — fast, accessible, reliable shopping — at a scale where architecture really matters. This role combines React 19/RSC, micro frontends and a design system, and it explicitly expects technical leadership, mentoring and hiring. That's the scope I want: close enough to the code to raise the bar, and broad enough to influence across teams. Tesco's 'Every Little Helps' purpose and the emphasis on inclusion also fit how I like to work."

### 2.6 Questions to ask in behavioural rounds

- What does the team's roadmap look like for the next 12 months?
- How does the team balance platform work with feature delivery?
- What's the biggest challenge in the first 90 days for this role?
- How do engineers get feedback and grow at SDE III?
- How do you make decisions when teams disagree?
- How does the team measure success for customer experience?
- What would make you say this hire was a success a year from now?

### 2.7 Behavioural rapid-fire

- **Tell me about yourself:** 60-second intro, current role, signature achievement with numbers, why this role.
- **Why Tesco:** purpose + scale + tech + leadership scope + inclusion. Don't say "brand name" or "salary".
- **Weakness:** a real weakness with a concrete improvement and evidence; not a humblebrag.
- **Conflict:** show curiosity, data, options, respect; outcome; relationship preserved.
- **Failure:** own it, show early communication, remediation, systemic fix, learning.
- **Prioritisation:** impact vs effort/risk, customer value, dependencies, stakeholder alignment; show an example.
- **Ambiguity:** clarify goals, make assumptions explicit, small experiments, communicate, iterate.
- **Influence without authority:** data, prototype, RFC, allies, shared goals; example.
- **Mentoring:** real ownership, feedback, pairing, measuring growth.
- **Hiring:** structured rubric, evidence, bias mitigation, candidate care.
- **Technical leadership:** design reviews, RFCs, standards, guilds, coaching, hiring; scope beyond team.
- **What would you do differently:** honest reflection; shows learning.

---

# 08 — Last-Minute Cheat Sheet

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
- [ ] Prepare 3 questions for each interviewer (see `00-start.md`).
- [ ] Check camera/mic/internet/backup hotspot; quiet room; water; notepad.
- [ ] Confirm time/timezone/link; join 5 minutes early.
- [ ] Sleep. Do not cram a new topic the night before.

**During the interview:** clarify, think aloud, state assumptions, name trade-offs, use numbers, be honest, and close the loop. You are being assessed as a senior engineer — how you reason matters more than remembering a definition.
