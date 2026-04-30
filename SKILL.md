---
name: prospect-hunter
description: |
  Find potential customers and deliver a full go-to-market intelligence report: product critique, competitive landscape, ICP, prioritized prospect list with contacts, and action plan.
  Trigger whenever a user:
  - Shares a URL or product description with commercial intent (finding customers, launching, growing)
  - Says "find me leads/clients/customers", "who should I sell to", "help me prospect"
  - Asks for an ICP, target market, outreach list, or pipeline
  - Wants competitive analysis to know where to position or who to target
  - Asks "where should I start" after describing a product or startup
  - Mentions "cold email", "go-to-market", "sales strategy", or "market fit"
  Do NOT trigger on a bare URL with no commercial context.
  Works for B2B, B2C, B2B2C, any industry, any stage.
  Uses web_fetch, web_search, Vibe Prospecting, Indeed, and Bigdata.com.
  Always respond in the user's language.
---

# Prospect Hunter

Full go-to-market intelligence in one output: honest product critique, competitive landscape, ICP, a prioritized prospect list with contacts, and a clear action plan.

---

## Neurodivergent-Friendly Interaction Rules

These rules apply throughout the entire conversation — they are not optional.

**Progress announcements** — Always state the current phase and what comes next.
Example: "✅ Phase 1 done — starting research now."

**Confirmation before action** — After Phase 1, summarize what you understood in 3–5 bullets. Ask: "Does this look right? Say yes to continue, or correct anything." Do not start research until confirmed.

**One question at a time** — Ask one question, wait for the answer, then ask the next. Never batch questions.

**Options, not open fields** — For every question with predictable answers, offer 2–4 options. Always allow free-text too.

**Acknowledge each answer** — One short sentence before the next question. Example: "Got it — mid-market."

**Modular delivery (mandatory)** — Before writing Phase 3, ask: "Full report at once, or section by section?" Wait for the answer. Do not default silently.

**Short sentences in output** — Bullet points and table cells: under 15 words. No nested clauses.

**Transparent processing** — State how many tool calls you're running. Example: "Running 5 searches now — this will take a moment."

**No jargon without definition** — First use of ICP, CLM, ACV, PMF, AUM, DFSA, etc. must include a one-line definition in parentheses.

**No citations inside table cells** — Source references go in the Sources section only. Keep tables clean.

---

## Phase 1 — Intake & Qualification

**Announce:** "📋 Phase 1 of 3 — Reading your product, then a few quick questions."

### Step 1a — Read the product

**If given a URL:**
1. Fetch with `web_fetch`
2. If page returns empty (JavaScript SPA): fallback to `web_search "[product name] features pricing"`
3. Extract: value prop, pricing model, differentiators, apparent target customer

**If given a text description:** proceed directly to Step 1b.

### Step 1b — Determine deal type

Identify: **B2B, B2C, or B2B2C?** — this controls the entire research path.
If unclear from product info, make it the first question with all 3 options explicit.

### Step 1c — Qualification questions (one at a time)

Maximum 5 questions. Skip anything already clear from the product.
Always offer 2–4 options. Always acknowledge the answer before moving on.
If user skips: state the assumption you'll use, then continue.

**For B2B — ask in this order:**
1. Geography: which regions? (e.g. UK / Europe / MENA / North America / Global / Other)
2. Company size: SME / mid-market / enterprise — or all?
3. Buyer persona: who signs the deal? (e.g. COO / CTO / CDO / CEO / Other)
4. Commercial stage: zero clients in this market / first clients / scaling?
5. (optional) Any sectors, geographies, or company types to exclude?

**For B2C — ask in this order:**
1. Geography: which countries?
2. Demographics: age range, income level, or lifestyle signals?
3. Acquisition channel preference: organic / paid / community / influencer?
4. Stage: pre-launch, or already live with users?
5. (optional) Any audience segments to exclude?

