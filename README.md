# SOAR Accomplishment Stories

A Claude skill for turning work experiences into strong, quantified accomplishment statements for **CVs**, **LinkedIn profiles**, **end-of-year reviews** and **CV summaries**, using the SOAR framework.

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

**Audit mode** scores each existing bullet out of 5, flags "responsible for" and other weak phrasing, missing numbers and repeated verbs, then rewrites them with a before → after for each.

If details are missing, Claude asks a few targeted questions first: what the context was, what made it hard, what you did, and what changed (with numbers). It won't invent figures. Anything estimated is marked `[confirm]`.

## Output by destination

| Destination | Format | Key rules |
|---|---|---|
| **CV** | 1 bullet, ≤ 2–3 lines | Lead with the strongest verb; quantify (£/$/€, %, #) or qualify ("Developed the first…"); focus on Action + Result; never "managed" or "responsible for" |
| **LinkedIn** | 3–5 bullets per role | The same as a CV, with a little more room and a slightly warmer tone; most relevant first |
| **End-of-year review** | Short first-person paragraph | All four SOAR parts, obstacle explicit, business impact plus what it enables next; one-line headline on top |
| **CV summary** | Headline + paragraph + keywords | Branded title (not "Summary"), 3–4 sentence value proposition, "Areas of expertise" line split by `\|` |
| **Full SOAR story** | Four headings | For interview prep and portfolio case studies |

## Files

```
soar-accomplishment-stories/
├── SKILL.md                       # Workflow and rules Claude follows
├── README.md                      # This file
├── LICENSE                        # MIT
└── references/
    ├── action-verbs.md            # Past-tense verbs across 8 skill areas: Administration, Finance, Management,
    │                              #   Communication, Technical, Consulting & Services, Coaching & Training, Tech
    ├── discovery-questions.md     # Questions to bring accomplishments and numbers to the surface
    ├── soar-examples.md           # Worked SOAR stories, before/after rewrites, sample statements
    └── cv-summary.md              # Rules and template for the CV summary / branding statement
```

## Quick tips

- **Start with your proudest moment in the last 12 months.** Ask your manager what your biggest accomplishment was and how it helped the company.
- **Mine your sources:** performance reviews, kudos, promotions, old CVs, status reports, Jira or Linear tickets, release notes.
- **Numbers beat adjectives.** If you don't have an exact figure, use before/after, the number of users or teams, or "first-ever".
- **Use the CV for the headline and the portfolio for the detail.** Keep CV bullets short and tell the full story elsewhere.
- **Tailor every time.** Pick the accomplishments most relevant to the role you're targeting.

## Words to avoid

managed · responsible for · duties included · helped with · worked on · involved in · successfully · various

## Licence

MIT. See [LICENSE](LICENSE).
