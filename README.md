# /kpi-designer

**stop guessing what "doing a good job" means.**

A [Claude Code](https://claude.ai/code) skill that runs a structured, adversarial interview to design real KPIs for any role — and hands you back a single-page scorecard you can actually put in front of someone.

![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-orange?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-black?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)

---

## the problem

You're running a company. You are not, and have never been, a marketer, a salesperson, an ops lead, or a recruiter. But you still have to hire one, manage one, and — eventually — sit across a table and tell them whether they're doing well.

So you do what everyone does. You write "grow the brand" or "improve conversion" on a Notion doc and call it a KPI. Six months later nobody can agree whether the quarter was good, the person you hired is quietly anxious because they don't actually know what they're being judged on, and you're back to gut feel — which was the whole thing you were trying to get away from in the first place.

**There is a better way, and it doesn't require you to have run that department yourself.**

---

## what it does

- **Runs a real interview, not a form** — the skill grills you the way a sharp interviewer grills a candidate, refusing to accept "better" or "more" as an answer until it's a number with a unit
- **Forces every metric through four tests** — clear, quantifiable, measurable, and strategically valuable. A metric can pass the first three and still not deserve a place on the scorecard, and the skill will tell you when that's happening
- **Splits activity from outcome** — an input KPI (the work itself, reviewed weekly) and an output KPI (what that work produced, reviewed quarterly) for every channel of the role, so effort and results never get conflated into one fuzzy number
- **Sets a target hard enough to mean something** — hitting it 100% of the time isn't a compliment, it's a sign the bar went soft. The scorecard bakes in scoring bands so that's visible to everyone, not just you
- **Passes everything through a humanizer pass** before the doc is written, so the final scorecard reads like it was thought through by a person, not exported from a template
- Saves the finished scorecard as a single self-contained `.html` file, ready to print or hand over

---

## who it's for

**The physician-founder hiring their first marketing lead.**
You can read an ECG. You cannot, on instinct, tell whether "engagement is up" means anything. `/kpi-designer` turns "grow the brand" into a number you can actually track — and a target hard enough that hitting it means something.

**The technical founder who's never managed a salesperson.**
You know your product cold. You have no idea what a good outbound rep's week looks like versus a bad one. The skill breaks the role into channels, weights them, and tells you which activity should actually predict the outcome you care about.

**The solo founder scaling past "I just trust everyone."**
That worked at three people. It stops working at ten. `/kpi-designer` gives you a scorecard for every seat before the seams start showing.

**The manager who inherited a team with no scorecard at all.**
Legacy hires, no documented expectations, a review cycle due Friday. Run the interview once per role and walk in with something concrete instead of a vibe.

---

## see it in action

A trimmed example from a real `/kpi-designer` run — a social media manager role, one channel of several:

```
Channel: Instagram                                    Weight: 25%

Input KPI:  12 posts/week, each scoring ≥4/5 on the brand checklist
            Target: 12/week · Reviewed Weekly

Output KPI: Qualified DMs/form-fills attributing "Instagram" as source
            Target: 40/quarter · Reviewed Quarterly

Week 1: Ideation + content calendar draft
Week 2: Shoot/design + first batch scheduled
Week 3: Publishing + engagement + community replies
Week 4: Performance review + next month's brief
```

Scoring bands ship on every scorecard so a target's difficulty is never implicit:

| Band | Range | What it means |
|---|---|---|
| Missed | < 60% | A real problem, not just a bad week |
| Partial | 60–79% | A healthy, common outcome — not a failure |
| Hit | 80–99% | Genuinely good. This is what doing the job well looks like |
| Exceeded | 100%+ | Rare, and worth calling out explicitly |

---

## how it works

1. **The role and its channels** — one sentence on the role, then a breakdown into the 2–8 distinct areas of work it actually covers (scaled to seniority, so the scorecard stays something a human can hold in their head).

2. **The weights** — you assign a percentage to each channel. They must sum to 100%, and if you reach for "let's just split it evenly," the skill will ask you why.

3. **Input and output KPIs, per channel** — grilled until each one is a number with a unit and a cadence, not a verb like "manage" or "handle." Output KPIs get pushed on attribution: if you can't say how a result gets traced back to the activity, that's flagged before it goes on the doc.

4. **Targets, set hard on purpose** — ~80% attainment should read as a good result. 100%+ should be rare enough to be worth celebrating when it happens.

5. **Monthly task segmentation** — the weekly input KPI gets broken into what week 1 looks like versus week 4, so the scorecard doubles as something the person can actually plan their month around.

6. **A humanizer pass**, then the final single-page HTML scorecard.

---

## built with John Joseph

I built this skill with my friend **[John Joseph](https://www.linkedin.com/in/john-joseph-anathanam/)** — an IIM Ahmedabad graduate who has spent his career in product and operations leadership across CPaaS and fintech (including at Plivo), and who has quietly become the person people call when a team, anywhere from a five-person startup to a sprawling cross-continental org, needs to figure out what's actually worth measuring. John has worked with teams large and small, across geographies and functions that have nothing in common with each other on the surface, and has an almost unreasonable knack for cutting through "we should track engagement" to the one number that actually tells you whether the work is working.

The four-part test at the core of this skill — clear, quantifiable, measurable, strategically valuable — came out of a conversation with him about why most KPI lists fail, and why "we're tracking something" is not the same thing as "we're tracking the right thing." If this skill saves you from a vague scorecard, that instinct is his.

---

## installation

**Step 1** — Install the `/humanizer` dependency:
```bash
npx skills@latest add blader/humanizer --yes
```

**Step 2** — Install the `/kpi-designer` skill:
```bash
npx skills@latest add [your-github-username]/kpi-designer --yes
```

Or, without the CLI: unzip `kpi-designer.skill` from this repo into `~/.claude/skills/`.

---

## usage

Open Claude Code and say something like:

```
design KPIs for my head of growth
```

or

```
build a scorecard for my ops lead
```

`/kpi-designer` takes it from there — one question at a time, no fixed script, following whatever your actual answer opens up.

---

## requirements

| Requirement | Notes |
|-------------|-------|
| [Claude Code](https://claude.ai/code) | Required — this is a Claude Code skill |
| `/humanizer` | Auto-installed if missing; required before the final doc is written |

---

## contributing

This skill was born out of a founder-and-friend conversation about why most KPI docs are useless. If you've run it on a real role and found a sharper follow-up question, a cadence that should adapt for a different kind of business, or a way to make the scoring bands clearer — open a PR.

Specific things that would make this better:
- Role-library presets for common startup seats (first sales hire, first ops hire, first support hire)
- Export formats beyond HTML (Notion, Google Sheets)
- A lighter `--quick` mode for very small teams where a full interview is overkill

---

## license

MIT — do whatever you want with it.

---

*built by a physician-founder who got tired of judging people on gut feel · co-designed with [John Joseph](https://www.linkedin.com/in/john-joseph-anathanam/) · powered by [`/humanizer`](https://github.com/blader/humanizer)*
