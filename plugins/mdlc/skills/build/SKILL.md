---
description: Pick an MDLC project from the wizard and start its build in this folder
argument-hint: "[project name or ID]"
disable-model-invocation: true
---

Start an MDLC build in the current folder.

1. **Pick the project.** Call `list_projects` from the `mdlc` MCP server.
   - On an authorization error or a missing tool, tell the user to run `/mdlc:start` and stop.
   - If there are no projects, send the user to the wizard (https://dashboard.mdlc.ai/dashboard/projects, then **New Project**) and stop.
   - If `$ARGUMENTS` names a project (by name or ID), use it. Otherwise, if there is exactly one project, confirm it with the user; if there are several, ask the user to choose one with a selection menu showing each project's name and created date.

2. **Check the folder.** List the current directory. If it already contains files that are not from an earlier MDLC build of this same project (no `BUILD-STATE.md`), warn the user that MDLC builds in the current folder and ask whether to continue or switch to an empty folder first.

3. **Check the design.** Call `get_design_template` with the project ID.
   - If it returns a template, tell the user in one line that the build will follow the design they uploaded (give its filename).
   - If it returns no template, look for `.html` files in the current folder other than `DESIGN-TEMPLATE.html` written by an earlier build. If there are none, say in one line that the build will use the project's design style from the wizard, and continue.
   - If there is a local `.html` file, the user probably wants it as the design. Explain that the build only uses a design uploaded to MDLC. If the `mdlc` server offers an `upload_design_template` tool, offer to upload the file with it and call it only after the user agrees. Otherwise tell them the options: upload the file in the wizard's Design step when creating the project (create the project again to add one), or continue without it. Ask which they want, then wait.

4. **Get the build prompt.**
   - If the `mdlc` server offers a `get_build_prompt` tool, call it with the project ID. It returns the build prompt and the machine setup command.
   - If it does not, tell the user: open https://dashboard.mdlc.ai/dashboard/projects, choose View on this project, click **Copy Build Prompt**, and paste it here as their next message. Stop and wait. When they paste it, treat that message as the build prompt.

5. **Run it.** Follow the build prompt exactly, starting with its Step 0. If Step 0 asks the user to run the setup command, show it in a code block and wait; never run it yourself and never write `.claude/settings.json` or hook files yourself.
