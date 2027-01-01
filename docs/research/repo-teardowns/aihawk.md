# Jobs_Applier_AI_Agent (AIHawk)

Repository: https://github.com/feder-cr/Jobs_Applier_AI_Agent. Commit read: `a0ed6e1` (2026-12-29). Code read, not run.

**Verdict (judgment): reject as a dependency, borrow three designs.**

## It is no longer the project its reputation describes

AIHawk became known as an open-source Python bot that applied to jobs through a browser. That code is gone from this repository. On 2026-12-27, commit [`387b618`](https://github.com/feder-cr/Jobs_Applier_AI_Agent/commit/387b618e) removed the remaining TypeScript site and Python terminal, leaving Rust only. The visible history starts on 2026-09-30. Older articles and tutorials describe something else.

## Problem it solves

A person uploads a resume, picks jobs, reviews the filled-in form and sends it. It is a consumer product with a website, a terminal client and an MCP server.

## How it works (verified)

1. The server asks Tsenta, a third-party API, for jobs.
2. A rules engine scores each job against the resume.
3. Optionally, the person's own ChatGPT or Claude plan scores jobs, tailors the resume and drafts answers on their computer.
4. The server asks Tsenta to fill in the employer's form. Review is [on by default](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/crates/server/src/applications/start.rs#L89), and a person can turn it off for a list of jobs.

**The important part is not here.** The README says the service that finds jobs and sends applications [is not in this repository](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/README.md#L86). One module is [the only place that talks to it](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/crates/server/src/service/mod.rs#L1).

## Architecture and execution model (verified)

- A Rust workspace: website, server, terminal client, and libraries for matching, resumes and storage. About 110,000 lines in `crates/`, `apps/` and `xtask/`, tests included.
- Postgres holds state, including a task queue for AI work. Tasks are handed out under a [database lock](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/crates/server/src/ai/tasks.rs#L62) with a time limit and three tries.

## Dependencies and external services

- **Tsenta** for jobs, applying and a mailbox. Its client crate is [not open source](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/NOTICE#L28-L30), and crates.io lists its license as "non-standard".
- Postgres, an email sender, a payment provider and Vercel for the hosted site.
- Price: 25 free applications, then [$0.06 each](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/README.md#L78).
- Judgment: this is close to a showcase for Tsenta. The README names it as sponsor, and [`crates/LICENSE`](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/crates/LICENSE) gives Tsenta, Inc. the copyright. Expect the roadmap to follow that business.

## Designs worth borrowing

**1. Tailoring that can't touch the risky fields.** The model returns line numbers and new wording. Code applies them to the person's own resume, so an [employer, title or date is out of reach](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/crates/server/src/ai/tailor.rs#L92). A reworded line that adds a fact is [put back to the original](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/crates/server/src/ai/tailor.rs#L174), using [deterministic checks](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/crates/resume/src/tailored.rs#L17). Its documentation admits these can't catch every claim, so a person still approves each change.

**2. Sending at most once.** The row, the exact request and an idempotency key are stored before the call. A [unique index](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/crates/store/migrations/002_applications.sql#L36) prevents two live attempts for one job. A [retry sends the same request with the same key](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/crates/server/src/applications/send.rs#L23), and "no answer" is treated differently from "refused". This applies to any irreversible action, including sending email.

**3. Running a model on hostile text.** Claude Code is started with [no tools, no MCP servers, no settings and restricted file access](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/apps/terminal/src/plans/claude/program.rs#L46). A comment notes that without the restriction, text such as `@~/.ssh/id_rsa` in a posting could pull in a local file.

## Also interesting: matching without AI

`crates/matching` gives a 1 to 5 value and a reason [using word lists and points only](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/crates/matching/README.md#L3). It is free, repeatable and explainable. It is about 3,800 lines, MIT, and depends only on a sibling crate and a Unicode library. It covers seven languages and all professions, which is more than we need, and its weights are hand-set with no published accuracy data. It makes a good baseline to compare an LLM against.

## Integration requirements

Using the product means an AIHawk account or a Tsenta key, and sending a resume and personal details to outside companies. Reusing only `matching` means a Rust build behind a process boundary.

## Maintenance and tests (verified)

- Active, but concentrated: two people made every commit between 2026-12-20 and the snapshot.
- 1,271 test functions. CI runs formatting, lints and tests against Postgres.
- Only one open issue on a page cached 2026-12-16, and three items on one cached 2026-12-08. With 32.8k stars, that says little about quality either way.
- Every change to the terminal program on `main` becomes a release, and the install script fetches the latest each time it runs. It checks hashes, but that is still an unpinned update channel.

## Security and privacy

- **Good:** personal data is [encrypted per person](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/SECURITY.md#L28), an AI agent has no way to send an application, and the security document lists accepted risks openly.
- **Risk:** some employers' sites [save a draft during review](https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/a0ed6e1d30ec79c73b411659baf17ccd4a1dc3c7/SECURITY.md#L42), so an employer may see data before approval.
- **Risk:** a resume, answers and employer mail sit with two companies.

## Recommendation

- **Adopt or extend:** neither.
- **Borrow:** the three designs above, and the matching rules as an experiment baseline.
- **Reject:** the application service, unless auto-filling forms becomes a requirement and the data sharing is acceptable.
