# Repository teardowns: four job-search projects

Snapshot date: 2027-01-01. Scope: the four starting repositories only. The wider landscape, the Inbox Engine and the requirements are separate work.

## How to read this

- **Verified** means read in the source at the pinned commit, or returned by an API on the snapshot date. Links go to that commit.
- **Claimed** means the project says so and it was not reproduced.
- **Judgment** means an opinion or recommendation.

All code was read, not run: no installs, builds or test suites. Statements about tests therefore mean "these tests exist", not "these tests pass".

| Report | Commit read | Verdict (judgment) |
| --- | --- | --- |
| [career-ops](career-ops.md) | `4b5008a` (2026-12-31) | **Reuse selectively.** Best source of job-board adapters. Don't build on it as a platform. |
| [Jobs_Applier_AI_Agent (AIHawk)](aihawk.md) | `a0ed6e1` (2026-12-29) | **Reject as a dependency, borrow three designs.** Discovery and applying live in a closed paid service. |
| [agent-job-pipeline](agent-job-pipeline.md) | `d423e87` (2026-11-06) | **Reject the code, study the design.** Closest to our goal, but its license rules out reuse in a public repository. |
| [job-pipeline](job-pipeline.md) | none: unavailable | **Reject unless it reappears.** Not reachable on the snapshot date, so the code was not inspected. |

## Comparison

| | career-ops | AIHawk | agent-job-pipeline | job-pipeline |
| --- | --- | --- | --- | --- |
| What it is | Local toolkit driven by an AI coding CLI | Hosted product plus open client and server | Personal scheduled pipeline on Cloudflare | Claude Code template (claimed) |
| Language | JavaScript (ESM), Go, TypeScript | Rust | TypeScript, Python | Unknown |
| Execution | Commands and agent sessions, on demand or by OS scheduler | Web server, terminal client, MCP server | Cron plus durable workflows | Interactive commands (claimed) |
| State | Markdown and TSV files, SQLite as a derived index | Postgres | Cloudflare D1 (SQLite) | Files and a CSV (inferred from the file list) |
| Job sources | 212 adapter modules | Tsenta's API | 5 fixed board types, plus web search that also resolves Oracle | Pasted descriptions (inferred) |
| Fit decision | LLM judgment, 1 to 5 | Word-list rules, then an optional LLM score | LLM verdict checked by rules | LLM score (claimed) |
| Reads email | Labeled leads and pasted or saved replies | Its own inbox address | Gmail, read-only | No sign of it |
| Submits applications | No | Yes, through Tsenta | No | No sign of it |
| License | MIT (employer data CC BY 4.0) | MIT, but the required `tsenta` crate is not open source | Personal evaluation only | MIT (claimed) |
| Stars | 85.1k (cached 2026-11-27) | 32.8k (cached 2026-12-08) | 0 (cached 2026-11-09) | 0 (cached 2026-10-29) |
| Commits in history | 6,625 | 1,146, starting 2026-09-30 | 11 | 4 (cached page) |

Star counts come from cached GitHub pages, not a live API, so treat them as approximate. They measure attention, not quality: the repository closest to our goal has none.

## What the four show together

1. **Discovery is mostly deterministic.** career-ops and agent-job-pipeline both read public job-board endpoints with plain code and keep the model for judgment. The hard part is breadth and upkeep, not intelligence. That is the strongest case for reuse.
2. **An LLM fit score is noisy and can be expensive.** career-ops measured 0.38 points of average movement between identical Haiku 4.5 runs, and about $1.26 per evaluation on Opus 5.5. Its apply line is a fixed 4.0, so noise near the line changes the decision. There is no human ground truth in that data. ([details](career-ops.md#measured-evaluation-quality))
3. **Three different answers to "don't fabricate experience":**
   - career-ops lets the model write freely, then checks the text with a 6,920-line heuristic verifier.
   - AIHawk makes the model pick existing resume lines by number. Employers, titles and dates are outside what it can edit, and a reworded line that adds facts is reverted.
   - agent-job-pipeline relies on a written procedure with claim-to-fact references and human review.

   Judgment: constrain the output structure first, as AIHawk does, and use text checks as a second layer. Checking free prose afterwards is an endless list of edge cases, which career-ops' commit history shows.
4. **Reliability machinery appears where work is scheduled or irreversible.** AIHawk stores the request and its idempotency key before calling out. agent-job-pipeline uses leases with fencing tokens, bounded retries and an explicit "uncertain" outcome. career-ops, which a person drives, gets by with locks and atomic file writes.
5. **Job postings are hostile input, and isolation varies widely.** AIHawk runs the model with no tools. career-ops screens the posting text, but its default batch worker runs Claude Code with permission checks off.
6. **Email is the thinnest area.** Only agent-job-pipeline continuously interprets application email, and only for job status. None covers a general Inbox Engine.

## Build or reuse, for these four only (judgment)

| Capability | Lean | Why |
| --- | --- | --- |
| Job-board adapters | Reuse or port from career-ops | MIT, broad, active. Costly to rebuild and maintain. |
| Normalized job model | Design our own, informed by career-ops and agent-job-pipeline | Both record "unknown" separately from "no", which is worth copying. |
| Deduplication | Build, using their edge cases as test cases | Identity rules depend on our data model. |
| Matching | Experiment before deciding | Rules are cheap and explainable, LLMs read nuance. Likely both, in that order. |
| Resume tailoring | Build on the constrained-edit idea | Meets the no-fabrication rule by construction for the riskiest fields. |
| Scheduling, retries, state | Use an established library | The patterns are standard. No repository here offers a reusable component. |
| Submitting applications | Leave out for now | High consequence, and the one implementation depends on a paid third party. |

## Assumptions worth challenging

- **"We need to build a Career Engine."** career-ops already covers much of the listed scope. If getting results soon is the priority, using it as is beats building. Building is justified by control, by integration with the Inbox Engine and by learning, and it is better to say so.
- **"Continuous" discovery.** None of the three projects read needs constant polling. agent-job-pipeline runs at configured times of day. A daily or twice-daily run may meet the real need with much less infrastructure.
- **"Rank" implies a precise score.** The evidence supports coarse bands with reasons better than a decimal score.

## Suggested feasibility experiments

1. **Coverage.** List 30 to 50 target employers privately and count how many career-ops adapters can read. This decides reuse versus build for discovery.
2. **Score stability.** Hand-label 30 postings, then compare rules only, one LLM call, and rules followed by an LLM. Measure agreement, repeatability and cost.
3. **Constrained tailoring.** Try select-and-reword editing on a synthetic resume, with planted attempts to add facts, and count what gets through.

## Open questions

- Is running a Node process beside the main application acceptable, or must adapters be ported to the main stack? Every cross-language reuse option depends on this.
- Is a paid hosted service that stores a resume acceptable at all? If not, AIHawk is out entirely, not just as a dependency.
- Could job-pipeline's author be asked whether it was made private or removed?

## Limits of this review

- Issues were sampled from cached pages, because live issue data was not reachable. Counts are dated where used.
- Nothing was executed, so setup effort, real coverage and real accuracy are unmeasured.
- License notes are a plain reading, not legal advice.
