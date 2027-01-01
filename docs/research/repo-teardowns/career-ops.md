# career-ops

Repository: https://github.com/career-ops-hq/career-ops. Commit read: `4b5008a` (2026-12-31), version 2.0.0. Code read, not run.

**Verdict (judgment): reuse selectively.** Take the job-board adapters and their test cases. Don't fork it or build on it as a platform.

## Problem it solves

One person runs a careful job search from an AI coding CLI: find postings, evaluate them, tailor a resume, track applications. It [never submits](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/ARCHITECTURE.md#L11), and advises against applying [below 4.0 out of 5](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/AGENTS.md#L207).

## How it works (verified)

1. `scan.mjs` loads adapters from `providers/`, reads public job boards without a model, filters, deduplicates and appends to a Markdown inbox.
2. An AI CLI reads prompt files in `modes/` and writes a structured report with a 1 to 5 score. The global score is a [holistic judgment with no formula](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/modes/_shared.md#L88).
3. Scripts render the resume, and a fact checker compares it with the source resume.
4. Workers write one TSV per result, and `merge-tracker.mjs` merges them into the tracker table.

## Architecture and execution model (verified)

- A flat set of Node scripts plus prompt files. No service is required. A Next.js web UI and a Go terminal dashboard are optional.
- [Files are the source of truth](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/ARCHITECTURE.md#L22). SQLite is only a derived index. This suits one local user and is awkward for concurrent or remote use.
- Concurrency is handled with [directory locks](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/tracker-utils.mjs#L828) and atomic writes. Scans run [10 at a time](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/scan.mjs#L203) by default.
- Batch mode starts one headless CLI process per job, with state in a TSV so it can resume.

## Dependencies and external services (verified)

- Seven [runtime packages](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/package.json#L127), including Playwright, `undici` and `js-yaml`. Needs Node 22.19 or later.
- An AI CLI or an API-compatible model. Gemini, OpenAI-compatible and Ollama evaluators are included.
- An optional shared listings server run by the maintainer, used only after [consent](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/AGENTS.md#L220).

## Reusable capabilities

| Capability | Evidence | Fit |
| --- | --- | --- |
| Job-board adapters | 212 modules in `providers/`, with a documented [job shape](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/providers/_types.js#L18) | High. Mostly small and separate from the AI parts. |
| Rate-limit handling | The Greenhouse adapter [retries throttled 403s but not bot challenges](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/providers/greenhouse.mjs#L41) | High, as knowledge. |
| Deduplication rules | [URL](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/scan.mjs#L2693), [company and role](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/scan.mjs#L3497) and [requisition](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/scan.mjs#L3589) keys | Medium. Copy the cases, not the 7,956-line file. |
| Employer registry | `employers/`, CC BY 4.0 | Medium. Needs attribution. |
| Outcome calibration | `calibrate.mjs` [excludes applications still in flight](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/calibrate.mjs#L21-L32) and hides rates on small samples | High, as an idea. |
| Gmail lead import | [Skips mail that fails authentication](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/plugins/gmail/index.mjs#L165) and marks a message done only after its leads are stored | Medium, as a pattern. |

## Integration requirements

Adapters are ESM modules that receive a context object with HTTP helpers. From Node they can be imported with a small wrapper. From any other language, the choices are a Node process that prints JSON, or a port. The process boundary is cheaper to start, and a port avoids a second runtime.

## Measured evaluation quality

The project published a [bake-off](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/evals/results/README.md) of about 107 runs on 15 synthetic cases (2026-09-28). These are its numbers, not reproduced here.

| | Haiku 4.5 | Sonnet 5 | Opus 5.5 |
| --- | --- | --- | --- |
| Mean cost per evaluation | $0.25 | $1.27 | $1.26 |
| Median time | 2.6 min | 5.5 min | 2.3 min |
| Score change between identical runs | 0.38 | not measured | 0.06 |
| Output met the full schema | 0% | 92% | 100% |

It states there is [no human ground truth](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/evals/results/README.md#L12-L14): agreement is measured between models. At these prices, 100 full evaluations would cost roughly $126 on Opus 5.5, so cheap filtering must come first. Newer models have since replaced Haiku 4.5 and Sonnet 5 in its defaults.

## Maintenance and tests (verified)

- Very active: 1,563 commits in December 2026, from 199 author names. That is healthy, and it also means constant change for anyone tracking it.
- 2,331 test files. The architecture document says merges require Linux, macOS and Windows test runs.
- 237 open issues on a page cached 2026-10-27, and 301 open issues with 147 open pull requests on one cached 2026-11-27.

## Security

- **Good:** private-address blocking, a [marked envelope for untrusted text](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/lib/untrusted-input.mjs#L49) and a [guard that cleans each posting](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/batch/batch-runner.sh#L1236-L1246) before a batch worker reads it. If the guard can't run, the job fails.
- **Risk:** the default batch worker runs [`claude -p --dangerously-skip-permissions`](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/batch/batch-runner.sh#L2845) while reading stranger-written text. MCP servers are disabled, but shell and file tools are not. The project's own guidance says [not to add such flags to a new spawner](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/modes/_headless.md#L46). Judgment: don't use batch mode outside a container.
- **Risk:** plugins run in the same process. The code says their limited context is [not a sandbox](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/plugins/_engine.mjs#L18).

## Known limitations and risks

- [`verify-cv-facts.mjs`](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/verify-cv-facts.mjs#L5507) is 6,920 lines of pattern matching over prose, with fixes still landing in the last week of December. It catches real problems and can't be complete.
- Single files of 3,000 to 8,000 lines make partial reuse harder than the folder layout suggests.
- Site terms on automated access vary and were not reviewed here. The project leaves [compliance to the user](https://github.com/career-ops-hq/career-ops/blob/4b5008a3db2a0c406f68a4348960b4ddc45a1ba9/LEGAL_DISCLAIMER.md).
- License: MIT for code. The name is covered by a separate trademark policy.

## Recommendation

- **Adopt:** nothing wholesale for the Career Engine. It is worth using as is for a personal trial, since it would show what the workflow feels like.
- **Extend or port:** adapters for the boards that matter, pinned to a commit.
- **Replace:** scoring, storage and orchestration.
- **Reject:** batch mode with permission checks off.
