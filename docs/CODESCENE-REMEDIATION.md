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
| ProcessService drift | In progress | Split priority and core/CPU-Sets drift reads; unknown reads remain unknown | 5.62 | 6.33 | 309 passed, 3 skipped; Debug build PASS | Pending |

## Known priorities

1. Extract named workflow stages from `MainViewModel.RefreshStatisticsAsync`, `RefreshProcessRows`, `ApplyRuleDecision`, and the factory reset path.
2. Split `OptimizationService.ApplyProfileToPid` into identity, cache, pre-mutation, mutation, and result stages.
3. Reduce `ProcessService.DetectDrift`, `TryReadProcessDefaultCpuSets`, and `SetEcoQos` complexity.
4. Expand safe regression coverage for lifecycle, rollback, identity mismatch, and partial OS mutations.
5. Audit timer/polling ownership and resource disposal.
