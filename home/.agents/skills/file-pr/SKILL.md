---
name: file-pr
description: File a concise pull request. Use when the user asks to file, open or create a PR.
---

# File PR

Before filing, check whether a PR for this branch already exists. Resolve the actual base — the existing PR's base if present, otherwise the parent branch for stacks or the repo default. Do not assume `origin/main`. Review the diff locally against that base to make sure its contents match the goal.

Before filing or pushing, run the repository's fast CI checks locally (lint, format, typecheck; find them in `.github/workflows` and the package scripts) and fix any failures. Do this even for docs-only changes, since formatters check those files too. When the repo has a `verify-*` skill, run it too.

PR titles usually become commit messages, so follow the repository's title conventions. Look at recently merged PRs and Git history for examples. Prefer a concise, human-readable title that explains why the change matters:

BAD

> ❌ perf(server): negotiate permessage-deflate on the websocket

GOOD

> ✅ perf(server): cut websocket frame size by 70%+ with gzipping

Follow PR templates when they are available. Place visuals and evidence inside the template's existing sections (e.g. under "Changes").

Open the description with a simple explanation of the problem based on the user's original prompt, then briefly explain the solution. Do not lead with an implementation inventory:

BAD

> ❌ Removed implicit workspace carry-over from every "new thread" entry point (cmd +n / cmd+shift+o, sidebar v1/v2 buttons, command palette). New threads inherit only the project from context; branch, worktree, and env mode always come from the configured defaults. Deleted buildContextualThreadOptions, startNewThreadInProjectFromContext, and the v1 sidebar's seed-context machinery.

GOOD

> ✅ My "new worktree" default was ignored when starting new threads on existing worktrees. Super unintuitive. Now your preferences always apply.

Throughout the description, write as one human talking to another: simple, coherent, concise language, no jargon or slang.

## Gather evidence

Show the reviewer that the changed behavior works:

- **Visible UI changes:** before/after captures at the same viewport and state, or after-only for new UI. Record a video when motion matters. Use the `before-and-after` skill to capture and attach them.
- **Functional changes:** one focused result showing the new behavior. For bug fixes, also show the failure on the base.
- **Anything you couldn't prove:** say what is unproven and what blocked you.

Include only what the reviewer can't get from CI or the diff. Do not list passing suites, lint, or individual test cases.

BAD

> ❌ Targeted specs pass (212 examples). Parser: rejects `abc`, `-1`, `1e9`… Full suite passes (1,840 examples). Rubocop clean.

GOOD

> ✅ End to end: a 10% coupon applied at checkout turns a $50 order into $45 on the emailed receipt.

## Change outline

Captures show the actual UI behavior; the outline explains logic or structure. Default to a compact visual of the change, picked from the formats in `references/show-me.md`. Visuals sit beside the text and support it. They never replace the opener or the explanation. Evidence captures can serve as the outline when they explain the change.

Omit the explanatory outline only for straightforward local or mechanical edits fully explained by the opener, or an explicitly minimal template. Evidence requirements still apply.

Place the outline after the opener and scale it to the change:

- Simple single-concern PRs get one small visual showing the core logic or data flow.
- Complex PRs get a fuller outline. Complex means the reviewer could misread scope without it: multiple areas, cross-package changes, API/SQL contract changes, migrations, or surprising decisions/omissions.

Include only views that help explain this PR, ordered to tell the story. Omit categories that did not change.

- Endpoint request/response contracts and SQL table / column changes.
- Key data structure / type changes.
- Pseudocode for changed business logic.
- Shallow file tree showing changed responsibilities.
- React component tree changes, including important hooks, state, and package boundaries.
- Call-tree, control-flow, or data-flow changes.

Prefer `diff` blocks when showing changes to an existing shape. Show the complete target shape when most of it is new or diff notation would obscure ownership or order.

## Merge risk

For changes with irreversible effects, impact beyond the changed component, or rollout/recovery requirements, briefly name who or what is affected and whether reverting the code fully restores the previous behavior. Note irreversible effects and any required rollout or recovery steps. Put this in a short section at the end of the description, or in the template's equivalent section.

## Reply to the user

Reply with the PR URL, one sentence on what now behaves differently, and at most three bullets, under 60 words in total. A bullet earns its place only if the user might reverse the choice, must act on it, or would be wrong to assume it works. Put the most important first, and label each one **Decided**, **Unproven** or **Needs you**. A departure from what the user asked for always earns a bullet.

Everything else, including evidence, skipped steps and problems already fixed, goes in the PR description or nowhere. If no bullet qualifies, the sentence is enough.

End with a change map: one Mermaid `flowchart LR` with areas as subgraphs, changed files as nodes, and arrows for the call path the change adds or fixes. Mark new files ★ and fixed spots in red. Keep it readable on a phone: 12 nodes max, short labels. Skip it when the change stays in one area and has no call path to show.

BAD

> ❌ **Observed:** in a demo run, I sent two messages and the agent received both…
> **Decided without you:** I skipped the extra review, since this adds no new architecture…
> **Found along the way:** the first demo launch crashed and the second worked. I didn't look into why.

GOOD

> ✅ PR #1258: a Lead's Update now carries what you wrote directly to its Thread.
>
> - **Decided:** your answers to a Thread's Questions don't count as words you wrote.
> - **Unproven:** how a real model acts on the words, since the demo's replies are scripted.
