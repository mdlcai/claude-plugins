# MDLC plugins for Claude Code

Official [Claude Code](https://code.claude.com) plugin marketplace for [MDLC.ai](https://mdlc.ai).

The `mdlc` plugin connects Claude Code to your MDLC account. Describe your app by answering a few questions in the terminal (or in the MDLC web wizard), then start its governed build from inside Claude Code.

| Command | What it does |
|---|---|
| `/mdlc:start` | Checks the connection and walks you through first-time setup |
| `/mdlc:new [idea]` | Creates a new project by asking the wizard's questions in the terminal |
| `/mdlc:projects` | Lists your projects |
| `/mdlc:build [project]` | Picks a project (or creates one) and starts its build in the current folder |

## What you need

- Claude Code, and a Claude plan that includes it
- An MDLC account. New accounts include trial builds: [create one free](https://dashboard.mdlc.ai/auth/sign-in?mode=signup&plan=free)
- Node 20 or newer (the build's setup command uses it)

## 1. Install the plugin

In Claude Code:

```
/plugin marketplace add mdlcai/claude-plugins
/plugin install mdlc@mdlc.ai
```

Or from a terminal:

```
claude plugin marketplace add mdlcai/claude-plugins
claude plugin install mdlc@mdlc.ai
```

Claude Code asks for your **MDLC API key** when the plugin is enabled. Create one at [dashboard.mdlc.ai → API Keys](https://dashboard.mdlc.ai/dashboard/api-keys) (it starts with `sk-mdlc-`). The key is stored in your system's secure credential store, not in a settings file. To change it later, run `/plugin`, open `mdlc`, and choose Configure.

Restart Claude Code, then run `/mdlc:start` to confirm the connection. `/mcp` should also show `mdlc` as connected.

> Already added the gateway by hand with `claude mcp add mdlc-gateway ...`? Remove that entry with `claude mcp remove mdlc-gateway` so the tools are not listed twice.

## 2. Define your project

### In the terminal

Run `/mdlc:new` (or choose **New project** in the `/mdlc:build` menu). It asks the same five steps as the web wizard below, with menus for the multiple-choice answers, shows a summary, and creates the project when you confirm. Creating a project uses one build credit. It can then start the build straight away.

You can pass your idea along: `/mdlc:new an invoicing app for freelancers`.

The terminal version skips two web extras: the suggestions panel and the ready-made Claude Design prompt. To design your landing page in Claude Design, use the web wizard's Design step, or put the downloaded `.html` file in your build folder and `/mdlc:build` offers to upload it.

### In the web wizard

Open [dashboard.mdlc.ai → Projects](https://dashboard.mdlc.ai/dashboard/projects) and click **New Project**. The wizard has five steps. Only the project name and "What you're building" are required; every other field makes the build more precise, and each one's hint in the wizard explains what happens if you leave it blank.

1. **Vision.** Project name, an optional one-word domain (for example "e-commerce" or "security"), and a paragraph on what you're building: the problem, who has it, and your solution. Choose a build depth:
   - *Quick*: an MVP slice covering your core workflows, typically about 2 to 4 hours of build time
   - *Standard*: every feature you list, typically about 4 to 8 hours
   - *Comprehensive*: adds a threat model, security audit and load test, typically about 8 to 20 hours

   Build time is time spent building, not elapsed time; usage-limit pauses add to the elapsed time. You can expand this step to add a separate problem statement and why existing solutions fall short.
2. **Users.** Who it's for, 3 to 5 key workflows ("As a freelancer, I send an invoice in under 2 minutes"), success metrics with numbers, and non-goals. Workflows you list here must work end to end before the build passes its final checks, and non-goals keep the build from adding features you didn't ask for.
3. **Refine** (optional). Expected scale, HTTPS or HTTP, and domain signals such as payments, webhooks, email or image uploads. Each signal turns on a matching checklist in the build. A suggestions panel proposes values based on what you wrote; accept or ignore them.
4. **Design** (optional). Pick a design archetype, theme and brand accent color. To design the landing page yourself:
   1. Open **Build one in Claude Design** and click **Copy prompt**. The prompt is written for your project.
   2. Click **Open Claude Design**, start a new Design in Claude, and paste the prompt.
   3. When you like the result, download it as HTML (a single `.html` file) and upload it here.

   A design made with the wizard's prompt is copied exactly: its colors, fonts and spacing become the build's. A design made another way still works; if the build can't copy it exactly, the upload shows a note with a fix prompt to paste back into the same Claude chat. Forgot to upload it? Put the `.html` file in your build folder and `/mdlc:build` offers to upload it before the build starts.
5. **Review.** Check your inputs and read the pre-build review. Its findings are advisory. Click **Generate** to save the project. This uses one build credit.

## 3. Start the build from Claude Code

1. Make an empty folder for the project and open Claude Code in it.
2. Run `/mdlc:build`. Pick your project from the menu, or name it: `/mdlc:build my-invoicing-app`. (If you just made it with `/mdlc:new` and chose to start the build there, skip this.)
3. The first build on a computer asks you to run a one-line setup command once. It installs the build hooks that keep a long build running. Run it in any terminal, or in Claude Code prefixed with `!`, then reply that it's done.
4. The build runs through research, specification, features and quality gates, and writes its progress to `BUILD-STATE.md`.

To watch progress from a second terminal in the same folder:

```
node "<home>/.claude/hooks/mdlc.mjs" status --watch
```

## Troubleshooting

- **`/mdlc:start` says it is not connected.** Check the key under `/plugin` → `mdlc` → Configure, then restart Claude Code.
- **`/mdlc:build` asks you to paste the build prompt.** It couldn't fetch the prompt itself. Run `/mcp` to check that `mdlc` is connected, or open [Projects](https://dashboard.mdlc.ai/dashboard/projects), choose View on the project, click **Copy Build Prompt**, and paste it into Claude Code.
- **Out of builds.** See [pricing](https://mdlc.ai/#pricing).

## Privacy

The plugin sends your API key only to `mcp.mdlc.ai`, and only as the `Authorization` header. It contains no code that runs on your machine besides the commands above; the build's own setup command is shown to you and you run it yourself.

## License

The plugin files in this repository are MIT licensed. The MDLC service and kernel are governed by the [MDLC terms](https://mdlc.ai/terms.html) and [privacy policy](https://mdlc.ai/privacy.html).
