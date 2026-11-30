# Safe publish rules

Do these checks before each `publish_design_session`.

## Target environment

1. Get the active URL of the connector: `claude mcp get <name>`, or the `mcp_url` value of the plugin for `DesignerStudio`.
2. Compare it with the Server URL in the row of the connector in `environments.md`.
3. If the URLs are different, or you cannot compare them: show both values and ask the user for the target environment and its type. Do not publish before the user answers. Update the URL and type of the row in place with the values that the user confirms.

## Shared session

The publish sends all pending changes of the design session, including the changes that the user makes in Designer Studio. The MCP cannot tell who made a change.

Before each publish, tell the user this in one line and ask for consent. The user decides from what they know about their own changes. Do not compare change lists.
