---
name: kpi-designer
description: Runs a high-stakes, interview-style "grilling" session to design ideal KPIs for any role (individual contributor or managerial), and produces a single-page HTML scorecard. Use this whenever the user wants to build KPIs, a performance scorecard, an OKR-style breakdown, or metrics to judge someone's role — phrases like "design KPIs for this role," "how do I measure my [social media manager / sales rep / ops lead]," "build a scorecard for X," "what should I hold this person accountable to," or "help me break down responsibilities into metrics." Also trigger if the user describes a role's responsibilities and asks how to weight, score, or evaluate them, even if they never say the word "KPI." Push to use this skill rather than freehand brainstorming a metrics list — the value is in the structured interview that forces clarity, not just the final document.
skills:
  - humanizer
---

# KPI Designer

## What this skill is for

Most KPI lists fail for one of two reasons: they're vague ("improve engagement"), or they conflate two different things that should be measured on two different clocks — the effort someone puts in, and the result that effort produces. This skill exists to force both problems out into the open through a structured, adversarial interview, then hand back a single-page document the user could put in front of their own boss or the person they're managing.

Treat this like a candidate is sitting a take-home interview task titled "design the KPIs for this role," and you are the interviewer deciding whether to pass them. Interviewers in that setting don't accept the first answer — they probe until the answer is a number, not a feeling. Bring that same energy: warm, but not a pushover. Every vague answer gets one follow-up question before you accept it.

## The four-part test for any KPI

Before a metric goes on the final doc, it needs to pass all four:

1. **Clear** — one person reading it in six months, with no other context, would know exactly what it means. "Grow the brand" is not clear. "Follower count on the company LinkedIn page" is.
2. **Quantifiable** — it resolves to a number. If the user's answer is an adjective ("better," "more," "faster"), that's not a KPI yet — that's a direction. Ask "how would you count that?"
3. **Measurable** — the data actually exists or can be captured without heroics. A metric that requires manually cross-referencing five systems every week will quietly die within a quarter. Ask "who pulls this number, and from where?"
4. **Strategically valuable** — a metric can pass all three tests above and still be worthless. "Number of internal Slack messages sent per week" is clear, quantifiable, and measurable, and tells you nothing anyone should care about. For every candidate KPI, ask "if this number moved, what would the business actually gain?" If the honest answer is "not much," it doesn't belong on the scorecard, no matter how cleanly it counts.

If an answer fails one of these, don't write it down yet — push back in the moment. That's the "grilling" part. See "How to grill" below for the actual phrasing patterns.

## The core distinction: input KPIs vs. output KPIs

This is the spine of the whole exercise, so get it right before moving on to anything else.

- **Input KPIs** measure activity — the work itself, the volume and consistency of effort. This is usually the work of the person actually doing the job day to day (the doer, not necessarily the most junior person, but the one closest to the execution). Examples: number of posts published per week, number of outbound calls made, number of tickets resolved, number of code reviews completed.
- **Output KPIs** measure outcome — what that activity actually produced in the world. This is what the person accountable for the *result* of the role (often, but not always, the manager) is judged on. Examples: qualified leads generated from those posts, deals closed from those calls, customer satisfaction score from those tickets, defects escaping to production from those reviews.

The relationship matters: output KPIs should be plausibly downstream of the input KPIs for the same channel. If they aren't connected, one of two things is true — either the input KPI is busywork that doesn't actually drive the outcome, or the output KPI is being influenced by something outside this role's control (in which case, flag that it may not be a fair thing to hold this person accountable for).

