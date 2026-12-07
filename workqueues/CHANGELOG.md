# Osysharp.Assignments.WorkQueues — changes

## 2.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AssignmentRequestIds(…)` → `AssignmentRequests.Waiting(…)`
  - `AssignmentTagOf(…)` → `AssignmentTag.OfRequest(…)`
  - `RequestWork` → `AssignmentRequests.RequestWork`
  - `AssignmentWaits` → `AssignmentRequests.AssignmentWaits`
- The handlers that keep a request in step with its assignment are internal, and its helpers private: nothing outside
  the kit called them.
- No longer public, so a project cannot call them: `AttachRequest(…)`, `OpenRequestIds(…)`, `OpenWorkOf(…)`, and the constant `AgentWorkWaits`. They are the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Assignments.WorkQueues@2;`, then the calls above.
