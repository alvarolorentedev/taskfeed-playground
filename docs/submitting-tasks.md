# Submitting a Task to Taskfeed

Taskfeed picks up GitHub issues from this repository and runs the configured `development` workflow. Use this checklist before applying the ready label.

## Checklist

- [ ] **Clear objective.** State the outcome in one or two sentences. Say what should be true when the task is done.
- [ ] **Scoped requirements.** List only what the change must do, using short bullets. Name the files or areas involved and call out anything explicitly out of scope.
- [ ] **Testable acceptance criteria.** Write each criterion so a reviewer can verify it by reading the result or running a command. Avoid vague words such as "better" or "clean up".
- [ ] **Configured ready label.** Apply `agent-ready` (the label under `source.labels` in `.taskfeed.yaml`).
- [ ] **Authorized submitter.** Only an authorized user may apply the ready label: `alvarolorentedev` (`approvals.enqueue_users`).
- [ ] **No secrets or private data.** Do not include credentials, tokens, or private customer data in the issue.

## Example: documentation-only change

**Objective:** Add a short troubleshooting section to the README.

**Requirements:**
- Add a `Troubleshooting` section to `README.md`.
- Cover the two most common setup failures.
- Do not change code or configuration.

**Acceptance criteria:**
- `README.md` contains a `Troubleshooting` section with both failures.
- Only `README.md` changes.
