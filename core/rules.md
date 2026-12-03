<!-- Prometheus modification: remove guidance for the retired JetBrains extension. -->

# `core` rules

Whenever a new protocol message is added to the `protocol/` directory, check the following:

- Its type is defined correctly
- If it is a message from webview to core or vice versa:
  - It has been added to `core/protocol/passThrough.ts`
- It is implemented in `core/core.ts` for messages to the core, a `useWebviewListener` for messages to the GUI, or `VsCodeMessenger.ts` for messages to VS Code.
- It does not duplicate functionality from another message type that already exists.
