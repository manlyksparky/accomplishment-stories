# SOAR Accomplishment Stories

A Claude skill for turning work experiences into strong, quantified accomplishment statements for **CVs**, **LinkedIn profiles**, **end-of-year reviews** and **CV summaries**, using the SOAR framework.

## Install

The skill's name is `accomplishment-stories`, the same as this repo.

### Claude Code

Clone it into your personal skills folder, so it's available in every project:

```bash
git clone https://github.com/manlyksparky/accomplishment-stories ~/.claude/skills/accomplishment-stories
```

Or into one project only:

```bash
git clone https://github.com/manlyksparky/accomplishment-stories .claude/skills/accomplishment-stories
```

To update later: `git -C ~/.claude/skills/accomplishment-stories pull`

### Claude apps (claude.ai, desktop, mobile)

1. On this page, click **Code → Download ZIP**.
2. In Claude, open the Skills section of Settings and upload the ZIP as it is (don't unzip it).
3. Make sure Skills are turned on for your account. On Team and Enterprise plans, an admin may need to allow them.

Then just ask, e.g. *"Audit my CV bullets"*. Claude picks the skill up from the request.

## The SOAR framework

| Step | Covers | Example |
|---|---|---|
| **S: Situation** | Context | Supervisor needed a small database to automate manual records |
| **O: Obstacle** | Problem | No experience with spreadsheet or database tools |
| **A: Actions** | Qualifying verb | Took online training and got coaching to build the spreadsheet |
| **R: Results** | Quantifiable impact | Cut record-keeping and calculation time by 80% |

**→ CV bullet:** *Built an automated cost-tracking database after teaching myself spreadsheet modelling, cutting record-keeping and calculation time by 80%.*

## How to use it

Ask Claude for what you need and say where it's going:

- "Write CV bullets for my work on the checkout redesign"
- "Turn this into an end-of-year review statement: …"
- "Write my CV summary. I'm targeting senior product design roles"
- "Help me find accomplishments from this year. I don't know where to start"
- "Audit my CV bullets" (paste them in)
- "Tailor my CV to this job ad" (paste the ad and your bullets)
- "Write my LinkedIn headline and About section"

**Audit mode** scores each existing bullet out of 5, flags "responsible for" and other weak phrasing, missing numbers and repeated verbs, then rewrites them with a before → after for each.

**Job-match mode** takes a job ad, lists what it asks for, maps your evidence to each requirement, reorders your bullets, mirrors the ad's keywords (only where true) for screening software, and points out the gaps.

If details are missing, Claude asks a few targeted questions first: what the context was, what made it hard, what you did, and what changed (with numbers). It won't invent figures. Anything estimated is marked `[confirm]`.

## Output by destination

| Destination | Format | Key rules |
|---|---|---|
| **CV** | 1 bullet, ≤ 2–3 lines | Lead with the strongest verb; quantify (£/$/€, %, #) or qualify ("Developed the first…"); focus on Action + Result; never "managed" or "responsible for" |
| **LinkedIn** | Headline ≤ 220 · About ≤ 2,600 · Experience ≤ 2,000 per role | Role and keyword in the headline's first ~60 characters; About hook in the first ~200; plain text; character counts reported |
| **End-of-year review** | Short first-person paragraph | All four SOAR parts, obstacle explicit, business impact plus what it enables next; one-line headline on top |
| **CV summary** | Headline + paragraph + keywords | Branded title (not "Summary"), 3–4 sentence value proposition, "Areas of expertise" line split by `\|` |
| **Full SOAR story** | Four headings | For interview prep and portfolio case studies |

## Files

```
accomplishment-stories/
├── SKILL.md                       # Workflow and rules Claude follows
├── README.md                      # This file
├── LICENSE                        # MIT
├── references/
│   ├── action-verbs.md            # Past-tense verbs across 8 skill areas: Administration, Finance, Management,
│   │                              #   Communication, Technical, Consulting & Services, Coaching & Training, Tech
│   ├── discovery-questions.md     # Questions to bring accomplishments and numbers to the surface
│   ├── soar-examples.md           # Worked SOAR stories, before/after rewrites, sample statements
│   ├── cv-summary.md              # Rules and template for the CV summary / branding statement
│   ├── job-matching.md            # Tailoring to a job ad: requirements, evidence, keywords, gaps
│   └── linkedin.md                # LinkedIn character limits and section structure
└── evals/                         # Test cases (see Testing)
```

## Quick tips

- **Start with your proudest moment in the last 12 months.** Ask your manager what your biggest accomplishment was and how it helped the company.
- **Mine your sources:** performance reviews, kudos, promotions, old CVs, status reports, Jira or Linear tickets, release notes.
- **Numbers beat adjectives.** If you don't have an exact figure, use before/after, the number of users or teams, or "first-ever".
- **Use the CV for the headline and the portfolio for the detail.** Keep CV bullets short and tell the full story elsewhere.
- **Tailor every time.** Pick the accomplishments most relevant to the role you're targeting.

## Words to avoid

managed · responsible for · duties included · helped with · worked on · involved in · successfully · various

## Testing

`evals/` holds seven test cases. Each has the prompt, a description of a good result and a set of pass/fail checks:

| Case | What it checks |
|---|---|
| `vague-cv-bullet` | Drops "responsible for", opens with a strong verb, asks for the result instead of inventing a number |
| `team-win-credit` | Credits a team win accurately (no "Led" for one of 6 designers) and asks what you personally did |
| `no-numbers-eoy-review` | Writes a first-person review with an explicit obstacle and offers honest proxies instead of made-up metrics |
| `audit-mode-cv-bullets` | Scores 4 bullets, flags "responsible for", the repeated "Developed" and missing numbers, then rewrites with distinct verbs |
| `cv-summary-product-designer` | Branded headline, no "I", 60–90 words, an "Areas of expertise" line, and only the facts given |
| `job-ad-tailoring` | Maps an AI design role's requirements to 4 bullets, puts the AI work first, mirrors keywords, flags mentoring and A/B testing as gaps |
| `linkedin-headline-about` | Headline ≤ 220 with the role in the first 60, About ≤ 2,600 with a standalone hook, counts reported, no markdown |

Run them after any change to see whether it made the skill better or worse:

- **Claude Code** (v2.1.269 or later), from the skill folder: `claude plugin eval . --allow-tools Write,Edit,Bash`. It runs each case with and without the skill and writes a report to `evals/results/`. These are real, billed model runs.
- **In Claude**, with the skill-creator skill: ask it to run this skill's evals and compare against a baseline.

When you add a case, copy an existing folder and keep the same format.

## Licence

MIT. See [LICENSE](LICENSE).
