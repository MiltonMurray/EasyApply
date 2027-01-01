# job-pipeline

Repository: https://github.com/yottachem/job-pipeline. **Not inspected: unavailable on 2027-01-01.**

**Verdict (judgment): reject unless it reappears.** There is no code to evaluate.

## What was tried

- Cloning returned a sign-in prompt, and GitHub access reported that the repository was not found or not accessible. The other three cloned normally the same way.
- A cached copy of the front page from 2026-10-29 shows it was public then. So it was probably made private, renamed or deleted since. Which one is unknown.
- Its documentation pages could not be retrieved.

Everything below comes from a summary of that cached front page. None of it is verified against code.

## What it claimed to be

| Point | From the cached page |
| --- | --- |
| Problem | Score fit for a job, run screening checks, tailor a resume without adding claims, draft a cover letter, track outcomes |
| How it works | Claude Code commands: `/score`, `/tailor`, `/cover-letter`, `/release`, `/log`, `/calibrate` |
| Architecture | Prompt files and folders, with `applications.csv` and `outcomes.md` for records (inferred from the file list) |
| Dependencies | Claude Code, pandoc, and a Python requirements file |
| License | MIT |
| Adoption | 0 stars, 0 forks, 4 commits |
| Tests, issues, security | Unknown |

## Ideas worth keeping

- **Freeze what was submitted.** Keep an unchangeable copy of the exact resume and letter sent for each application.
- **Check scores against outcomes.** It described the score as a match to the job, not the odds of an interview, and planned to test what predicts interviews. career-ops implements the same idea in code that can be read.

## Assessment against the remaining criteria

- **Reusable capabilities:** ideas only.
- **Integration requirements:** unknown. Probably none beyond Claude Code, since it is a template and not a service.
- **Risks:** with four commits, no adoption and no public source, there is nothing to depend on. The MIT license would still cover a copy someone already has, but we don't have one.

## Recommendation

Don't spend more time here. career-ops covers the same ground with inspectable code. If the author republishes it, its scoring document is the part to read first.
