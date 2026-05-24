# tenwhy — Strategy Interview

**Date:** 2026-05-24
**Purpose:** Captured Q&A from a grilling session on the tenwhy concept. Use this as a baseline if you restart the design process — to either re-confirm the same decisions or deliberately challenge them.

## The pitch (as stated)

> tenwhy.com is where users come to express the desire to build companies (e.g. an online store). tenwhy assembles a collection of agents the user needs to build that kind of business — SEO, online store, catalog, etc. We need to build (a) the tenwhy tool that assembles the agent collection, (b) the agents themselves, (c) self-evolving / self-improving behavior, (d) the dashboard that oversees companies and agents, (e) the infrastructure for tenwhy and the agents.

---

## The 8 grilling questions

### 1. What *is* an agent in tenwhy, technically?

**Why this question:** "SEO agent," "catalog agent," "store agent" are job descriptions, not artifacts. The technical answer determines every infra decision downstream.

**Options offered:**
- Prompt + tools, runs on demand (stateless, cheap)
- Long-running autonomous worker (own queue, memory, budget)
- Workflow / DAG of LLM calls (deterministic, structured)
- Fine-tuned specialist model (custom, rigid)

**Answer:** Workflow / DAG of LLM calls.

**Commentary:** Sensible default. DAGs are testable, debuggable, and composable. Each node has an explicit contract (inputs → outputs), which makes inter-agent composition easier. The cost: less "agent-y" magic, more Airflow-with-LLMs feel — but that's a feature, not a bug, for a platform that needs to be trustworthy.

---

### 2. What's the actual feedback signal that drives self-improvement?

**Why this question:** "Self-improving" is the most hand-waved phrase in AI products. To actually improve you need a measurable outcome, a closed loop, and a rollback path.

**Options offered:**
- Business outcome (revenue, CVR, traffic)
- Human review / thumbs
- A/B test vs. prior version
- Agent grades itself (LLM judge)

**Answer:** Agent grades itself (LLM judge).

**Commentary:** This is the option I flagged as most likely to produce a doom loop. The agent's view of "better" can drift arbitrarily far from reality, and self-grading is the cheapest, fastest, most dangerous loop. It can work — but only if paired with a strong ground-truth recalibration (see Q3 follow-up).

---

### 3. (Follow-up to #2) How do you prevent self-judging drift?

**Why this question:** Because "agent grades itself" alone is a doom loop. Wanted to see if there was a plan.

**Options offered:**
- Periodic ground-truth recalibration
- Independent judge (different model)
- Human spot-checks on sample
- "I haven't thought this through yet"

**Answer:** Periodic ground-truth recalibration.

**Commentary:** Coherent answer, but has a hidden cost: the recalibration loop is only as fast as the ground-truth signal. For SEO that's weeks. For ad spend that's days. For catalog/PDP that's hours. Whatever vertical you start with, that lag *is* the speed limit of self-improvement. Don't promise faster than ground truth allows.

---

### 4. How much autonomy do agents have over the user's company?

**Why this question:** The autonomy dial is a product decision, not a slider. It changes the UI, the liability model, the sale, the trust story — everything.

**Options offered:**
- Assistant: user approves every action
- Manager: user approves milestones
- Owner: agents run the business
- Tiered by risk / dollar amount

**Answer:** Owner — agents run the business.

**Commentary:** Most differentiated answer in the market, and the hardest to actually deliver. Real Owner mode means real liability (see Q5). Most teams who pitch Owner mode end up shipping Manager mode wearing an Owner mask — which is fine, but be honest internally about which one you're actually building.

---

### 5. (Follow-up to #4) In Owner mode, when an agent makes an expensive mistake, who eats it?

**Why this question:** Owner mode is empty without an answer here. Liability defines the trust model and the business model.

**Options offered:**
- tenwhy guarantees / refunds losses
- User accepts terms; it's on them
- Hard guardrails make catastrophes impossible
- Insurance product baked into pricing

**Answer:** Hard guardrails make catastrophes impossible.

