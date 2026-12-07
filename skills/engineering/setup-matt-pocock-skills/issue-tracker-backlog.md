# Issue tracker: Backlog.md (External Workspace)

Shared lifecycle and CLI conventions for projects tracked in an external `Backlog.md` multi-project workspace (`C:\Users\EEO\Developer\Backlog.md\data\`). Each code repo's `docs/agents/issue-tracker.md` binds its own external project directory (`<project-dir>`) and points here, keeping code repositories completely clean.

## CLI conventions

Run all `backlog` commands with `<project-dir>` as the working directory (e.g., `Set-Location "<project-dir>"; backlog ...`):

- **List tasks**: `backlog task list --plain` (or `--json`)
- **View a task**: `backlog task view <ID> --plain`
- **Create a task**: `backlog task create "<title>" -s "待办" -l "ready-for-agent" --dep <blocker-id> --parent <parent-id>`
- **Edit status / assignee / labels / notes**: `backlog task edit <ID> -s "<status>" -a "@<agent>" --append-notes "<text>"`
- **Multi-project Web UI**: run `backlog browser --port 6420` from `C:\Users\EEO\Developer\Backlog.md\data\` (`backlog-workspace.yml`).

## Lifecycle transitions

Use the four statuses `待办`, `进行中`, `待验收`, `已完成` and verify the updated state with `backlog task view <ID> --plain`:

| Trigger | Target state | Required updates |
| --- | --- | --- |
| Confirmed ticket ready for development (incl. `/to-tickets` with `ready-for-agent`) | `待办` | Apply triage label per `triage-labels.md`; wire native `dependencies` (`--dep`) and `parent_task_id` (`--parent`) where applicable. |
| Start implementing a ticket | `进行中` | Set `-s "进行中"` and `-a "@<agent>"` (e.g. `@antigravity`, `@codex`) as the claim lock. Note branch/worktree in notes when running in parallel. If the task has a parent still in `待办`, also move the parent to `进行中`. |
| Implementation, tests, and review pass | `待验收` | Save screenshots/recordings to `<project-dir>\backlog\assets\`, reference them via `![label](assets/<file>)` with verifiable entry steps in implementation notes, check off completed AC items, and set `-s "待验收"`. Stop here for human acceptance. |
| Human accepts and authorizes commit | `已完成` | Commit code per ticket (`<type>(<scope>): <ID> <verifiable outcome>`), record acceptance result, evidence path, and full commit SHA in final summary/notes, set `-s "已完成"`, and commit the updated backlog files in `data\`. Close the parent only after all subtasks are accepted. |

## Exceptions and handoff

- **Blocked or paused**: Keep the current state. Add label `阻塞` (missing prerequisite) or `暂停` (intentionally shelved), record the resume condition in notes, and remove the label once unblocked.
- **Handoff or rejected review**: Reuse the original task. Append a one-line handoff in notes: `下一位｜工作停在哪里（分支/工作树/提交，注明未提交改动）｜下一步和验收依据`. If the same Agent continues, move back to `进行中`; if handing off, move to `待办` and clear assignee (`-a ""`) until the next Agent claims it on start.
- **Media & evidence**: Store screenshots/media in `<project-dir>\backlog\assets\` so the Web UI renders `![desc](assets/<file>)` inline; keep one shared recording per round and note timestamps per task.

## Wayfinding operations

- **Map**: Parent task labelled `wayfinder:map` in `<project-dir>`.
- **Child ticket**: Subtask (`--parent <map-id>`) with native `--dep` blocking edges and `wayfinder:<type>` label.
- **Claim**: Set `-s "进行中" -a "@<agent>"` before starting work.
- **Resolve**: Record the resolution in comments/notes (or `backlog task ask/answer/promote-answer` for ADRs), set `-s "已完成"`, and append a context pointer to the map's `Decisions so far`.
