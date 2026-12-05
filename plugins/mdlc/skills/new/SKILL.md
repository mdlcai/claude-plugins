---
description: Create a new MDLC project by answering the wizard's questions in the terminal, then optionally start its build
argument-hint: "[what you want to build]"
disable-model-invocation: true
---

Create a new MDLC project from a short interview, the same five steps as the dashboard wizard (Vision, Users, Refine, Design, Review). Keep it brisk: one step per message, plain language, and never invent answers the user did not give. Optional answers can be skipped; say so once at the start.

Use a selection menu for every multiple-choice question. A menu holds at most 4 options; the user can always type their own answer instead.

**Before starting.** Check that the `mdlc` MCP server offers a `create_project` tool. If the server is missing or calls fail with an authorization error, tell the user to run `/mdlc:start` and stop. If only `create_project` is missing, the plugin is out of date: tell the user to run `/plugin`, update `mdlc`, and restart; or create the project in the wizard at https://dashboard.mdlc.ai/dashboard/projects.

## 1. Vision

- **Name** (required).
- **What you're building** (required): the problem, who has it, and the solution, in a short paragraph. If `$ARGUMENTS` is not empty, use it as a first draft and ask the user to confirm or extend it.
- **Domain** (optional): one word such as `e-commerce` or `security`.
- **Build depth**, as a menu:
  - Quick: an MVP slice covering the core workflows, typically about 2 to 4 hours of build time
  - Standard (recommended): every feature listed, typically about 4 to 8 hours
  - Comprehensive: adds a threat model, security audit and load test, typically about 8 to 20 hours

  Build time is time spent building, not elapsed time; usage-limit pauses add to the elapsed time.

## 2. Users

Ask for these together in one message; each is optional:
- **Who it's for.**
- **Key workflows**, 3 to 5, one per line, like "As a freelancer, I send an invoice in under 2 minutes". These must work end to end before the build passes its final checks.
- **Success metrics**, with numbers.
- **Non-goals**: things the build must not add.

## 3. Refine (optional)

- **Expected scale**, as a menu: Small (under 1k concurrent users), Medium (1k to 50k), Large (50k+), Skip.
- **Protocol**, as a menu: HTTPS (recommended), HTTP (local or internal networks only), Skip.
- **Domain signals.** Each one turns on a matching checklist in the build. From the answers so far, pick the up to 4 signals that most likely apply and offer them as a multi-select menu; mention that the user can type any of the others. All signals:
  - `has_payments`: charges money (Stripe, checkout, subscriptions)
  - `has_email`: sends confirmations, password resets, receipts or notifications
  - `has_image_uploads`: users upload images
  - `has_webhooks`: receives callbacks from services like Stripe or GitHub
  - `has_webhook_send`: sends webhooks to URLs that customers supply
  - `has_scheduled_work`: anything that runs with no user present (cron jobs, reminders, timers, queues)
  - `has_websocket`: raw WebSockets
  - `has_geo`: stores locations or uses maps
  - `has_dual_write`: writes to two systems per action (database plus search index, cache or queue)

## 4. Design

- **Archetype**, the kind of product, which sets the layout, fonts and palette. Offer a menu of the most likely match (marked recommended) and the 2 or 3 next best; the user can type another. All archetypes:
  - `marketing`: landing pages, product sites, launches
  - `saas`: authenticated work, dashboards, B2B tools
  - `devtool`: for developers: consoles, infrastructure, CLIs
  - `editorial`: reading first: publications, blogs, docs
  - `ecommerce`: storefronts, catalogs, checkout
  - `conversational`: chat first: assistants, copilots
  - `admin`: back office, operations consoles, internal tools
  - `portfolio`: personal and agency sites, case studies
  - `community`: feeds, profiles, social
  - `learning`: courses, lessons, quizzes
- **Theme**, as a menu: the archetype's default (recommended), Light, Dark, Auto.
- **Brand accent colour** (optional): a hex value like `#3366ff`.
- **Own landing-page design.** If the folder has a `.html` design file, note it: it can be uploaded right after the project is created. Otherwise mention in one line that a design made in Claude Design can be added later by putting the `.html` file in the build folder and running `/mdlc:build`.

## 5. Review

Show a compact summary of every answer, with skipped fields listed as skipped. Say clearly: **creating the project uses one build credit.** Ask with a menu: Create project (recommended), Change an answer, Cancel. On Change, ask which answer, update it, and show the summary again.

When the user confirms, call `create_project` once with:
- `name`, `what`, and any of `domain`, `build_depth`, `who`, `workflows`, `metrics`, `non_goals` the user gave (their own words)
- `scale` (`small`, `medium` or `large`), `protocol` (`https` or `http`), `domain_signals` (array of the IDs above)
- `archetype`, `theme_mode` (`light`, `dark` or `auto`; leave it out for the archetype default), `accent`

Never call `create_project` more than once for the same confirmation; if the result is unclear, call `list_projects` to check before trying again.

Results:
- **Success.** Confirm the project name. If `evicted` lists project IDs, tell the user that the oldest stored projects were removed to make room (their builds keep `RESEARCH.md` in their folders).
- **`code` is `TRIAL_EXHAUSTED` or `BUILD_LIMIT_EXCEEDED`.** The user is out of builds. Show the error and point to https://mdlc.ai/#pricing. Stop.
- **Any other error.** Show it. If it names an invalid answer, fix that answer with the user and confirm again.

## 6. Next

1. If the folder has a `.html` design file and the user wants it, upload it now: get its SHA-256 with `sha256sum "<file>"` (on Windows without it: `powershell -NoProfile -Command "(Get-FileHash -Algorithm SHA256 '<file>').Hash"`), read the whole file, and call `upload_design_template` with `project_id`, `filename`, `html` (contents exactly as read) and `sha256`. If it reports that the contents changed, read the file again and retry once.
2. Ask with a menu: Start the build here now (recommended), Not now.
   - **Start:** read `../build/SKILL.md` relative to this skill's base directory and follow its steps 2 to 5 with this project.
   - **Not now:** tell the user they can start it any time with `/mdlc:build <project name>` in an empty folder.
