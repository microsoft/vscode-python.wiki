# Goals

Every issue in the repository should:

- A clear title.
- Have labels explaining _why_ the issue is still open.
- Have labels explaining _what_ the issue applies to (e.g. debugging).
- Have labels explaining what _sort_ of issue something is (e.g. a bug).

# Workflow
## New issues
... receive the [`classify` label](https://github.com/microsoft/vscode-python/labels/classify) so they can be triaged.

## Triaging

1. Issues get assigned to someone and receive the [`triage` label](https://github.com/microsoft/vscode-python/labels/triage), replacing the `classify` label.
1. If more information is needed from the original poster (OP), the [`info needed` label](https://github.com/microsoft/vscode-python/labels/info%20needed) is added, being removed once the OP responds with the requested information.
1. The [`investigating` label](https://github.com/microsoft/vscode-python/labels/investigating) is applied when the person assigned to triage the issue has started looking into the cause of the issue (this may come **after** a couple of messages between the OP and the assigned person to clearly understand what needs investigation).
1. If the issue is found to be legitimate, the appropriate `needs` label replaces the `investigating` label.

## Closing

Issues can be closed if:

1. The issue was opened in error by the OP.
1. The issue cannot be reproduced.
1. The OP did not respond to a request for more information.
1. We have chosen **not** to pursue a feature request.
1. A feature has been implemented for the next release and has been added to the appropriate milestone (the issue is expected to also have either the [`on-testplan`](https://github.com/microsoft/vscode-python/labels/on-testplan) or [`verification-needed`](https://github.com/microsoft/vscode-python/labels/verification-needed) label applied as appropriate **before** we reach endgame week; see [release testing](https://github.com/microsoft/vscode-python/wiki/Testing#testing-a-release) for details)
1. A bug has been fixed in the next release and has been added to the appropriate milestone.