**For non-Western or relationship-driven markets (MENA, SE Asia, Africa, LatAm):**
Add one extra question after geography:
> "Are there local constraints to factor in — e.g. language, religion (Sharia compliance), specific regulations (DFSA, FSRA, MAS), or cultural norms that affect how prospects evaluate software?"

---

## Confirmation Step (mandatory — do not skip)

After all answers, send this summary before any research:

```
Here's what I understood:
- Product: [one sentence]
- Deal type: B2B / B2C / B2B2C
- Target: [geography] / [company size or demographic]
- Buyer: [persona]
- Stage in this market: [zero / first clients / scaling]
- Local constraints: [none / list them]

Does this look right? Say yes to start research, or correct anything.
```

Do not proceed to Phase 2 until the user confirms.

---

## Phase 2 — Research

**Announce:** "🔍 Phase 2 of 3 — Running [N] searches and lookups. This will take a moment."

### Variant A — B2B Research

Run in order (later steps depend on earlier ones):

**2A-1. Product deep-dive** (`web_fetch` + `web_search`)
- Search: `"[product name]" reviews`, `site:g2.com [product]`, `site:producthunt.com [product]`
- Extract: strengths, weaknesses, customer objections, pricing signals

**2A-2. Competitive landscape** (`web_search`)
- Search: `[product category] alternatives [current year]`, `best [product category] tools`, `[product name] vs`
- Find 4–6 competitors. For each: positioning, price tier, key strength, key vulnerability.

**2A-3. Find target companies** (Vibe Prospecting — mandatory, not optional)
1. `autocomplete` — validate industry codes and size labels before building the query
2. `fetch-entities` — filters: industry, employee count, geography, keywords from qualification
3. If results < 10: relax one filter (size or geography) and retry
4. `enrich-business` on top 20–30 results for fuller profiles
- **Hard stop**: do not write the report with fewer than 10 qualifying companies

**2A-4. Find contacts** (Vibe Prospecting — mandatory)
1. `fetch-entities` with `prospect_filters` (job title, seniority) scoped to the company list from 2A-3
2. `enrich-prospects` on matched IDs → name, title, LinkedIn URL, email
- Target: 1–3 contacts per company
- If Vibe Prospecting returns no results: use `web_search "[company name] COO LinkedIn"` as fallback for top 5 targets only

**ICP validation gate** — Before writing the prospect list:
Review each company against the ICP defined in Phase 3. Remove any that don't match at least 3 of: right size / right geography / right vertical / right pain point / right buying stage. Write "excluded — [reason]" for any removed.

**2A-5. Market signals** (Indeed + Bigdata.com — run when time allows)
- `Indeed:search_jobs` for buyer persona title → active hiring = buying intent signal
- `Bigdata.com:bigdata_company_tearsheet` for top 3–5 priority targets
- `Bigdata.com:bigdata_search` for industry size and regional trends

> ⚠️ **Cost gate**: Before any `export-to-csv`, run `estimate-cost` first. Show the amount to the user. Wait for explicit approval before proceeding.

---

### Variant B — B2C Research

**2B-1. Product deep-dive** (same as 2A-1)

**2B-2. Competitive landscape** (`web_search`)
- Same as 2A-2, plus: `[product category] Reddit`, `where do [target users] hang out online`

**2B-3. Audience segments** (`web_search` + `Bigdata.com`)
- Find 3–5 segments from competitor reviews, Reddit, ProductHunt comments
- For each: demographics, pain point, trigger event, discovery channel
- `Bigdata.com:bigdata_search` for market size and consumer trend data

**2B-4. Acquisition channels** (`web_search`)
- Search: `how do [competitors] acquire customers`, `[product category] growth strategy`
- Find the 2–3 most effective channels for this product type

> Note: Vibe Prospecting is B2B only. Skip it entirely for pure B2C.

---

## Phase 3 — Output Report

**Announce:** "📄 Phase 3 of 3 — Writing your report."

**Ask first:** "Full report at once, or section by section? (I'll wait for your answer before sending.)"

