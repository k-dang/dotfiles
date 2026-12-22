---
name: announce-pr
description: Draft a paste-ready Slack post for an open PR
disable-model-invocation: true
---

# Announce PR

Hand the user a one-line Slack post for an open PR. The user pastes it; your output is the text.

## 1. Resolve the PR

Use the PR number or URL if given, otherwise the PR for the current branch. Collect its URL, short repo name, title, and body; check the diff if the body isn't clear on what changed or whether behaviour changed.

## 2. Draft the post

Output one line in a code block, usually under ~15 words, in this format:

```
[`<repo>`] <what changed> <PR URL>
```

Say what the PR does the way an engineer would: start with a verb and name what changed in everyday engineering terms (mutation, column, flag, alert, task) rather than class or method names. Put any scope limit in parentheses, e.g. `(admin only)`. State the change itself and leave benefits, guarantees, and motivation to the PR. End a refactor with `No behaviour change`. Use the bare PR URL so Slack unfurls it.

### Good

```
[`billing-api`] Expose new mutation to void batch of draft invoices (admin only) https://github.com/acme/billing-api/pull/1234
```

```
[`ledger`] Backfill missing currency column on settled transfers https://github.com/acme/ledger/pull/305
```

```
[`payments`] Simplify webhook retry loop. No behaviour change https://github.com/acme/payments/pull/418
```

### Bad

- ``[`billing-api`] Expose new mutation to void draft invoices all-or-nothing, logged under the admin's name so ops can clean up mistakes safely https://github.com/acme/billing-api/pull/1234`` — too long; pitches benefits and motivation instead of stating the change.
- ``[`payments`] Refactor `WebhookDispatcher#retry_failed!` to use `ExponentialBackoffPolicy` https://github.com/acme/payments/pull/418`` — uses class and method names, and omits `No behaviour change`.
- ``[`ledger`] Currency column backfill <https://github.com/acme/ledger/pull/305|PR #305>`` — no leading verb, and wrapping the URL stops Slack from unfurling it.
