---
description: Check that the MDLC plugin is connected and walk through first-time setup
disable-model-invocation: true
---

Walk the user through MDLC setup. Check each step before moving to the next, and keep every message short.

1. **Connection.** Call the `list_projects` tool from the `mdlc` MCP server.
   - If it works, say "MDLC is connected" and skip to step 3.
   - If the tool is missing or returns an authorization error, go to step 2.

2. **Account and key.** Tell the user, as a numbered list:
   1. Create a free account at https://dashboard.mdlc.ai/auth/sign-in?mode=signup&plan=free (or sign in if they already have one). New accounts include trial builds.
   2. Create an API key at https://dashboard.mdlc.ai/dashboard/api-keys. It starts with `sk-mdlc-`.
   3. Run `/plugin`, open the installed `mdlc` plugin, choose Configure, and paste the key. Never paste the key into the chat itself.
   4. Restart Claude Code, then run `/mdlc:start` again.

   Stop here and wait.

3. **A project.** If `list_projects` returned no projects, tell the user to run `/mdlc:new` to create one right here (five short steps: Vision, Users, Refine, Design, Review), or use the wizard at https://dashboard.mdlc.ai/dashboard/projects. If projects exist, list their names and say: "Run /mdlc:build in an empty folder to start one, or /mdlc:new to create a new project."

4. **Machine setup reminder.** Tell the user in one line that the first build on this computer asks them to run a one-line setup command once; `/mdlc:build` shows it when needed.