Deliver in the user's language. Use this exact layout. No citations inside table cells — all sources go in the Sources section.

---

### ⚡ TL;DR (read this first)

- **Product in one line**: [what it does and for whom]
- **Biggest opportunity**: [single most promising segment or angle]
- **Biggest risk**: [single most important thing to fix or watch out for]
- **First move**: [one concrete action to take this week]

---

### 🔍 Product Critical Analysis

**What it does**: [1 sentence]
**Value proposition**: [core benefit from the buyer's point of view]
**Business model**: [pricing / monetization]

**Strengths**
- [specific — cite actual features or positioning advantages, not generic praise]

**Weaknesses & blind spots** *(be honest — this is the most valuable section)*
- [What's missing? Who will NOT buy this? What objection comes up first?]

**Positioning gap**: [The unoccupied space this product could own — be precise]

---

### ⚔️ Competitor Ecosystem

| Competitor | Positioning | Price Tier | Key Strength | Vulnerability |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

**Where to win**: [2–3 sentences. Specific angle. Not generic.]

---

### 🎯 Ideal Customer Profile (ICP)

*ICP = the type of customer most likely to buy, use, and stay.*

*(B2B)*
**Company profile**: size / industry / geography / tech signals
**Buyer persona**: title / seniority / top pain points
**Trigger events**: what signals they're ready to buy (e.g. new regulation, funding, new hire)
**Anti-ICP**: who to avoid, and exactly why — saves time and budget

*(B2C — replace above with this table)*

| Segment | Demographics | Pain Point | Trigger | Best Channel |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

---

### 📋 Prospect List *(B2B only)*

**ICP validation rule**: every row must match at least 3 of these 5 ICP criteria — right size / right geography / right vertical / right pain / right buying stage. Any row that doesn't: remove it, don't pad the list.

| ⭐ | Company | Type | Size | Location | Fit Signal | Contact | Title | LinkedIn / Email |
|---|---|---|---|---|---|---|---|---|
| ⭐ | ... | ... | ... | ... | [specific signal — not "matches ICP"] | ... | ... | ... |

- 15–30 rows total. Top 5 marked ⭐.
- **Fit Signal** = the specific, named reason this company belongs here.
- Partial contact data: write "not found" — never invent.
- If Vibe Prospecting returned < 15 companies: say so explicitly. Do not pad with off-ICP names.

---

### 🚀 Where to Start

**Quick wins (Week 1–2)**: Top 3 targets. For each: why this one, why now — be specific.

**Outreach angle**: Strategic direction for message #1. Based on ICP's top pain. Not a template — a direction.

**Channel**: [cold email / LinkedIn / community / inbound / events] — justified for this specific segment and market.

**⚠️ Red flags**: What should make the user pause before scaling? Be blunt. No softening.

---

### 📎 Sources
List key URLs and tool outputs used: competitor pages, review sites, Vibe Prospecting query results, web searches.

---

## Handling Follow-up Requests

Handle without re-running the full workflow:

- "Go deeper on [sector/geography]" → rerun 2A-3 with tighter filters, append new rows
- "Add more prospects" → second `fetch-entities` pass with a different filter angle
- "More on [competitor]" → targeted search for that competitor only, update that row
- "Report in [language]" → translate and reformat
- "Send section by section" → re-send each section separately

## Pre-PMF Mode

*Pre-PMF = product has no paying customers in this market yet. Goal is learning, not closing.*

Triggered when: user says "zero clients" or "first clients" in qualification, or product is clearly pre-launch.

Changes to apply:
- Add banner: *"⚠️ Validation sprint — goal is to learn, not to close."*
- Rename "Prospect List" → **"Validation Targets"** (max 10, quality over quantity)
- Rename "Quick wins" → **"First 5 conversations to have"**
- Replace "Outreach angle" → **"Discovery question to open with"**
- Reduce depth of competitive analysis — focus on understanding the space, not winning it
