# CodeScene Remediation

## Baseline

- Date: 2026-12-11
- Repository: 9Erza/ProcessCoreOptimizer
- Branch before changes: `9erza-processcore-audit`
- GitHub/main synchronized with the worktree: yes
- CodeScene MCP default configuration: project 88997 (FrameHub), excluded from ProcessCoreOptimizer analysis
- Installation verification: 5/6 PASS; missing repository agent instructions at baseline
- Debug build: PASS
- Tests: 309 passed, 3 skipped, 0 failed

## Baseline local Code Health

| File | Score |
|---|---:|
| ProcessCoreOptimizer/ViewModels/MainViewModel.cs | 3.71 |
| ProcessCoreOptimizer/Services/ProcessService.cs | 5.62 |
| ProcessCoreOptimizer/Services/OptimizationService.cs | 5.51 |

The 88997 hotspot list belongs to FrameHub and is not used as evidence for ProcessCoreOptimizer.

## Remediation log

| Stage | Status | Changes | Before | After | Tests | PR |
|---|---|---|---:|---:|---|---|
| CodeHealth instructions | Complete | Added repository-local agent instructions | 5/6 | 6/6 | PASS | PR #22, merged |
| OptimizationService | Complete | Centralized skip results and split baseline/core/priority/EcoQoS mutation stages | 5.51 | 5.90 | 309 passed, 3 skipped; Debug build PASS | PR #22, merged |
| MainViewModel refresh | Complete | Split refresh cadence, background watcher, and full UI scan stages | 3.71 | 3.92 | 309 passed, 3 skipped; Debug build PASS | PR #23, merged |
| ProcessService drift | Complete | Split priority and core/CPU-Sets drift reads; unknown reads remain unknown | 5.62 | 6.33 | 309 passed, 3 skipped; Debug build PASS | PR #24, merged |
| Final audit | Complete | Revalidate merged main, test/build, and remaining hotspots | 6/6 verify; final builds/tests PASS | See file scores below | 309 passed, 3 skipped; Debug build PASS | Pending |

## Final local file scores

| File | Baseline | Final | Change |
|---|---:|---:|---:|
| ProcessCoreOptimizer/ViewModels/MainViewModel.cs | 3.71 | 3.92 | +0.21 |
| ProcessCoreOptimizer/Services/ProcessService.cs | 5.62 | 6.33 | +0.71 |
| ProcessCoreOptimizer/Services/OptimizationService.cs | 5.51 | 5.90 | +0.39 |

## Remaining debt and limitations

- `MainViewModel` remains a low-cohesion, high-function-count module. The refresh lifecycle was isolated safely, while the remaining factory-reset, profile, and rule workflows require additional behavior-focused tests before riskier decomposition.
- `TryReadProcessDefaultCpuSets`, `SetEcoQos`, `MatchesExpectedIdentity`, and `ApplyCoreOptimization` retain complex Win32 branches. These are protected OS mutation/read paths; further extraction should be incremental and accompanied by mocked and environment-gated tests.
- The configured CodeScene project is FrameHub (88997), not ProcessCoreOptimizer. FrameHub results were excluded, and no ProcessCoreOptimizer global Cloud score or Cloud hotspot dataset was available from this environment.
- Real system-mutating tests remain intentionally skipped outside the isolated test environment.
- No performance benchmark demonstrated a user-visible gain; changes were maintainability refactors with no speculative performance optimization.

## Known priorities

1. Extract named workflow stages from `MainViewModel.RefreshStatisticsAsync`, `RefreshProcessRows`, `ApplyRuleDecision`, and the factory reset path.
2. Split `OptimizationService.ApplyProfileToPid` into identity, cache, pre-mutation, mutation, and result stages.
3. Reduce `ProcessService.DetectDrift`, `TryReadProcessDefaultCpuSets`, and `SetEcoQos` complexity.
4. Expand safe regression coverage for lifecycle, rollback, identity mismatch, and partial OS mutations.
5. Audit timer/polling ownership and resource disposal.
