# recruiting-kit

A Claude skill for HR people who hire in the US, the EU or Armenia. It replies in the language you write in.

It helps with job criteria, job posts, interview scorecards and questions, CV evidence tables, and candidate emails. It does not score, rank, shortlist or reject candidates.

## Install in the Claude app

1. Download or clone this repository, then build the zip in its folder: `zip -r recruiting-kit.zip recruiting-kit -x '*.DS_Store'`
2. Open Settings, find Skills (code execution may need to be on), and upload `recruiting-kit.zip`.
3. Enable the skill and start a new chat.

Menu names can differ by plan and app version. In a company workspace an admin may need to allow skills.

## Try it

- "Write a job post for a sales manager in Yerevan."
- "Make an interview scorecard for a support agent in Berlin."
- "Show the evidence in this CV against our criteria."

## Before using it on real candidates

- **It is not legal advice.** The law notes were checked on 2026-12-03 and will go out of date. Have a lawyer confirm them.
- **CV review can be regulated even without scores.** By our reading of draft EU guidelines, matching CVs to criteria is likely high-risk use, with duties from 2 December 2027. GDPR applies now.
- **Armenia:** by our reading, sending a CV to a foreign AI service needs consent and a check of the transfer route.
- **US:** NYC, Illinois, California and Colorado have their own duties.
- **Rules are instructions, not locks.** Claude can make mistakes. Read the original CV yourself.
- Remove names, photos and other personal details before pasting.

## What was checked

- The nine scenarios in `evals/scenarios.md` were run with Claude Code (Sonnet) on 2026-12-03; replies are in `evals/results/` (not committed). They were not run in the Claude app, and one run each does not prove consistent behaviour.
- Key legal claims were compared with the source texts; see `RESEARCH.md` for what rests on secondary sources.

## Limits

- The check before CV review relies on your answers. The skill cannot verify them.
- Not covered: much of background checks, offer-letter law, E-Verify, and national work-permit rules in EU countries.

## Update

Edit files in `recruiting-kit/`, then rebuild: `zip -r recruiting-kit.zip recruiting-kit -x '*.DS_Store'` (delete the old zip first).