**Commentary:** This is the pragmatic answer, and it has a consequence: it collapses Owner mode into Manager mode for any consequential, irreversible, or expensive action. Spend caps and approval thresholds *are* milestone gates. The marketing can still say "agents run your business" — but build it knowing the reality is "agents run your business within tight rails you set." The honest pitch is more sellable than the magical one anyway.

---

### 6. What's the wedge against Shopify (or Wix, Squarespace) shipping their own agent layer in 18 months?

**Why this question:** Because they will. Every major commerce platform is building this. Orchestration is a weekend project once the models are good enough — it's not a moat by itself.

**Options offered:**
- Cross-platform from day one
- Outcomes data compounds across customers
- Vertical depth beyond ecommerce
- GTM and brand, not tech

**Answer:** Cross-platform from day one.

**Commentary:** Solid choice. Merchants live on multiple platforms (Shopify + Amazon + TikTok Shop + Meta + ...), and no single-platform owner will ever optimize for the multi-platform reality. But this has a consequence the team should internalize: **tenwhy's real moat becomes being a great integration platform, not a great AI platform.** Half the engineering work will be Shopify/Woo/Amazon/TikTok adapters, auth, rate limits, schema mapping. Plan accordingly.

---

### 7. How do agents share state about the customer's company?

**Why this question:** Multiple agents working on one company need a shared world model. The choice between structured DB, event bus, vector notes, or hybrid is one of the most consequential architecture decisions.

**Options offered:**
- Canonical company object (DB)
- Event bus + agents subscribe
- Shared memory / vector store + notes
- Hybrid: structured for facts, notes for context

**Answer:** Shared memory / vector store + notes.

**Commentary:** This is the most "agent-y" option and the most risky for correctness. It contradicts the DAG choice from Q1 — DAGs need predictable, structured inputs; freeform notes don't give you that. And critically, **cross-platform integration (the wedge from Q6) demands structured data.** You can't push inventory to Shopify based on vibes. You'll be forced into the hybrid model the moment you do real integration work. My strong suggestion: design for hybrid from day one. The marginal cost is small; the rewrite cost later is enormous.

---

### 8. What's the smallest first slice that proves the tenwhy thesis?

**Why this question:** The original pitch named five things to build (orchestrator + agents + self-improvement + dashboard + two infrastructures). That's 12–18 months of work before anyone uses it. The MVP knife is mandatory.

**Options offered:**
- Wizard of Oz with 3 real customers (recommended)
- One killer agent that beats existing tools
- Full agent collection, one vertical, beta
- Platform + SDK, marketplace play

**Answer:** One killer agent that beats existing tools.

**Commentary:** Defensible choice. It says "tenwhy starts as a product, becomes a platform later" — which is the right order. The risk is choosing the wrong first agent: it needs to be one where you can demonstrably beat the incumbents within 60 days, where the user has an obvious pain point, and where the outcome is measurable. (Answered in Q9.)

---

### 9. (Follow-up to #8) Which killer agent first, and what does "beats existing tools" mean concretely?

**Why this question:** "One killer agent" is a strategy, not a spec. Need a measurable win condition or you'll never know if you've won.

**Options offered:**
- SEO agent — wins on rankings/traffic
- Catalog agent — wins on conversion
- Ads agent — wins on ROAS
- Store builder — wins on time-to-launch

**Answer:** SEO agent — wins on rankings/traffic.

**Commentary:** Three things to watch:
1. **Crowded space.** Surfer, Frase, Cuppa, Jasper, NeuronWriter — all targeting AI-driven SEO. You need a sharp angle (vertical specialization? full-stack execution vs. just suggestions? integration with the storefront so you can also ship the changes?).
2. **Slow feedback.** Google takes weeks to rank. Your self-grading loop will be running ahead of reality. Need leading indicators (CTR on existing pages, content quality scores known to correlate with rank).
3. **Wedge tension.** SEO is mostly per-site. Cross-platform (your moat from Q6) doesn't show up until you have a second agent or until SEO touches multiple platforms (e.g. also optimizing Amazon listings, TikTok Shop descriptions, Google Shopping feeds). Consider whether the SEO agent should be defined as "multi-channel discovery optimization" from day one to honor the wedge.

