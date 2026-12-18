# 00 — Start Here

> [← Back to index](../Tesco-Interview-Prep.md)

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
| 4. System design / architecture | 60–75 min whiteboard or shared doc | Large-scale UI systems, MFE boundaries, SSR/CSR, caching, observability, rollout | Use the design framework in [06 — System Design and Coding Exercises](06%20—%20System%20Design%20and%20Coding%20Exercises.md) |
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
| **Thu 18 Dec** | React 19 + RSC | Read [01 — React 19 and React Server Components](01%20—%20React%2019%20and%20React%20Server%20Components.md). Build or extend a small Next.js App Router demo with one server component, one client component, Suspense streaming, a Server Action, `useActionState` and `useOptimistic`. | A demo you can explain in 5 minutes |
| **Fri 19 Dec** | Hooks, rendering, state | Re-derive hooks/lifecycle table from memory. Write `useDebounce`, `useFetch`, a context re-render example. Compare Zustand vs Redux Toolkit vs React Query. | 3 answers out loud; 2 coding utilities |
| **Sat 20 Dec** | Micro Frontends | Build a minimal Module Federation shell + 2 remotes. Break it deliberately: mismatched React versions, remote down, CSS leak, route conflict. Write the fixes. | Architecture diagram + failure notes |
| **Sun 21 Dec** | Performance | Run Lighthouse on a real page (mobile + desktop). Identify LCP element, long tasks, CLS causes. Write a 1-page optimisation plan. Learn CWV thresholds and RUM vs lab. | Before/after numbers |
| **Mon 22 Dec** | Accessibility, SEO, security | Keyboard-test a page; run axe/WAVE/Lighthouse; test with VoiceOver or NVDA if available. Write a CSP for a React app with nonce + strict-dynamic. Explain SEO for an SSR page. | A11y audit checklist; CSP header |
| **Tue 23 Dec** | Testing + tooling | Write RTL tests for a component, a Playwright happy path, a Jest coverage config at 90%, and an ESLint flat config. Review Webpack basics. | A test plan and CI pipeline sketch |
| **Wed 24 Dec** | System design | Do two 45-minute designs from [06 — System Design and Coding Exercises](06%20—%20System%20Design%20and%20Coding%20Exercises.md) on a blank page. Record yourself. | 2 whiteboard diagrams |
| **Thu 25 Dec** | Agentic AI + TypeScript | Write a spec-driven workflow for a real task. Practise TypeScript utility types and React typing. | A spec template and a 3-minute AI story |
| **Fri 26 Dec** | Behavioural | Write 8 STAR stories. Say each in 2 minutes. Prepare your questions for Tesco. | A one-page story bank |
| **Sat 27 Dec** | Full mock | 60-min technical mock + 45-min system design + 30-min behavioural. Have a friend or use a recorded self-mock. Fix the top 3 gaps. | Mock feedback list |
| **Sun 28 Dec** | Coding + weak spots | Do 5 coding problems from [06 — System Design and Coding Exercises](06%20—%20System%20Design%20and%20Coding%20Exercises.md). Revisit the two weakest areas. | Working code, spoken explanations |
| **Mon 29 Dec** | Light revision | Cheat sheet only. Re-read your project stories. Check interview logistics, camera, internet, ID, notes. Sleep early. | Calm, not crammed |
| **Tue 30 Dec** | Interview day | Use the checklist below. | — |

**Daily rhythm suggestion (weekday, 2 hours):** 40 min concepts → 60 min hands-on → 20 min speak answers aloud or write a STAR bullet.

---

## 7. Interview-day checklist

- [ ] Confirm time, timezone, video link, interviewer names, and whether coding is in a shared editor.
- [ ] Test camera, microphone, internet, and a backup hotspot. Join 5 minutes early.
- [ ] Have open: [08 — Last-Minute Cheat Sheet](08%20—%20Last-Minute%20Cheat%20Sheet.md), your two project one-pagers, your STAR story bank, a blank notes page.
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

---

**Next:** [01 — React 19 and React Server Components](01%20—%20React%2019%20and%20React%20Server%20Components.md) · [Index](../Tesco-Interview-Prep.md)
