# Goals

Every issue in the repository should:

- A clear title.
- Have labels explaining _why_ the issue is still open.
- Have labels explaining _what_ the issue applies to (e.g. debugging).
- Have labels explaining what _sort_ of issue something is (e.g. a bug).

# Workflow
## New issues
... receive the [`classify` label](https://github.com/microsoft/vscode-python/labels/classify) so they can be triaged.

## Bugs

### Triaging

1. The `bug` label is added.
1. The appropriate `area` label is added.
1. Issues get assigned to someone and receive the [`triage` label](https://github.com/microsoft/vscode-python/labels/triage), replacing the `classify` label.
1. If more information is needed from the original poster (OP), the [`info needed` label](https://github.com/microsoft/vscode-python/labels/info%20needed) is added, being removed once the OP responds with the requested information.
1. The [`investigating` label](https://github.com/microsoft/vscode-python/labels/investigating) is applied when the person assigned to triage the issue has started looking into the cause of the issue (this may come **after** a couple of messages between the OP and the assigned person to clearly understand what needs investigation).
1. If the issue is found to be legitimate, the appropriate `needs` label replaces the `investigating` label (e.g. `needs spike`, `needs PR`).

### Fixing

1. If a fix requires investigation, it will have the `needs spike` label.
1. Once a solution is decided upon, the bug will have the `needs PR` label.
1. When the bug is scheduled to be fixed, it is added to the appropriate [milestone](https://github.com/microsoft/vscode-python/milestones).

### Closing

Bugs can be closed if:

1. The issue was opened in error by the OP.
1. The issue cannot be reproduced.
1. The OP did not respond to a request for more information.
1. The bug has been fixed in the next release and has been added to the appropriate [milestone](https://github.com/microsoft/vscode-python/milestones).

## Feature requests

### Triaging

1. The `feature-request` label is added.
1. The appropriate `area` label is added.
1. A determination is made whether the team wants to accept the suggestion, outright, adding `needs PR` or `needs proposal` if it is.
1. If the team isn't ready to necessarily accept a feature request, `needs community feedback` is added and a comment detailing what is required for an issue to be re-considered for acceptance is left.

### Implementing

1. If `needs proposal` is on the feature request then a discussion needs to occur to decide how to implement the request.
1. Once a solution is agreed upon, the `needs PR` label is added.
1. When a feature is scheduled to be worked on it is added to the appropriate [milestone](https://github.com/microsoft/vscode-python/milestones).

### Closing

1. We have chosen **not** to pursue a feature request based on community feedback.
1. A feature has been implemented for the next release and has been added to the appropriate [milestone](https://github.com/microsoft/vscode-python/milestones) (the issue is expected to also have either the [`on-testplan`](https://github.com/microsoft/vscode-python/labels/on-testplan) or [`verification-needed`](https://github.com/microsoft/vscode-python/labels/verification-needed) label applied as appropriate **before** we reach endgame week; see [release testing](https://github.com/microsoft/vscode-python/wiki/Testing#testing-a-release) for details)
