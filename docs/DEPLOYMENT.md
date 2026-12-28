# CLI distribution and operations

This checkout publishes a command design. There is no executable, container, hosted port, installer, environment file or release workflow to deploy. The proposed CLI runs in an operator's terminal or a noninteractive job and consumes Core services. It will not need access to a container engine to issue a lifecycle request.

## Before packaging

- Select supported terminals and operating systems. Test resize events, Unicode width, interrupt cleanup and piped output on each.
- Pin the generated Core client to a compatible API revision. Establish the operator's workspace and credentials through an approved login mechanism. Keep tokens and credential-bearing URLs out of command histories and output.
- Use a verified TLS connection to the selected service. Restrict execution to approved declarative handlers. Deployments remain subject to human approval.

For a future rollback, restore a compatible CLI package and the matching command schema. Query open receipt IDs before repeating an operation. Reacquire authorized registry state before resuming a watch session. See [release checks](TESTING_PLAN.md).
