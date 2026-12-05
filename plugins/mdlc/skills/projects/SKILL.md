---
description: List the MDLC projects you created in the wizard
disable-model-invocation: true
---

Call the `list_projects` tool from the `mdlc` MCP server.

- If the tool is missing or returns an authorization error, say the plugin is not connected yet and tell the user to run `/mdlc:start`. Stop there.
- If the list is empty, tell the user to create a project in the wizard: open https://dashboard.mdlc.ai/dashboard/projects and click **New Project**, then run this command again.
- Otherwise show the projects as a short table: name, project ID, created date, newest first. Under the table, one line: "Run /mdlc:build to start building one of these."
