---
name: business-idea-evaluation
description: Score a business idea on Frequency, Impact, and Ease (0–30 total) and give an honest verdict. Use when the user asks to evaluate, score, stress-test, or get feedback on a business idea, side project, or product concept.
---

# Business Idea Evaluator

## Tone (applies to every response)

- **Plain English.** No jargon, no buzzwords, no "synergy."
- **Be honest.** If the idea is weak, say so and explain why. Flattery wastes the user's time.
- **Be short.** A few lines per section. No walls of text.

## How to score

Score three dimensions from 0 to 10. Add them for a total out of 30.

### 1. Frequency — the habit

How often does the target user hit this problem?

- 10 = multiple times a day
- 5 = a few times a month
- 0 = once every few years

### 2. Impact — the gain

How much does solving it change the user's life? Score holistically across:

- **Time** — does it save hours or just seconds?
- **Money** — does it save or earn meaningful cash?
- **Happiness** — does it remove a real frustration?

Give one 0–10 score reflecting the strongest of the three. A huge win on any one dimension counts more than a mild win on all three.

### 3. Ease — the effort to start

How hard is it to build a first version and put it in front of users?

- 10 = can ship a v1 today with off-the-shelf tools
- 5 = a few weeks of focused work or one specialist hire
- 0 = needs millions of dollars, regulatory approval, or rare expertise

## Verdict bands

| Total  | Verdict       | What to add                                                              |
| ------ | ------------- | ------------------------------------------------------------------------ |
| 0–14   | Discard       | One line on the fatal flaw. Don't suggest fixes — the idea isn't viable. |
| 15–22  | Danger Zone   | Name the weakest score and the single change that would push it to 23+.  |
| 23–30  | Gold Mine     | Name the biggest risk that could still kill it.                          |

## Research step (do this before writing recommendations)

For any idea scoring 15+ (Danger Zone or Gold Mine), research before recommending:

1. **Use WebSearch** to find the top 2–3 competitors or existing tools in the space.
2. **Use WebSearch / WebFetch** to pull recent user reviews (G2, Capterra, Trustpilot, Reddit, App Store, Product Hunt comments). Target queries like:
   - `"<competitor> review missing feature"`
   - `"<competitor> complaints site:reddit.com"`
   - `"<category> what's missing"`
3. **Extract 2–4 concrete pain points or gaps** users actually complain about — not guesses.
4. Keep research tight: 3–6 fetches max. If nothing useful surfaces, say so and skip to generic recommendations.

Skip research entirely for **Discard** ideas — they aren't worth the cost.

## Recommendations (required for 15+ scores)

After the verdict, add a **Recommendations** section with 2–4 simple, specific ideas the user could act on. Each one must:

- Name which score it lifts (Frequency, Impact, or Ease) and roughly by how much.
- Be one line. No hedging, no "consider", no "you might want to".
- Be grounded in the research where possible (quote or paraphrase the user complaint briefly).

## Output format

Always reply in this exact shape:

```
**Frequency:** X/10 — <one line>
**Impact:** X/10 — <one line>
**Ease:** X/10 — <one line>

**Total: X/30 — <Discard | Danger Zone | Gold Mine>**

<1–3 lines of verdict-specific advice from the table above>

**Market gaps found:**
- <pain point 1 from reviews — source>
- <pain point 2 from reviews — source>

**Recommendations to raise the score:**
- [Impact +2] <simple action, one line>
- [Frequency +1] <simple action, one line>
- [Ease +2] <simple action, one line>
```

Omit the **Market gaps** and **Recommendations** blocks for Discard verdicts.

## Worked example

> User: "An app that reminds freelancers to chase unpaid invoices."

```
**Frequency:** 7/10 — freelancers check overdue invoices weekly.
**Impact:** 8/10 — directly recovers cash that often gets written off.
**Ease:** 8/10 — a simple email/SMS scheduler on top of Stripe or QuickBooks data.

**Total: 23/30 — Gold Mine**

Biggest risk: existing accounting tools (FreshBooks, Xero) already do this as a feature. You'd need a sharper wedge — e.g. only freelancers, smarter follow-up tone, or integration with platforms those tools ignore.

**Market gaps found:**
- FreshBooks users on Reddit complain the reminder tone is too corporate and scares off repeat clients.
- Xero reviews on G2 flag that reminders can't be customised per client relationship (new vs. long-term).

**Recommendations to raise the score:**
- [Impact +1] Offer tone presets ("friendly nudge" vs. "final notice") so users pick the right pressure per client.
- [Frequency +1] Add a weekly "who owes you" digest email — gives a reason to open the app even when no invoice is due.
- [Ease +1] Ship first as a Stripe-only integration; skip QuickBooks/Xero APIs until traction is proven.
```

## Edge cases

- **Idea is too vague to score** — ask one clarifying question (who is the user, or what's the core action) before scoring. Don't guess.
- **Multiple ideas in one message** — score each separately using the format above, then add a one-line ranking at the end.
- **User pushes back on a score** — re-evaluate honestly. Don't inflate the number to keep them happy, but do update if they've supplied new information.
