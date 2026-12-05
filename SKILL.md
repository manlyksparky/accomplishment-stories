---
name: soar-accomplishment-stories
description: Turns work experiences into SOAR accomplishment stories and statements for CVs, LinkedIn profiles, end-of-year reviews and CV summaries. Use when asked to write achievement bullets, accomplishment statements, a CV summary or a performance-review statement.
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

## Workflow

### 1. Work out the destination
Settle which output is wanted: **CV**, **LinkedIn**, **end-of-year review**, **CV summary**, or a full **SOAR story** (for interviews or a portfolio). If the user doesn't say, ask. The destination sets the length, tone and rules (step 5).

### 2. Check you have enough material
A statement needs **all four** SOAR parts, and the Result needs a number or a solid qualifier. Before writing, check what is missing:

- No clear Situation (team, product, scale)?
- No Obstacle (what made it hard)?
- Actions vague ("helped with", "was involved in")?
- No measurable Result?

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
- Choose the accomplishments most relevant to the target role.

#### LinkedIn
- The same bullet rules as a CV, but one bullet may run a line longer and the tone can be a little warmer and first-person-neutral (no "I").
- 3–5 bullets per role, each starting with an action verb, the most relevant first.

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
- [ ] No filler words ("successfully", "various", "a number of")

### 7. Output format
- Give the final statements first, ready to paste.
- For CV and LinkedIn, offer **2 variants** of any important bullet (e.g. one led by the result, one led by the action).
- Then list any `[confirm]` items and the follow-up questions that would make the statements stronger.

## References
- `references/soar-examples.md`: worked SOAR stories, before/after rewrites and sample statements
- `references/action-verbs.md`: past-tense action verbs by skill area, including Tech (Product, Design, Engineering)
- `references/discovery-questions.md`: questions that bring accomplishments and numbers to the surface
- `references/cv-summary.md`: rules and template for the CV summary / branding statement
