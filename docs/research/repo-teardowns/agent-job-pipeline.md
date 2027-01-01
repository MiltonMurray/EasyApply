# agent-job-pipeline

Repository: https://github.com/bentcarroll/agent-job-pipeline. Commit read: `d423e87` (2026-11-06), version 0.1.0-beta.3. Code read, not run.

**Verdict (judgment): reject the code, study the design.** It is the closest of the four to what EasyApply wants to be, and its license prevents us from building on it.

## License comes first

The [Personal Evaluation License](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/LICENSE#L10) allows private use and modification. It does not allow redistribution, sublicensing or commercial use. EasyApply is public, so committing this code or a modified version would be redistribution. Ideas and general techniques can inform our design. Code should not be copied, and we should write our own version from a description of the behavior.

## Problem it solves

It watches employer job boards and the web on a schedule, screens postings against approved criteria, posts matches to Slack, helps prepare materials on request, and tracks application status from Gmail. It never applies or writes to an employer.

## How it works (verified)

1. A scheduled workflow fetches configured boards. The [first run records a baseline](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/src/index.ts#L100) without screening it, so only later postings count as new.
2. A second workflow searches the web through Serper and resolves links to known board types.
3. New postings go to a small model on Cloudflare Workers AI, which must answer through a structured tool call.
4. Code checks the answer against the policy. Results become match, no match or needs review.
5. A daily workflow reads Gmail, classifies application mail, and updates the ledger or asks in Slack.
6. Resume preparation is a separate local procedure run by Claude Code or Codex with Python PDF tools.

## Architecture and execution model (verified)

- Two Cloudflare Workers sharing one D1 (SQLite) database, using Cloudflare Workflows for durable steps. About 20,000 lines of TypeScript and Python in `src/` and `tools/`, excluding tests.
- It is a good example of a modest system that still takes failure seriously.

| Pattern | Evidence | Problem it solves |
| --- | --- | --- |
| Lease with a fencing token | [`leases.ts`](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/src/operations/leases.ts#L13) | Two runs at once, or a stale run that wakes up late |
| Ownership checked inside the write | [`fencedBatch`](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/src/operations/leases.ts#L45) | Losing the lease between the check and the write |
| Three attempts, then a one-year rest | [`retries.ts`](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/src/operations/retries.ts#L7) | One bad posting costing money forever |
| "Uncertain" as a result | [`query-provider.ts`](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/src/discovery/query-provider.ts#L28) | Silently repeating a paid call that may have succeeded |
| Quotes tied to the source text | [`evidence.ts`](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/src/discovery/evidence.ts#L41) | A model citing something the posting doesn't say |
| Reversible status changes | [`undoStatements`](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/src/lifecycle/decide.ts#L257) | A wrong email classification damaging the record |

## Dependencies and external services

- Cloudflare Workers paid plan, D1, Workflows and Workers AI. Slack. Serper. Optionally Gmail, and X data plus Anthropic for a news digest.
- Claimed cost: [about $15 to $17 a month](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/README.md#L33) for the core, or $23 to $25 with the digest, measured by the author on a private version at roughly 5,000 postings screened.
- Few runtime packages: one npm dependency and a handful of Python ones.

## Reusable capabilities

No code, because of the license. These ideas are worth reimplementing: the six patterns above, three-way verdicts with listed gaps, a first-run baseline, recording what a source did not provide instead of guessing, and separate approval of the criteria before any run.

## What it teaches about the Inbox Engine

- Email is read with the [read-only Gmail scope](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/tools/gmail-auth/auth.mjs#L13), and the prompt [treats mail as evidence, not instructions](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/src/lifecycle/classify.ts#L29).
- Each message gets a [receipt](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/schema.sql#L93), so overlapping searches don't process it twice.
- Email text is [kept out of the model gateway's logs](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/src/lifecycle/classify.ts#L113).
- The project warns that a Google app in Testing mode [normally loses sign-in after seven days](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/docs/release-notes.md#L40). This would break an unattended Inbox Engine, so it needs checking against Google's documentation early.

## Integration requirements

Running it as is needs Apple silicon, Node 22, Python 3.12, a paid Cloudflare account, a Slack workspace with a free `/job` command, and a Serper key. The runtime is tied to Cloudflare's APIs, so moving it elsewhere is a rewrite.

## Known limitations and risks

- **Young, with one author:** 11 commits over about a month, none since 2026-11-06.
- **Early reliability problems, openly documented:** before beta 3, [no scheduled work ever ran](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/docs/release-notes.md#L12) because of a timing check, and [17 of 36 postings](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/docs/release-notes.md#L8) were re-screened endlessly without reaching Slack. That was with a large test suite (about 545 test cases), which shows that offline tests miss platform behavior.
- **Incomplete acceptance:** [live Gmail consent and recovery](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/docs/release-notes.md#L30) remain unchecked by its own account.
- **The stronger checks are off in the example:** the sample configuration uses [`legacy` screening](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/examples/instance.json#L40), not the evidence mode that ties quotes to the text. The durable queue is also [off in the template](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/templates/wrangler.fixed.toml#L17).
- **Model latency:** at default effort the author measured [75 to 174 seconds per verdict](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/docs/release-notes.md#L11), and 7 to 17 at low effort.
- **Narrow sources:** Workday reads [at most 60 results per search term](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/src/sources.ts#L276), and only five board types can be configured directly.

## Security

Good practice throughout: signed Slack requests, an [allowlist for page fetches](https://github.com/bentcarroll/agent-job-pipeline/blob/d423e87149a3a7f14e82f9d40e398922670baca7/src/discovery/safe-fetch.ts#L55) with size and time limits, secrets kept out of chat, and a privacy scan in CI. The fetcher's own comment says it does not claim DNS pinning.

## Recommendation

- **Adopt or extend:** no, on license grounds alone.
- **Replace:** reimplement the patterns when a real requirement calls for each one. A system that runs once a day for one person may not need fencing tokens.
- **Worth doing:** if the code itself looks valuable, ask the author for permission.
