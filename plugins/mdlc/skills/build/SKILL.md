---
description: Pick an MDLC project (or create a new one) and start its build in this folder
argument-hint: "[project name or ID]"
disable-model-invocation: true
---

Start an MDLC build in the current folder.

1. **Pick the project.** Call `list_projects` from the `mdlc` MCP server.
   - On an authorization error or a missing tool, tell the user to run `/mdlc:start` and stop.
   - If `$ARGUMENTS` names a project (by name or ID), use it.
   - Otherwise ask the user to choose with a selection menu: the newest projects (up to 3, each with its name and created date) plus **New project** as the last option. The user can type the name of an older project instead.
   - If there are no projects, or the user chooses **New project**: read `../new/SKILL.md` relative to this skill's base directory, follow it to create the project, and when the user picks "Start the build here now" there, continue here at step 2 with the new project. If the `mdlc` server has no `create_project` tool, send the user to the wizard instead (https://dashboard.mdlc.ai/dashboard/projects, then **New Project**) and stop.

2. **Check the folder.** List the current directory. If it already contains files that are not from an earlier MDLC build of this same project (no `BUILD-STATE.md`), warn the user that MDLC builds in the current folder and ask whether to continue or switch to an empty folder first.

3. **Check the design.** Call `get_design_template` with the project ID.
   - If it returns a template, tell the user in one line that the build will follow the design they uploaded (give its filename). If the folder also has a different `.html` design, ask whether to replace the uploaded one with it (see the upload steps below).
   - If it returns no template, look for `.html` files in the current folder other than `DESIGN-TEMPLATE.html` written by an earlier build. If there are none, say in one line that the build will use the project's design style from the wizard, and continue.
   - If there is a local `.html` file, the user probably wants it as the design. Explain that the build only uses a design uploaded to MDLC, and ask whether to upload it (name the file; if there are several, let them pick one) or continue without it. Wait for the answer.
   - To upload, only after the user agrees:
     1. Get the file's SHA-256 with the Bash tool: `sha256sum "<file>"` (on Windows without it: `powershell -NoProfile -Command "(Get-FileHash -Algorithm SHA256 '<file>').Hash"`).
     2. Read the whole file and call `upload_design_template` with `project_id`, `filename` (the file's name), `html` (the contents exactly as read, unchanged) and `sha256`.
     3. If it returns an error saying the contents changed, read the file again and retry once. On any other error, show it to the user and ask whether to continue without the design.
   - If the `mdlc` server has no `upload_design_template` tool, tell the user the design can only be added in the wizard's Design step while creating a project, and ask whether to continue without it.

4. **Get the build prompt.**
   - If the `mdlc` server offers a `get_build_prompt` tool, call it with the project ID. It returns the build prompt and the machine setup command.
   - If the tool is missing, tell the user: open https://dashboard.mdlc.ai/dashboard/projects, choose View on this project, click **Copy Build Prompt**, and paste it here as their next message. Stop and wait. When they paste it, treat that message as the build prompt.

5. **Run it.** Follow the build prompt exactly, starting with its Step 0. If Step 0 asks the user to run the setup command, show it in a code block and wait; never run it yourself and never write `.claude/settings.json` or hook files yourself.
