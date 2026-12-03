# Taskfeed Playground

This repository is a disposable playground for testing Taskfeed's GitHub-to-OpenCode automation.

## Getting started

```sh
opencode
```

## Final review in Taskfeed

The development workflow runs two internal steps: a `developer` implements the change, then an internal `reviewer` reviews it in the checkout. This internal review is not the final approval.

Once the workflow completes successfully, Taskfeed publishes the result as a draft pull request, or reuses the existing draft pull request for the branch. Taskfeed keeps published pull requests in draft and never merges or deploys them. The Taskfeed job finishes only after an authorized person approves that draft pull request on GitHub.

If publication is disabled, Taskfeed still posts the workflow result comment but does not push or create a pull request, so there is no final GitHub review gate.
