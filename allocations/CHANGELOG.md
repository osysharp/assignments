# Osysharp.Assignments.Allocations — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AllocationLine` → `Allocation.Line` (a class)
  - `AllocationsOf(…)` → `Allocation.OpenFor(…)`
  - `Amount(pool, …)` → `pool.InUnits(…)`
  - `AskFor(pool, …)` → `pool.AskFor(…)`
  - `Claim(pool, …)` → `pool.Claim(…)`
  - `CorrectPool(pool, …)` → `pool.Correct(…)`
  - `CutAllocation(claim, …)` → `claim.Cut(…)`
  - `LeftIn(pool)` → `pool.Left()`
  - `NewPool` → `SharedPool.NewPool` (a class)
  - `NotEnoughLeft` → `SharedPool.NotEnoughLeft` (a class)
  - `OpenPool(…)` → `SharedPool.Open(…)`
  - `PoolBy(…)` → `SharedPool.WithKey(…)`
  - `PoolOf(…)` → `SharedPool.Overview(…)`
  - `PoolView` → `SharedPool.View` (a class)
  - `ReleaseAllocation(claim, …)` → `claim.Release(…)`
  - `RenamePool(pool, …)` → `pool.Rename(…)`
  - `UseAllocation(claim, …)` → `claim.Use(…)`
  - `WaitingWorkKey(claim)` → `claim.WaitingWorkKey()`
- No longer public, so a project cannot call them: `ClaimUnder(…)`, `EndWaitingWork(…)`, `GiveBackWhenCalledOff(…)`, `GiveBackWhenDone(…)`, `GiveBackWhenFailed(…)`, `HoldersOf(…)`, `LineOf(…)`, `RequireClaimable(…)`, `ServeWhoWaits(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Assignments.Allocations@2;`, then the calls above.
