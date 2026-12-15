# Handoff: Genie Code Standards

**Last updated:** 2026-12-14 by Michael Schertz · **Branch:** docs/merge-behavior-clarification

## Done this session

- Added an explicit developer permission prompt to the standards-refresh rule in `genie/GENIE_RULES.md` and the developer instructions template (`templates/assistant_instructions.template.md`) so Genie asks before running git on the standards repo each session. The prompt text is: "Is it OK to refresh the standards repo now? Your Genie standards say to refresh /genie-code-standards each session so rules stay current. To do this I need your permission." Genie only runs the git fetch/pull if the developer replies "yes".
- Clarified merge behaviour in `genie/GENIE_RULES.md` so that when you say `merge`, Genie merges the current non-default branch into `main` after you explicitly approve, without you having to name `main` or the branch when there is only one non-default branch with changes. If there are multiple candidate branches, Genie must ask which one to merge. Genie never auto-merges.

## Decisions made this session

- Standards refresh remains automatic in behaviour but must now be preceded by an explicit, standardised consent prompt in both the rules and the developer instructions template. This satisfies Databricks workspace requirements for user approval before git operations in shared repos.

## Still to do (in order)

0. **Maintainer, outside this repo:** bring the local branch `fix/gitlab-copy` (2.3.0 work, never pushed) up to date with the new layout before using it. The local branch `docs/handoff-next-iteration` is obsolete; delete it.
1. In Databricks, clone the repo as a Git folder and say `we are working in the genie-code-standards folder`. Confirm Genie Code runs the install check from `AGENTS.md` and can run `install/install_standards`.
2. Run `tests/genie-behaviour-checks.md` in Agent mode. Most important: check 2 (rules load even on a one-line question), checks 3–7 (install check, fallback phrase and automatic update) and check 15 (README images left alone).
3. Demo on a throwaway project: `new project test`, add one shared function with a test, `wrap up`, then `clear`, `exit`, `continue test`.
4. Check the pipeline template in a GitLab project: follow `docs/gitlab-setup.md`, add the pipeline to the test project, and confirm every job runs (the `tests` job needs Java and PySpark in the runner).
5. Open the deck in Databricks with `displayHTML` and check it displays and navigates.
6. Fix anything that didn't work, raise `VERSION`, and merge through a pull request.

## Decisions needed

- None.

## Future improvements

- Add a standards-check script and optional GitLab job that compares project copies of AGENTS, README, .gitignore and .gitlab-ci.yml to the templates in this repo. Start as a warning-only job (allow_failure: true) in a pilot project, then opt projects into strict mode (allow_failure: false) once they are clean, so template-governed files cannot drift without an intentional template change.

## How to run and test

- **Tests (no Spark needed):** `pip install -r requirements-dev.txt`, then `pytest tests` from this folder.
- **Install for yourself (Databricks):** say `read this folder to get your instructions`, or open `install/install_standards` and click Run all.
- **Check the version:** say `rules version` to Genie Code, or run `install/install_standards` in check mode.
