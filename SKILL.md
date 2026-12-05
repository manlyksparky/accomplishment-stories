---
name: accomplishment-stories
description: Writes, audits and tailors SOAR accomplishment statements for CVs/résumés, LinkedIn, end-of-year or performance reviews and CV summaries. Use to write, rewrite, score or match achievement bullets to a job ad, and for self-appraisals, brag docs or promotion cases.
---

# SOAR accomplishment stories

Turn what someone did at work into accomplishment stories built on the **SOAR** framework, then shape each story into the format the destination needs: a CV bullet, a LinkedIn entry, an end-of-year review statement or a CV summary.

## The framework

Build every story in this order:

| Step | Covers | Writer's question |
|---|---|---|
| **S — Situation** | Context | Where were you, what was the brief, who asked, what was at stake? |
| **O — Obstacle** | Problem | What made it hard: a gap in skills, a deadline, a broken process, a sceptical stakeholder, a technical limit? |
| **A — Actions** | Qualifying verb | What did *you* do? Lead with a strong past-tense action verb. |
| **R — Results** | Quantifiable impact | What changed, with numbers: £/$/€, %, #, time saved, users reached. |

The full story uses all four parts. Short formats (CV bullets) keep mainly **Action + Result** and borrow just enough Situation to show scope. See `references/soar-examples.md` for worked examples from story to bullet.

## Two modes

- **Write mode** (default): the user describes something they did and wants statements written. Follow the Workflow below.
- **Audit mode**: the user pastes existing bullets, a CV, a LinkedIn section or a review draft and asks to check, score, improve or rewrite it. Follow **Audit mode** further down.
- **Job-match mode**: the user pastes a job ad (with or without their CV) and wants to tailor their CV or profile to it. Follow `references/job-matching.md`: list the ad's requirements, map the user's evidence to each, reorder, mirror the ad's keywords honestly and point out the gaps. It combines with the other modes: audit the bullets, then tailor them, or write new ones aimed at the ad.

If the user pastes a job ad in any mode, use it: it decides which accomplishments come first and which keywords to use.

## Workflow

### 1. Work out the destination
Settle which output is wanted: **CV**, **LinkedIn**, **end-of-year review**, **CV summary**, or a full **SOAR story** (for interviews or a portfolio). If the user doesn't say, ask. The destination sets the length, tone and rules (step 5).

### 2. Check you have enough material
A statement needs **all four** SOAR parts, and the Result needs a number or a solid qualifier. Before writing, check what is missing:

- No clear Situation (team, product, scale)?
- No Obstacle (what made it hard)?
- Actions vague ("helped with", "was involved in")?
- No measurable Result?
- A team effort, but the user's own part is unclear? Ask what they personally did, and match the verb to it: *Led* only if they led it; otherwise *Co-led, Co-designed, Partnered with, Contributed to*. Overclaiming a team win gets found out in interviews.

**If anything is missing, ask before writing. Don't invent numbers, scope or outcomes.** Use the question bank in `references/discovery-questions.md`:
- If the user has **no accomplishment in mind yet**, start with the source checklist and the "Did you…?" prompts to bring one to the surface. A good opener: *"What's your proudest moment in the last 12 months?"*, and suggest they ask their manager what their biggest accomplishment of the year was and how it helped the company.
- If they **have an accomplishment but no numbers**, use the "strong statements" questions (how was performance measured, how much time or money was saved, how many people were affected).

Ask at most 3–5 targeted questions at a time, grouped by SOAR part, and use AskUserQuestion when it's available. If the user truly has no figure, propose an honest proxy (before/after time, number of teams or users, first-ever, adoption) and mark it for them to confirm, e.g. `[~40% — confirm]`.

### 3. Draft the SOAR story
Write it out under the four headings, briefly. This is the source material; show it to the user when it helps them check the facts (always for end-of-year reviews and full stories, optional for CV bullets).

### 4. Pick the verb
Choose the strongest, most specific past-tense verb from `references/action-verbs.md`. Match the verb to the kind of work, using whichever of the eight skill areas fits: Administration, Finance, Management, Communication, Technical, Consulting & Services, Coaching & Training, or Tech (Product, Design, Engineering). Mix areas when an accomplishment spans more than one (e.g. a designer who *trained* a team uses Coaching & Training verbs). Prefer verbs that show ownership and change (*Led, Launched, Redesigned, Shipped, Cut, Automated*) over verbs that show presence (*Assisted, Participated, Supported*).

### 5. Write to the destination's rules

#### CV / résumé (when the user says it's for a CV)
- **Emphasise scope and results.**
- **Quantify:** £/$/€, %, #.
- **Qualify** where numbers can't carry it alone: *"Developed the first…"*, *"Exceeded expectations by…"*, *"Worked on the company's largest account…"*, *"Created a global application that…"*.
- **Open with the strongest action verb(s).** Use proactive words.
- **Clear and concise:** no more than **2–3 lines** per bullet.
- Keep mainly the **Action + Result**; save the detail for the portfolio.
- **Never** use "managed" or "responsible for" (or "duties included", "helped with", "worked on" as an opener).
- Pattern: `[Strong verb] [what] [for whom/at what scale], [result with a number] [by/through how].`
- Choose the accomplishments most relevant to the target role. With a job ad, use `references/job-matching.md` to decide; without one, ask what role they're targeting.

