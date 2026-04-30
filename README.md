# prospect-hunter

**Version**: 5.0  
**Author**: Generated with skill-creator  
**Last updated**: 2026-04-30

---

## What it does

`prospect-hunter` is a Claude skill that delivers a full go-to-market intelligence report from a single URL or product description.

**One input → one report containing:**
- 🔍 Honest product critique (strengths, blind spots, positioning gap)
- ⚔️ Competitive landscape (4–6 competitors with vulnerabilities)
- 🎯 Ideal Customer Profile — ICP (company profile, buyer persona, trigger events, anti-ICP)
- 📋 Prioritized prospect list (15–30 companies + named contacts)
- 🚀 Where to start (quick wins, outreach angle, channel, red flags)

---

## Trigger phrases

The skill activates when a user:

- Shares a URL or product description with commercial intent
- Says *"find me leads / clients / customers"*, *"who should I sell to"*, *"help me prospect"*
- Asks for an ICP, target market, outreach list, or pipeline
- Mentions *"cold email"*, *"go-to-market"*, *"sales strategy"*, *"market fit"*
- Asks *"where should I start"* after describing a product or startup

**Does NOT trigger** on a bare URL with no commercial context.

---

## Supported use cases

| Dimension | Coverage |
|---|---|
| Deal type | B2B, B2C, B2B2C |
| Markets | Global — with specific localization support for MENA, SE Asia, LatAm, Africa |
| Stage | Pre-launch (validation sprint mode) → scaling |
| User profiles | Founder, Sales rep/BDR, Marketer/Growth |

---

## Tools used

| Tool | Purpose |
|---|---|
| `web_fetch` | Read product page / landing page |
| `web_search` | Competitor research, market signals |
| **Vibe Prospecting** | Find and enrich target companies + contacts |
| **Indeed** | Hiring signals (buying intent proxy) |
| **Bigdata.com** | Company financials, industry market size |

---

## Key design decisions

### Neurodivergent-friendly interaction
- One question at a time, with options offered (not open fields)
- Explicit progress announcements at each phase
- Mandatory confirmation step before research starts
- Modular delivery: user chooses full report or section by section
- No jargon without inline definition

### ICP validation gate
Before writing the prospect list, every company is checked against 5 ICP criteria. Any row matching fewer than 3 is removed. The list is never padded with off-ICP names.

### Vibe Prospecting is mandatory (not optional)
`web_search` builds the long list. Vibe Prospecting (`fetch-entities` → `enrich-business` → `enrich-prospects`) provides contact data. Both are required for a complete report.

### Non-Western market localization
For MENA, SE Asia, Africa, and LatAm targets, an additional qualification question captures local constraints: language, Sharia compliance, regional regulations (DFSA, FSRA, MAS), cultural norms.

### Pre-PMF mode
Automatically triggered when the user declares "zero clients" or "first clients" in the target market. Reframes the output as a validation sprint: smaller list, discovery questions instead of outreach templates, learning-first framing.

---

## File structure

```
prospect-hunter/
├── SKILL.md      ← skill instructions (loaded by Claude at runtime)
└── README.md     ← this file (for humans and Git)
```

---

## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026-04-30 | Initial draft |
| 2.0 | 2026-04-30 | Fixed B2C variant, Vibe Prospecting chain, LinkedIn removed, sources section |
| 3.0 | 2026-04-30 | Neurodivergent-friendly rules, TL;DR, jargon definitions, progress announcements |
| 4.0 | 2026-04-30 | One question at a time, answer acknowledgement |
| 5.0 | 2026-04-30 | ICP validation gate, Vibe mandatory, no citations in tables, MENA localization question, stage nuance in qualification, modular delivery enforced |

---

## Usage example

```
User: find me prospects for https://your-company.com/ in MENA
```

Claude reads the site, asks 4 questions one by one (geography → size → buyer → stage), confirms understanding, runs 5+ searches + Vibe Prospecting, then delivers the full report.
