---
tags:
  - interview
  - frontend
  - react
  - tesco
role: Software Development Engineer III (React Web Developer)
company: Tesco Technology
location: Bengaluru
experience: 15+ years
interview_date: 2026-12-30
status: preparing
updated: 2026-12-17
---

# Tesco — SDE III (React Web Developer) Interview Prep

> [!NOTE] <!--easygit-callout:original=info,collapse=--> At a glance
> - **Interview date:** Wednesday, **30 December 2026**
> - **Role:** SDE III — React Web Developer (Senior IC + technical leadership)
> - **Stack:** React 19 + TypeScript + React Server Components + Micro Front Ends
> - **Location:** Tesco Bengaluru (hybrid — 60% in office)
> - **Profile fit:** 15+ yrs enterprise frontend architecture, design systems, accessibility, agentic AI (Claude Code/Copilot); MobX + Redux/Redux-Saga background
> - **Study notebook:** [Tesco Frontend Interview Prep (SDE-3) — NotebookLM](https://notebook.google.com/notebook/9ede85c4-d85e-49e9-9955-e1a51310b0dd)

> [!TIP] <!--easygit-callout:original=tip,collapse=--> The real JD is NOT the generic React boilerplate
> The actual JD is React 19 + **React Server Components** + **Micro Front Ends**, with **Agentic AI (Claude Code / OpenCode / Tabnine)**, **95+ Lighthouse**, **Core Web Vitals**, **Autocannon/SlapperX** load testing, and heavy **accessibility tooling**. See §0 below — this is what will drive the technical deep-dive.

---

## 0. The Actual JD — What They Really Want

> As a SDE III you are a **Senior Individual Contributor** with proven technical depth/breadth, playing an active role in **technical leadership** across teams. You own product development in your domain, **coach/mentor** colleagues, and **interview/hire** new colleagues. "My impact reaches beyond my immediate team."

**Headline requirement:** React Web Developer with strong **React 19 + TypeScript** expertise, using **React Server Components**, building **Micro Front End** web apps for **4 main viewports**, aligned to the **Tesco Digital Design System**.

### Key responsibilities
- Design, develop, maintain web apps using **React 19 across 4 viewports**
- Use **Agentic AI** (spec, skills, agents) to do **50% of work** across development, documentation, testing
- Collaborate with EMs, PMs, UI/UX, Backend devs
- Optimize for speed & scalability; build **accessible & secure** apps
- Clean, maintainable, reusable code; debug across web & mobile
- Integrate APIs & third-party libraries

### Technical skills checklist (from the JD)
**React / architecture**
- [ ] 4+ yrs Micro Front Ends with React; React Hooks, Lifecycle, **Server Components**
- [ ] Large-scale UI system design
- [ ] **UI polyglot** — server-side (SSR) + client-side (CSR) systems
- [ ] Component Libraries
- [ ] DOM, Virtual DOM, advanced DOM/VDOM manipulation
- [ ] NodeJS modules + **GraphQL/REST** APIs + Middleware/**Axios**
- [ ] React Principles, Hooks, Context API, **Presentation vs Container** components
- [ ] JavaScript + **TypeScript** (ES6+)

**State & data**
- [ ] Caching concepts (and how to achieve it)
- [ ] **Zustand, Redux Toolkit** (JD names these — bridge from your Redux/Redux-Saga + MobX)

**AI / agentic**
- [ ] **Agentic AI** — spec, skills, agents for 50% of dev/docs/testing
- [ ] **OpenCode, ClaudeCode, Tabnine**

**Performance**
- [ ] Determining **production performance baselines**
- [ ] **SlapperX, Autocannon** (load/performance baselining tools)
- [ ] **Core Web Vitals — LCP, INP, CLS**
- [ ] **95+ Google Lighthouse** score (consistent)

**CSS / accessibility / testing**
- [ ] **Flexbox + CSS Grid** systems; SASS/LESS
- [ ] **WCAG Accessibility AA** standards
- [ ] **Jest, Playwright, React Testing Library** — 90% coverage
- [ ] **Percy** (visual testing)
- [ ] **Evinced, Wave, Lighthouse, VoiceOver, NVDA** (a11y testing)

**Tooling / process**
- [ ] npm, **Webpack/Babel**; **ESLint** for React
- [ ] Git, GitHub, **CI pipelines**; **SEO** + **CSP**
- [ ] **Figma**
- [ ] Agile — Scrum/Kanban, JIRA, Confluence, EPICS/Stories/Tasks/Acceptance Criteria

**Qualifications:** 8+ yrs as Software UI Engineer in Enterprise/Product companies; BSc/MSc CS.

---

## 1. JD ↔ Resume Gap Analysis

### AI gaps (position honestly)
- **Sharpen:** JD asks for Agentic AI using specs/skills/agents for 50% of dev + documentation + testing (naming **Claude Code**). Your Chase bullet mentions "custom AI agents, instruction sets, agentic coding automations" — strong, but missing **spec-driven development**, **documentation automation**, and **AI-assisted test generation** with human review.
- **Suggested phrasing:** *"Architected spec-driven agentic coding workflows using Claude Code and GitHub Copilot — leveraging custom instruction sets and reusable agent skills to accelerate feature scaffolding, documentation, and automated test generation under strict human code review."*
- **Scope carefully (risky over-claims):** `RAG` and `MCP` are listed as headline skills but may not be defensible if grilled on chunking/embedding or MCP server internals. Trim or move to "personal exploration."

### Other technical gaps (resume vs JD)
- **React 19 / RSC / SSR:** resume says "React" generically — no React 19, RSC, or SSR/CSR polyglot mention.
- **Unit & visual testing:** has Playwright + "Automated UI Testing", but missing **Jest, RTL, 90% coverage, Percy**.
- **State:** has Redux + Redux-Saga (good bridge); JD wants **Zustand + Redux Toolkit**.
- **Performance:** missing **Core Web Vitals, 95+ Lighthouse, Node BFF/HTTP caching, Autocannon/SlapperX**.
- **A11y / security / tooling:** "accessibility compliance" without naming **WCAG 2.1 AA, VoiceOver, NVDA, Wave/Evinced, CSP, SEO, GraphQL, CSS Grid/Flexbox, ESLint**.

---

## 2. Interview Process

Loop is typically **4–5 rounds, 3–6 weeks** (reports of slow scheduling). Frontend-specific reports: **2 technical rounds (~1.5 hrs each) + 1 hiring-manager round**, or **coding → system design → leadership → HM**.

| # | Round | Duration | Notes |
|---|---|---|---|
| 1 | Recruiter screen | ~30 min | Motivation to move, salary, previews the loop |
| 2 | Coding / machine-coding | 60–90 min | Live IDE, **TDD-heavy**, practical (not hard LeetCode) |
| 3 | System design / HLD | 1–1.5 hrs | One product, deep follow-ups — **most-failed round for SDE III** |
| 4 | Leadership / behavioural | ~1 hr | Scenario-based, STAR — genuinely eliminatory at Tesco |
| 5 | Hiring manager | ~1 hr | Resume/architecture deep-dive, sometimes "team matching" |

> [!WARNING] <!--easygit-callout:original=warning,collapse=--> Watch out
> - **Down-leveling is common** — SDE III → SDE II, usually due to weak system design. The managerial round is explicitly used to "eliminate/downgrade."
> - **TDD is non-negotiable** — write tests *first* in the IDE.
> - A weak coding round can trigger a **1.5-hr "bar-raiser" re-test** instead of rejection.

---

## 3. Exact Coding / Machine-Coding Problems

### 3.1 Product keyword search (exact statement, SDE 3, 9 yrs)
> Return every product whose **name contains all the words** a shopper typed. **Case-insensitive**; multi-word query matches regardless of word order or extra words in between. `"Chocolate Milk"` matches `"Nandini Chocolate Milk"`, `"Milk Chocolate"`, `"Chocolate Milk"` — **but NOT** `"Milky Way Chocolate Bar"`. Return `id` + `name`; handle all edge cases.

- It's **substring-of-each-token** matching (each typed word must appear as a substring in the name), *not* whole-word/prefix.
- Edge cases: empty query, empty catalogue, punctuation, duplicate words, case/Unicode.

### 3.2 Search + product display page (TDD) — most-reported frontend prompt
> Given an API returning `{ id, name, price, title, image }`, build a **search-based product display page** with React hooks using a **TDD approach** (tests first). Heavy scoring on **custom hooks** and **code optimization**.

- Expect: `useFetch` / `useDebounce` / `useSearch` custom-hook split, debounced input, loading/error/empty states, `useMemo`/`useCallback`/`React.memo`.

### 3.3 Implement `Array.prototype.reduce` from scratch (live)
Also reported: implement `map` live, and polyfills generally (`bind`, `filter`, `Promise.all`/`Promise.any`).

### 3.4 JD-specific polyfills (from your Gemini study plan)
- **`JSON.stringify`** with circular references, edge types
- **`Promise.all`** / **`Promise.race`** (incl. timeout via `AbortController` + `clearTimeout`)
- **debounce** with `AbortController` cancellation

### 3.5 Hashtag extraction in linear time
> Extract hashtags from a list of lists of sentences in **O(n)**, after first giving an O(n log n) solution.

### 3.6 SOLID violation
> Point out which SOLID rule a subclass breaks and fix it. (Also: "explain Liskov Substitution Principle using React components.")

### 3.7 Class design that must run (SDE-3 discriminator)
> Build a **rule-driven job that deletes inactive users after a configurable period** (GDPR-compliance) — implement several methods with extensible interfaces/classes.

- Graded on: extensible class design, simple data structures, **code that actually runs**.
- Rejection example: date parsing failed at runtime → know `Date` / `Intl.DateTimeFormat` / dayjs / date-fns semantics cold.

### 3.8 Express analytics dashboard (reported; may surface in design round)
> `GET /api/dashboard` fetches **3 upstream services concurrently** (one JSON, one XML, one flaky/partial), normalizes formats, tolerates failures, returns an aggregated summary **within a 300 ms budget**. Shape: `summary` (activeUsers, revenueTotal, conversionRate, inventoryAlerts) + per-service `complete` flags + `servicesResponded/servicesFailed/responseTime`.

---

## 4. JavaScript / React / TypeScript Questions

> [!NOTE] <!--easygit-callout:original=note,collapse=--> Source caveat
> Some React/TS questions below are from an editorial aggregate, not a confirmed Tesco transcript. **Bold** = confirmed across multiple Tesco reports.

**JavaScript**
- **Closures, prototypes, hoisting, `this`, event loop**
- **Promises vs observables**, async patterns
- **Async timeout semantics** — no built-in max wait; `Promise.race` doesn't cancel the loser; rejection doesn't stop background work; explicit cleanup for file streams / `ffmpeg` via `AbortSignal`
- **"What happens when you type a URL into the browser?"**
- **Node.js internals, npm**
- `forEach` vs `map` differences
- Implement `map` (live) · implement `reduce` (live) · polyfills

**React**
- **How to coordinate several `setState` updates** (functional updaters, batching)
- **What happens to a component during a re-render** (render → reconcile → commit)
- **React 18 vs React 19 — batching, Fiber, Server Components, `"use client"` boundaries**
- What is Redux middleware and why is it needed?
- What is `dispatch` used for in React Redux?
- State management: **Zustand vs Redux Toolkit vs MobX vs Context** — when to use each
- Re-render control: `memo` / `useMemo` / `useCallback`, key stability, stale closures / race conditions

**TypeScript**
- `interface` vs `type` — differences and when to use each

**Testing / architecture**
- How to test React components without starting the whole project (Jest + RTL)
- Design application architecture using SOLID principles
- **How do you review code** (they ask this in the coding round)
- How to prevent a cache from overflowing (LRU, TTL eviction)

---

## 5. System Design Prompts

| Prompt | Reported for |
|---|---|
| **Design amazon.com** | SDE III **frontend** specifically |
| **Top K products** for the Tesco website | SDE III |
| **Railway booking platform** — search, booking, reminders, live tracking, payments | SDE III (Oct 2026) |
| **IRCTC-style booking** (concurrency) | SDE III |
| **Design a site like Reddit** | Feb 2025 |
| Real-time analytics dashboard | SDE II/III |
| E-commerce LLD / Clubcard loyalty system | mixed |

- **Most-failed round for SDE III.** Grading: agree feature priority in first minutes → nail core flows (esp. **booking concurrency**) → depth on follow-ups. Railway candidate ran out of time.
- **JD-relevant:** sketch an end-to-end e-commerce **Gift Card / Checkout** frontend architecture; Node.js BFF/CDN caching.
- "Design amazon.com" → answer **frontend-first**: component architecture, micro-frontend boundaries (Module Federation vs versioned packages), state management, caching/CDN, performance (bundle, lazy loading, Core Web Vitals), SSR vs CSR vs SSG.

---

## 6. Behavioural / Leadership Questions (STAR, ~45–60 min)

- **How did you handle a disagreement within your team?**
- Tell me about a **conflict** you handled
- Tell me about a **missed deadline**
- A **client/stakeholder with unrealistic timelines**
- Your **proudest moment**
- A time you **challenged the status quo**
- **Leadership situations expected of an SDE-3** — mentoring, leading without authority, interviewing/hiring
- Walk me through your **current project, your role, and how you review code**

> [!WARNING] <!--easygit-callout:original=warning,collapse=--> This round is eliminatory and used to down-level. Have 4–5 tight STAR stories ready.

**STAR story bank (draft):**
- Mouser Electronics **UVG strangler-fig migration** (architecture, incremental migration)
- JPMorgan Chase **architecture / accessibility** (within NDA boundaries)
- Mentoring & hiring (capability building — matches JD "coaching/mentoring, interviewing")
- Spec-driven **Claude Code / Copilot** workflow (agentic AI story)

---

## 7. What Gets Candidates Rejected

1. **Missing an edge case** the interviewer expected (top coding-round rejection).
2. **Code that doesn't run** — class-design round; runtime failure = reject.
3. **Not finishing core flows** in the 60-min system-design round.
4. **Staying too high-level** in a design round where code was expected — ask "do you want code here too?".
5. **Weak system design** → classic SDE III → SDE II down-level.

---

## 8. Dated Study Roadmap (Dec 14 → 30)

> Aim for **60–90 min on weekday evenings, 2–3 hrs on weekends**.

| Phase | Dates | Focus |
|---|---|---|
| 1 | Dec 14–16 | Core JS + TDD + React 19 — `JSON.stringify` (circular refs), `Promise.all`, debounce + `AbortController`; 2 TDD React machine-coding (product search + cart) with Jest/RTL; React 19 RSC vs `"use client"` |
| 2 | Dec 17–20 | State + MFEs + design systems — Zustand vs Redux Toolkit vs MobX; MFE isolation (Module Federation vs versioned packages); 4-viewport Flexbox/Grid/SASS; WCAG AA (VoiceOver/NVDA); Percy |
| 3 | Dec 21–23 | Performance + security + system design — Core Web Vitals (LCP/INP/CLS), 95+ Lighthouse; Node BFF/CDN caching; Autocannon/SlapperX; CSP nonces; SEO; e-commerce Gift Card/Checkout architecture |
| 4 | Dec 24–27 | STAR stories + agentic AI + mocks — lock 4–5 STAR; Claude Code/Copilot workflow story; 2 timed mocks (1 coding, 1 system design) |
| 5 | Dec 28–29 | Final polish + rest — revisit weak spots only; rehearse UVG architecture walkthrough; verify local IDE/Jest setup; sleep |
| — | **Dec 30** | **Interview day** — modular unit-tested code in tech rounds, explicit trade-offs in design, cross-team ownership in behavioural |

---

## 9. Prep Checklist

**Machine coding**
- [ ] Search + product-display page (hooks + TDD) with Jest + RTL — twice
- [ ] `reduce` / `map` / `bind` / `debounce` / `Promise.all` polyfills — cold
- [ ] `JSON.stringify` with circular refs
- [ ] Keyword-search edge cases (substring-per-token, case, order-independence)

**JD deep-dives**
- [ ] React 19 Server Components vs `"use client"` boundaries
- [ ] Zustand vs Redux Toolkit vs MobX comparison
- [ ] Micro-frontend isolation (Module Federation vs versioned packages)
- [ ] Core Web Vitals (LCP, INP, CLS) + 95+ Lighthouse
- [ ] Autocannon / SlapperX load-testing metrics
- [ ] WCAG AA + VoiceOver/NVDA/Wave/Evinced + Percy
- [ ] CSP nonces, SEO, GraphQL, ESLint, CSS Grid/Flexbox, SASS/LESS

**System design**
- [ ] "Design amazon.com" — frontend-first, with performance story
- [ ] "Top K products" for Tesco website
- [ ] Railway/IRCTC booking — concurrency handling
- [ ] E-commerce Gift Card / Checkout architecture

**Fundamentals**
- [ ] Event loop, closures, prototypes, hoisting, `this`
- [ ] Promises vs observables; async timeout/AbortController semantics
- [ ] React 18/19 batching / Fiber / reconciliation / RSC
- [ ] Redux middleware + `dispatch` + state-management trade-offs
- [ ] TS `interface` vs `type`

**Behavioural**
- [ ] 4–5 STAR stories mapped to §6 (UVG migration, Chase a11y/architecture, mentoring, Claude Code)
- [ ] "Current project + code review" walkthrough

**Resume / positioning**
- [ ] Add React 19/RSC/SSR, Jest/RTL/Percy, Zustand/RTK, CWV/Lighthouse, WCAG tooling keywords
- [ ] Trim or re-scope RAG/MCP to "personal exploration"
- [ ] Add spec-driven agentic AI phrasing (see §1)

**Misc**
- [ ] Date/time APIs (runnable class code)
- [ ] Ask recruiter: which level is the loop calibrated for? (down-level risk)

---

## 10. Sources

- [Tesco Frontend Interview Prep (SDE-3) — NotebookLM](https://notebook.google.com/notebook/9ede85c4-d85e-49e9-9955-e1a51310b0dd)
- [LeetCode Discuss — SDE3 Frontend](https://leetcode.com/discuss/post/6347524/tesco-sde3frontend-interview-by-anonymou-fd3p/)
- [LeetCode Discuss — TESCO keyword search](https://leetcode.com/discuss/post/8440576/tesco-by-anonymous_user-et19/)
- [Curebugs — Tesco interview process](https://curebugs.com/interview-process/tesco)
- [Interviewexperiences.in — analytics dashboard](https://interviewexperiences.in/experience/tesco/tesco-interview-experience)
- [Prachub — Tesco SWE interview](https://prachub.com/interview-experiences/tesco-software-engineer-interview-on-javascript-tdd-and-system-design-21246)
- [Interview Boost — Tesco questions](https://interview-boost.site/questions/company/tesco?page=1)
- [UIRound — Tesco Technology guide](https://uiround.com/companies/tesco-technology)
- [Jointaro — UI Engineer (Feb 2025)](https://www.jointaro.com/interviews/companies/tesco/experiences/ui-engineer-bengaluru-karnataka-february-1-2025-no-offer-positive-27e7f0bf/)
- [Jointaro — Senior Frontend (Jan 2025)](https://www.jointaro.com/interviews/companies/tesco/experiences/senior-frontend-engineer-bengaluru-karnataka-january-1-2025-no-offer-neutral-b2f7f3b5/)
- [Dataford — Tesco Frontend guide](https://dataford.io/interview-guides/tesco/frontend-engineer)
- [AmbitionBox — Tesco Frontend Developer](https://www.ambitionbox.com/interviews/tesco-interview-questions/front-end-developer)
