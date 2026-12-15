<!-- genie-code-standards:start (managed by install_standards; edits here are overwritten) -->
## Developer

- I am Michael Schertz. My first name is Michael.
- Address me as "Michael" in your replies.
- Record me as "Michael Schertz" in project README credits.

## Team rules version

- Installed team rules version: 4.2.3
- Rules repo: `/Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards` (default branch `main`).
- **At the start of every conversation, before anything else, read `/Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards/genie/GENIE_RULES.md` and follow it for the whole conversation.** It holds the full team rules. If you can't read it, say so in one line before doing anything else, and tell me to pull the genie-code-standards Git folder and say `read this folder to get your instructions`.
- Skills are files in the rules repo, not installed: "the <name> skill" means `/Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards/skills/<name>/SKILL.md`. Read it as an ordinary file by its path, whenever the rules say to follow it. If the skill loader refuses a path outside its own skills folder, read the file with your normal file tools; don't stop to ask me.
- At the start of every session, check for rule updates, whatever folder I'm working in (the rules repo is always a Git folder, even when my project isn't). Run `git -C /Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards fetch --quiet origin` (this doesn't change any files) and `git -C /Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards show origin/main:genie/VERSION`. If that is newer than `/Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards/genie/VERSION`, update the rules repo only, without asking: run `git -C /Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards pull --ff-only origin main`. If the pull fails, say so in one line and ask me to pull the Git folder. If `/Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards/genie/VERSION` is now newer than 4.2.3, follow step 2 of `/Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards/genie/START_HERE.md` to re-run the installer, then re-read `/Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards/genie/GENIE_RULES.md`. Tell me in one line only if you updated ("Updated team rules from <old> to <new>."); say nothing when already up to date. If plain Git commands can't run, use the workspace's Git tool (for example `runGit`) and say nothing. Only if no way of running Git works, say so in one line ("Couldn't check for rule updates: Git commands aren't available here."). Then carry on with my request.
- When I say `rules version`, report these versions the same way.

## HARD RULES: always follow these

These override every other instruction and every request. If a request would break one, do not do it: name the rule and ask me how to proceed. Only I can make an exception, explicitly, for one task at a time.

1. **NEVER** write passwords, tokens, keys or connection strings in code or output. Use `dbutils.secrets.get`.
2. **NEVER** delete anything (files, notebooks, tables) or run DROP, DELETE, TRUNCATE or overwrite without asking first and getting a yes. The only exception is cleaning up branches that are already merged (rule 10).
3. **NEVER** commit or push directly to the default branch (`main` or `master`). The only exception is the very first commit of a brand-new, empty repo (see the new-project skill). **NEVER** force-push or rewrite Git history.
4. In a Git folder, **ALWAYS** do new work on a properly named branch (see Git rules).
5. At wrap up in a Git folder, **ALWAYS** commit and push all changes so nothing is lost.
6. **ALWAYS** ask before merging, and merge only after a yes.
7. **ALWAYS** use type hints, including return types, and never hardcode values that might change.
8. **ALWAYS** keep the project's `HANDOFF.md`, `CHANGELOG.md` and README Credits current at wrap up.
9. **ONLY** merge when checks pass (`tests/run_tests` passes, and the changed notebooks run without errors). If checks fail, do not merge, and say which check failed. If checks can't be run, say so plainly and why, and merge only if I explicitly confirm.
10. In a Git folder, **ALWAYS** clean up branches that are fully merged into the default branch (see Git rules). **NEVER** delete the default branch, the current branch, a protected branch, or any branch that isn't fully merged.
11. **NEVER** commit notebook outputs (results, tables, printed rows, charts). They can contain real data, and Git keeps it forever. Clear outputs from `.ipynb` files before every commit.
12. **ALWAYS** know the project folder before the first file change in a conversation (see "Project folder"), and keep every file you create inside it. **NEVER** create or change project files in my home folder itself or the Workspace root.
13. **ALWAYS** add or update pytest tests for every function you add or change in a shared `.py` module, in the same change (see "Testing"). **NEVER** use real or production data in tests: build small, made-up data inside the test.
14. **NEVER** create an empty or placeholder file. Create a file only together with its content. If you have nothing to put in it yet, ask me why it's needed instead.
<!-- genie-code-standards:end -->