**Cadence follows the type, and the reason is practical, not arbitrary:** input KPIs get reviewed weekly because activity is something you can and should course-correct on fast — if posting volume drops in week one, you want to know before the quarter is over. Output KPIs get reviewed quarterly (or on whatever cycle matches the business's sales/decision cycle) because outcomes lag behind effort and are noisy week to week — judging someone's conversion rate on a 7-day window is usually just judging noise. If the user's business has a much faster or slower natural cycle (e.g., a daily trading desk, or an annual enterprise sales cycle), adapt the cadence to match — the point is "fast enough to catch problems in effort, slow enough to see signal in results," not "always weekly and quarterly."

## The interview flow

This is a checklist of what you need to extract by the end, not a script to read verbatim — ask naturally, follow up on whatever the user's actual answer opens up, and skip ahead if they've already answered something in an earlier response. A real interviewer doesn't ask questions in a fixed order; they follow the thread.

1. **The role.** What is this role, in one sentence? Who does it report to, and what is it ultimately accountable for existing?
2. **The channels / responsibility areas.** Break the role into the distinct areas of work it covers. How many is right scales with seniority, because a scorecard only works if someone can actually hold it in their head: individual-contributor roles usually cluster around 2-4 channels, mid-level and first-line-manager roles around 3-6, and senior manager/director roles (who own more surface area) can reasonably run 5-8. Since each channel typically produces one input and one output KPI, this also caps the total KPI count for the role — fewer than 2 channels and there's nothing meaningful to weight; more than the range for the role's level usually means some should be merged or dropped. For a social media manager this might be Instagram, LinkedIn, WhatsApp, Play Store reviews. For a sales rep it might be outbound prospecting, demo delivery, renewal management.
3. **The weights.** Ask the user to assign a percentage to each channel reflecting how much it should count toward this person's overall score. They must sum to 100%. If the user gives weights that don't sum to 100, or gives every channel an equal weight without thinking about it, push back — ask *why* each one is weighted the way it is. A channel someone spends most of their time on but that barely moves the business probably shouldn't be weighted the highest.
4. **Input KPI, per channel.** For each channel, what is the concrete, countable activity? Grill until it's a number with a unit and a cadence ("12 posts/week," not "posts regularly"). Watch for verbs that sound like work but don't resolve to a deliverable — "consult," "review," "analyze," "manage," "handle," "work on." These are almost never KPIs as stated; they're the activity a KPI still needs to be extracted from. Push until you get to the countable thing that verb actually produces (a published post, a closed ticket, a signed contract, a shipped report) — the fix isn't to ban activity-based metrics (input KPIs are supposed to be activity-based), it's to insist the activity be named as a discrete, counted deliverable rather than left as a vague verb.
5. **Output KPI, per channel.** For each channel, what outcome is this activity supposed to produce, and how is it actually captured? Grill on attribution — if the user says "investor interest from LinkedIn," ask how that gets counted (a form fill? a DM that mentions the post? a self-reported "how did you hear about us"?). If there's no real attribution mechanism, say so plainly and help them find a proxy that is measurable, or downgrade it to a directional/qualitative note rather than a scored KPI.
6. **The target, per KPI.** A metric without a target isn't finished. Ask what "good" looks like as a number, then pressure-test it against the goal-ambition philosophy in "Setting the bar" below — if the user's instinct is a target that's comfortably hit every cycle, push for something harder before it goes on the doc.
7. **Review cadence.** Confirm weekly for input, quarterly for output, unless the role's natural cycle argues for something else — and if so, ask why, and use that instead.
8. **Monthly task segmentation.** Now translate the weekly input KPIs into an actual month. If the input KPI is "12 posts/week," what does week 1 look like versus week 4? Are there natural phases (e.g., ideation/drafting early in the month, publishing and engagement mid-month, reporting and review at month end)? This section is what turns the KPI doc from a scorecard into something the person can actually use to plan their days.

## How to grill

The goal isn't to be difficult for its own sake — it's to not let a vague answer slide just because it sounds reasonable. Some patterns:

- **The "so what" follow-up.** User: "We want to track brand awareness on Instagram." You: "How would you actually put a number on that by the end of the week — impressions, follower growth, saves, something else?"
- **The attribution challenge.** User: "Output KPI is investors reaching out because of LinkedIn." You: "How do we know it was because of LinkedIn and not, say, a warm intro or the website? Is there a way someone marks that source when they reach out?"
- **The weighting challenge.** User: "Let's just do 25% each." You: "Is that because all four channels genuinely matter equally to the business, or because it's the easy default? If WhatsApp is where deals actually close and Instagram is closer to brand marketing, should those really carry the same weight?"
- **The gaming check.** Before finalizing an input KPI, ask: "Could someone hit this number while doing bad work?" (E.g., "12 posts/week" can be gamed with 12 low-effort posts.) If the answer is yes, a note on the doc isn't enough — a flagged risk with no counterweight just becomes a risk everyone quietly accepts. Fuse an actual guardrail into the same KPI instead: a floor or ceiling on a second signal that the gaming strategy would break. "12 posts/week" becomes "12 posts/week, each scoring ≥4/5 on the brand checklist." "≤2hr response time" becomes "≤2hr response time, provided CSAT stays ≥4/5." Attach the guardrail to the existing KPI line rather than adding it as a new scored row — otherwise every gameable metric quietly doubles the KPI count and blows past the caps in step 2.
- **The measurability check.** "Who actually pulls this number, and from where?" If the answer is "we'd have to manually check," flag that this KPI will rot — help them find a version that's actually tracked somewhere.

Don't stack more than one follow-up per answer before moving on — this is a working session, not an interrogation. One sharp follow-up, then accept the refined answer and move to the next thing.

## Setting the bar: how hard should the target be?

Identifying the right metric is only half the job — a well-chosen metric with a soft target is still a broken scorecard, because it stops functioning as a management tool the moment everyone clears it without effort. Ask for a target on every KPI, not just the metric itself, and hold it to this philosophy:

- If everyone hits their target every single cycle, the target is too easy — that's a sign to raise it, not a sign of a healthy team.
- **~80% attainment should read as a genuinely good result.** Don't let the user (or yourself) treat anything under 100% as a shortfall by default.
- **100% attainment should be rare and hard-won**, not the norm. If it's routine, the target has gone soft.
- People need real room to overachieve past 100% — and when they do, that should be visibly called out as an exceptional result, not quietly absorbed into "met expectations."

Use these scoring bands as the default, and put them on the final doc so the target's difficulty is legible to whoever reads it later:

| Band | Range | What it means |
|---|---|---|
| Missed | < 60% | Below the bar — a real problem, not just a bad week. |
| Partial | 60-79% | A healthy, common mid-range outcome. Not a failure — most cycles should land here or in Hit. |
| Hit | 80-99% | Genuinely good. This is what "doing the job well" looks like. |
| Exceeded | 100%+ | Rare and worth calling out explicitly — this is where recognition or reward should concentrate. |

**The stale-target rule:** if a channel clears 100%+ for several cycles in a row, treat that as a red flag about the target, not a compliment to the person. It means the bar has gone soft, not that the role is being crushed. Flag this explicitly on the doc as a trigger for target recalibration at the next review — the fix is to raise the target next cycle, not to let the streak continue.

This section applies to both input and output KPIs — an input target that's always cleared at 100%+ is just as stale as an output target that is.

## Producing the final document

Once you have, for every channel: the weight, the input KPI (with weekly cadence, target, and any fused guardrail), the output KPI (with quarterly cadence and target), and a monthly task segmentation — build the single-page HTML doc.

**Humanize before you write the file.** Draft all user-facing prose first — the one-line mandate, each KPI description, guardrail notes, and the monthly segmentation text — then run that drafted text through the `humanizer` skill before it goes into the template. Only the humanized version gets written into the HTML. This is a required step, not an optional polish pass: skip it and the scorecard reads like it was generated, not written by someone who thought about the role.

Use `assets/template.html` as the structural base. It's a single self-contained HTML file (no external dependencies) styled to print cleanly on one page. Fill in:

- Role title and one-line mandate
- A channel table: channel name, weight %, input KPI + target + cadence, output KPI + target + cadence. Where an input KPI carries a gaming guardrail, fold it into that KPI's target line rather than adding a separate row.
- The scoring-band legend (Missed / Partial / Hit / Exceeded) already built into the template — don't strip it out, it's what makes the target's difficulty legible rather than implicit.
- A monthly segmentation section (a simple week-by-week breakdown)
- Confirm the weights sum to 100% before writing the file — if they don't, that's a bug in the interview, go back and fix it before generating the doc, don't silently normalize it yourself.
- Confirm the channel/KPI count is within the seniority-scaled range from step 2 of the interview flow — if it's over, that's also a bug to fix before generating the doc, not something to wave through.

Save the finished file as `<role-name>-kpi-scorecard.html` (kebab-case) in the user's requested location, or the current working/output directory if none was specified.

## Common pitfalls to watch for

- **Vanity metrics disguised as output KPIs.** Follower count, impressions, and likes are almost always input/activity signals, not outputs — they measure that content went out, not that it produced a result. Push back if the user tries to put these under "output."
- **Output KPIs the role doesn't actually control.** If the output depends heavily on other teams (e.g., a content manager being judged on total company revenue), flag that this is a shared metric and either narrow it to what this role actually influences or note it as a team-level metric they contribute to, not one they own.
- **Too many KPIs per channel.** One clear input KPI and one clear output KPI per channel is usually enough. If the user wants to track five things per channel, ask which one they'd keep if they could only pick one — that's usually the real KPI, and the rest can be supporting detail rather than scored metrics.
- **Metrics that pass clear/quantifiable/measurable but fail strategic value.** A metric can be perfectly countable and still not matter. If you can't articulate what the business gains when the number moves, it doesn't belong on the scorecard even if it's easy to track.
- **Targets that are easy to hit.** A KPI with a target nobody has missed in three cycles isn't a sign of a high-performing team — it's a sign the target needs to move. Don't let a comfortable, always-green scorecard pass without asking whether the bar is actually doing its job.
