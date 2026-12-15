---
name: build
description: Build a new app, agent or bot that runs on Nerdit, using the platform's building blocks (AI model gateway, scheduled jobs, webhooks, secrets, sharing) instead of hand-rolled infrastructure, then deploy it. Use when the user asks to build, create or automate something, such as "build me an app / an agent / a bot that watches, monitors, enriches, summarizes or alerts", a recurring task, or an automation to host on Nerdit.
---

# Build an app or agent on Nerdit

The exact `nerdit.toml` keys, headers and errors depend on the engine version on the user's
machine, so this skill never states them: follow the Nerdit server's own instructions and tool
descriptions for the syntax, and never guess it.

1. **Pick the machine.** `nerdit_list_nodes`, as in the `deploy` skill (none: send the user to
   https://app.nerdit.ai/machines or https://app.nerdit.ai/box and stop). Keep the `node_id`.
2. **Use the blocks, not your own plumbing.** A model call goes through the Nerdit AI gateway
   binding, never a provider key in a variable. A recurring task is a scheduled job; an inbound
   event is a webhook. Prefer a scheduled pipeline (fetch, one model call per item, store, show)
   over an agent loop; use a loop only when the steps cannot be known in advance. Only fetch
   sources the site allows. If the machine's engine is too old for models, schedules or
   webhooks, say so and offer to update it from https://app.nerdit.ai/machines.
3. **Write the app.** Code plus its `nerdit.toml`. Keep a table of runs (start, end, items,
   result) and a page that lists it, so the user can see what happened.
4. **Commit, push, deploy.** Ask before pushing, then follow the `deploy` skill.
5. **Stop at every human step.** A missing model alias or provider key, an undefined secret or a
   spend limit is the user's to set: give them the error's `action_url` when there is one, or
   `nerdit vars set <project> --secret --prompt KEY` to run themselves. Never ask for a secret
   value in chat. Then retry.
6. **Prove it runs.** For a scheduled job, trigger one run and read its result from the run list
   (runs are asynchronous). Show the user the outcome and the app's private URL; then offer
   `share-app` if others should open it.
