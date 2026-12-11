## CodeHealth MCP

- Treat the repository as a Windows/.NET application. Preserve process identity validation, fail-closed mutation behavior, in-memory session restore baselines, and explicit no-control test isolation.
- After changing code, run `code_health_review` on each changed source file.
- If Code Health drops, fix the issue and rerun the review before continuing.
- Use `code_health_score` to record before-and-after file scores.
- Before every commit, run `analyze_change_set` against `main` and `pre_commit_code_health_safeguard`.
- Do not disable CodeScene rules, exclude changed files, or alter thresholds to improve a score.
- Run `dotnet test ProcessCoreOptimizer.slnx` and a solution build after code changes.
- Do not run tests or examples that mutate real processes, affinity, CPU Sets, priority, startup configuration, or user data outside the test isolation mechanisms.