#### LinkedIn
Follow `references/linkedin.md` for the limits and structure. In short:
- **Headline:** 220 characters max; the role and main keyword in the first ~60, since that's all the feed shows.
- **About:** 2,600 characters max (aim for 1,500–2,200); the first ~200 characters must work on their own, because that's what shows before "see more". First person is fine here.
- **Experience:** 2,000 characters per role; 3–5 bullets, each with the same rules as a CV but allowed to run a line longer, the most relevant first.
- Plain text only (LinkedIn shows no markdown), and **report the character count** for every field you write.

#### End-of-year review statement
- Fuller than a CV: **one short paragraph (3–5 sentences)** per accomplishment, written in the first person ("I…").
- Use all four SOAR parts in order, and keep the Obstacle explicit, because reviewers want to see the difficulty.
- Close with the business impact *and* what it enables next (e.g. "will be used to design the next trial's timepoints").
- Tie it to team or company goals or OKRs if the user names them.
- Offer a one-line headline version on top (e.g. *Negotiated new supplier contract: saving £14k p.a.*).

#### CV summary / professional headline
Follow `references/cv-summary.md`. In short: a **branded headline title**, a **3–4 sentence value-proposition paragraph**, then an **"Areas of expertise"** line of 8–12 keywords separated by `|`.

### 6. Quality check before handing over
Run each statement against this list and fix any that fail:
- [ ] Starts with a strong past-tense action verb (no "managed" or "responsible for")
- [ ] Has a number (£/$/€, %, #) or a strong qualifier
- [ ] Shows scope (team size, users, revenue, geography, "first", "largest")
- [ ] Fits the destination's length (CV ≤ 3 lines)
- [ ] Every fact came from the user; anything estimated is marked `[confirm]`
- [ ] The verb matches the user's real role (no "Led" for a team contribution)
- [ ] No filler words ("successfully", "various", "a number of")

### 7. Output format
- Give the final statements first, ready to paste.
- For CV and LinkedIn, offer **2 variants** of any important bullet (e.g. one led by the result, one led by the action).
- Then list any `[confirm]` items and the follow-up questions that would make the statements stronger.

## Audit mode

Use this when the user hands over bullets that already exist.

### 1. Score each bullet
Score every bullet out of **5**, one point for each:

| # | Check | Passes when |
|---|---|---|
| 1 | **Strong opener** | Starts with a strong past-tense action verb, not one marked *weak opener* in `references/action-verbs.md` |
| 2 | **No banned phrasing** | No "responsible for", "managed", "duties included", "helped with", "worked on", "involved in" |
| 3 | **Number** | Has a figure: £/$/€, %, #, time or scale |
| 4 | **Result** | Says what changed, not just what was done |
| 5 | **Concise** | Fits the destination's length (CV ≤ 2–3 lines) with no filler |

### 2. Flag problems
Mark each bullet with any of these flags:
- 🚩 **"Responsible for" / banned phrase**: quote the phrase.
- 🔢 **Missing number**: no £/$/€, %, # or scale.
- 🔁 **Repeated verb**: the same opening verb is used in another bullet in the same role (or more than twice across the whole CV). Name the other bullet.
- 🎯 **Duty, not result**: describes the job rather than an outcome.
- ✂️ **Too long**: over the length limit.

### 3. Report
Show a table first, so the user sees the whole picture:

| # | Original bullet | Score | Flags |
|---|---|---|---|

Then give the overall picture in 1–2 lines: average score, the most common problem, and which verbs are overused.

### 4. Rewrite
Rewrite every bullet that scored below 5:
- Keep every fact from the original. Don't add numbers, scope or outcomes the user hasn't given.
- Where a number is missing, write the stronger version with a placeholder like `[X%]` or `[# users]`, and list what to fill in.
- Use a different opening verb for each bullet in the same role.
- Show **before → after** for each rewritten bullet, with its new score.

### 5. Ask for the missing facts
End with the questions that would fill the placeholders, grouped by bullet (use `references/discovery-questions.md`). Once the user answers, update the rewrites.

## References
- `references/soar-examples.md`: worked SOAR stories, before/after rewrites and sample statements
- `references/action-verbs.md`: past-tense action verbs by skill area, including Tech (Product, Design, Engineering)
- `references/discovery-questions.md`: questions that bring accomplishments and numbers to the surface
- `references/cv-summary.md`: rules and template for the CV summary / branding statement
- `references/job-matching.md`: tailoring a CV or profile to a job ad (requirements, evidence, keywords, gaps)
- `references/linkedin.md`: LinkedIn character limits and how to write the headline, About and Experience sections
