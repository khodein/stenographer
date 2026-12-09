# Orchestration mode

Enable this mode only on explicit request, for example “Enable Stenographer in orchestration mode for ZOOZ-1234.” Use the full script invocation from `SKILL.md` and run commands from the working repository.

```text
transcripts/<repository>/<task-key>/
  orchestrator.md
  sunny-agent.md
```

Each log can have its own digest. The directory name comes from `--name` and follows the standard task key rules.

## Orchestrator

1. Use the task key from the request or the current branch name if the user did not supply a key. To recover context, find the task with `list --orchestrate`. For a new task, run `init --name <key> --orchestrate --task "<short title>"`. To continue, read the relevant events with `context` and `show`, then run `resume`. Record the user's request as a `user-request` or `user-addition` event. Pass `--name <key> --orchestrate` on every operation targeting the coordinator log.
2. Before starting a worker, choose a unique name such as `sunny-agent`. Fill in the [template](assets/agent-task.md) in a temporary UTF-8 file. Include only the context, permissions, related files, and completion criteria the worker needs. Create the log with `init --name <key> --orchestrate --agent <name> --task-file <task-file-path>`. Save the absolute path printed by the script.
3. Start the worker with the available agent tool. State that Stenographer is enabled for the subtask. Provide the absolute paths to `SKILL.md`, the worker log, and the working repository, along with the task key and worker name. Ask the worker to open its assigned log first and follow the Worker section. Record the delegation in the coordinator log with a link to the worker log.
4. After the worker signals `finish` or sends its final response, open its log with `show --name <key> --orchestrate --agent <name>`. Check the status and final entry against the completion criteria. If the worker was interrupted, the result is missing, or the statuses disagree, record the actual state and decide whether work needs to continue. Record findings, verified results, significant constraints, and a link to the worker log in `orchestrator.md`. Share results within the scope of the user's request.
5. Keep the coordinator log active while the task is ongoing. At completion, record the final response according to `SKILL.md`, then run `finish --name <key> --orchestrate`.

## Worker

1. Open your assigned log and read the full assignment, then read `SKILL.md` and these instructions. Work from the repository provided by the orchestrator. The orchestrator has already created your log. Pass `--name <key> --orchestrate --agent <name>` on every operation and write only to your assigned log. Before continuing a completed or blocked subtask, run `resume` with the same options.
2. Complete the assignment and record events as they happen, following the general Stenographer rules. Attribute clarifications to the orchestrator. If a task exceeds the authorized scope, report the specific blocker to the orchestrator.
3. Add a final `agent-response` event with the result, files, verification, and any remaining blockers. Run `finish` with the same options and either `--status done` or `--status blocked`. After the write succeeds, send the orchestrator a final `finish` message with the status and absolute path to the log. If the write fails, report the error and actual state to the orchestrator.
