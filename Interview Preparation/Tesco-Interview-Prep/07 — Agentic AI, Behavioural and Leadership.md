# 07 — Agentic AI, Behavioural and Leadership

> [← Back to index](../../Tesco-Interview-Prep.md)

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

---

**Previous:** [06 — System Design and Coding Exercises](06%20—%20System%20Design%20and%20Coding%20Exercises.md) · **Next:** [08 — Last-Minute Cheat Sheet](08%20—%20Last-Minute%20Cheat%20Sheet.md) · [Index](../../Tesco-Interview-Prep.md)