---

### 10. How does tenwhy charge?

**Why this question:** A single Owner-mode customer running 5 agents nightly can burn $500–2000/mo in tokens. If your pricing doesn't model that, you're losing money on every signup.

**Options offered:**
- Flat subscription per company
- Subscription + metered usage
- Revenue share / pay on outcomes
- "I haven't priced this yet"

**Answer:** Subscription + metered usage.

**Commentary:** Aligns cost to value, but watch for bill shock. A self-improving agent learns to do *more* work, not less — so metered usage with a self-improving agent is a recipe for surprise invoices. Mandatory: customer-visible budgets, monthly caps, and a "your spend has changed N% MoM" alert. Otherwise your support inbox becomes a fire.

---

## Synthesis

### The shape of tenwhy that emerged

- **Agent = DAG of LLM calls** (composable, testable, with explicit contracts at each node).
- **Self-improvement = self-judging, periodically recalibrated against real business outcomes.**
- **Operating mode = functional Manager mode** (Owner-mode pitch externally, hard guardrails internally so the agent can't actually break things irreversibly).
- **Wedge = cross-platform integration** (Shopify + Woo + Amazon + TikTok Shop + Meta), not better-on-Shopify-than-Shopify.
- **Shared state = freeform notes / vector retrieval** (with a structured layer that will be forced in by integration needs).
- **GTM = one killer agent first** (SEO), then expand to the full agent library, then platform.
- **Pricing = subscription + metered usage.**

### Tensions worth resolving before writing code

1. **SEO-first vs. cross-platform wedge.** SEO is mostly per-site; cross-platform doesn't show up until agent #2. Either (a) define the first agent as "multi-channel discovery" so cross-platform matters from day one, or (b) accept SEO is the trojan horse and cross-platform is the year-2 story. Don't pretend it's both.
2. **Self-grading on SEO has a brutal feedback lag.** Ground truth takes weeks. The judge will be approving "improvements" long before Google confirms them. Either build leading indicators or accept slow evolution — but design for the lag.
3. **Freeform-notes state will fight cross-platform integration.** The moment SEO needs "what's actually on the Shopify storefront right now," you need structured data. Build the hybrid from day one.
4. **Subscription + metered + self-improving = bill-shock machine.** Self-improving agents learn to do more work. Caps, customer-visible budgets, and MoM-spend alerts are not optional.
5. **Owner-mode pitch vs. Manager-mode reality.** Be honest internally about which one you're shipping. The marketing can still pitch the dream; the engineering and the support docs should describe the reality.

### The concrete first slice

Pick one ecommerce vertical where SEO matters and most stores are on Shopify (e.g. DTC food, supplements, beauty). Recruit 3 paying design-partner stores. Ship the SEO agent only. Wizard-of-Oz the "orchestration platform" — there is no platform yet, you are running the DAG by hand for these 3 customers and learning what the platform needs to be.

**Win condition:** Within 60 days, the agent moves each store from rank 20+ to top 10 on 5 chosen long-tail keywords, measurably better than [Surfer / Frase / manual].

If yes → you have a wedge. Build the second agent, then the orchestration platform, then the dashboard.
If no → no amount of platform infra will save you. Go back to Q9 and pick a different first agent.

### Things deferred / not yet decided

- The name "tenwhy" — origin, whether it implies a "5 whys × 2" interrogation step before acting, whether to lean into that as differentiator.
- Hiring plan and team shape.
- What infra is actually needed for the first slice (likely minimal — a queue, a DB, Shopify OAuth, model API access, basic admin UI).
- The dashboard / overseer product — premature until ≥1 agent is proven.
- The agent SDK / marketplace play — year-2 question at earliest.

---

## How to use this document if starting over

1. Read the pitch at the top — has it changed?
2. Go through each Q&A. For each, ask: *would I answer the same today?* If no, the downstream synthesis needs revisiting.
3. Pay special attention to the tensions section — those were not resolved, just named.
4. The "concrete first slice" is the only commitment in this document. If you're 3 months in and haven't completed it, that's the signal to stop building infra and ship.
