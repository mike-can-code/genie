# Test Results — 2026-12-14

**Pytest run in /Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards with bytecode and assertion rewrite disabled**

```
Running pytest in /Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards with PYTHONDONTWRITEBYTECODE=1 and PYTEST_ADDOPTS=--assert=plain
============================= test session starts ==============================
platform linux -- Python 3.12.3, pytest-8.4.2, pluggy-1.5.0
rootdir: /Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards
plugins: anyio-4.10.0
collected 81 items

tests/test_rules_consistency.py .............FF.............F.FF.............F.[ 49%]
tests/test_standards_lib.py .................................................... [100%]

=================================== FAILURES ===================================
____________________ test_named_repo_paths_exist[AGENTS.md] ____________________
AssertionError: AGENTS.md names a missing file: docs/social-preview.gif
____________________ test_named_repo_paths_exist[README.md] ____________________
AssertionError: README.md names a missing file: docs/social-preview.gif
__________________________ test_start_command_is_gone __________________________
Exception: subprocess.CalledProcessError: Command '['git', '-C', '/Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards', 'ls-files']' returned non-zero exit status 128.
_______________________ test_no_personal_data_or_secrets _______________________
Exception: subprocess.CalledProcessError: Command '['git', '-C', '/Workspace/Users/michael.schertz.civ@mail.mil/genie-code-standards', 'ls-files']' returned non-zero exit status 128.

... (output truncated for brevity, see full console for detail)
```

**How tests were made to work:**
- Set `PYTHONDONTWRITEBYTECODE=1` and `PYTEST_ADDOPTS=--assert=plain` to avoid writing __pycache__ and .pyc files (which workspace storage blocks).
- Launched `pytest` from repo root.
- This avoids the admin requirement and allows most tests to run, but some fail due to missing files or absence of a workspace Git repo context.
