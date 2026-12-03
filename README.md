# Taskfeed Playground

This repository is a disposable playground for testing Taskfeed's GitHub-to-OpenCode automation.

## Getting started

```sh
opencode
```

## Final review in Taskfeed

The development workflow runs its own internal reviewer before shipping. After the product owner, designer, implementer, and validator have finished, the workflow's `reviewer` node reviews the change in the checkout. This internal review is not the final approval.

Once the workflow completes successfully, Taskfeed publishes the result as a draft pull request. If a draft pull request already exists for the branch, Taskfeed reuses it. The Taskfeed job then finishes only after an authorized person approves that draft pull request on GitHub.
