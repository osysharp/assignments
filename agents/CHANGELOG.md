# Osysharp.Assignments.Agents — changes

## 3.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AgentWorkStart` → `AssignedWork.AgentWorkStart` (a class)
- No longer public, so a project cannot call them: `Charged(…)`, `Clip(…)`, `CostToCount(…)`, `ResultWords(…)`, `SettleAttached(…)`, `SettleWork(…)`, `SkillWords(…)`, `StateOf(…)`, `StillGoing(…)`, `WasChargedTo(…)`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Assignments.Agents@3;`, then the calls above.
