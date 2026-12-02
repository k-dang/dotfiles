---
name: sol-loop
description: Use when the user says "sol loop".
---

# Sol loop

Have GPT Sol review your change in a loop. Make the smallest changes that
satisfy Sol. Watch for scope creep and push back when warranted.

## Budget

- Default: 3 rounds total; retries count. Round 1 is full. Later rounds check
  only changed code and open findings.
- Extend to 5 only for security, permissions, auth, data loss, or
  state/concurrency, while a blocker or should stays open with evidence. Or when
  the user asks.
- Stop early if a round returns only nits. Declined nits and comment, doc, or
  format-only fixes need no new round.
- One reviewer only. Sol must not start subagents or reviewers.
- Keep a ledger: id, severity, outcome, usage if returned. Never guess it.

## 1. Scope

Run `git status --short`. Do not stash, discard, or include unrelated
changes. Limit review to the change paths if they separate cleanly.
Otherwise stop and ask.

Find the base after `git fetch origin`:

- PR: `gh pr view <n> --json baseRefName,headRefOid`. Check out the branch
  only if clean. Confirm `HEAD` is the PR head, or ahead only by this
  change. Base: `git merge-base HEAD origin/<baseRefName>`.
- Local: `git merge-base HEAD origin/<default-branch>`. No remote: a base
  the user names, or `HEAD` for uncommitted changes only.

The change is base to working tree in those paths, with untracked files.
Use one diff command all rounds. State intent and out-of-scope in 1-2
sentences. Run covering checks. Do not send code this change breaks. Note
missing or pre-failing checks in the brief.

## 2. Run Sol

Pick one route and keep it for every round. Use the route the user names.
Otherwise use T3 if its tools are listed or one direct
`orchestrator_capabilities` call succeeds; else use Pi. If no route runs Sol,
report the blocker. Use no substitute model.

Each round, send the brief below with fields filled in. Round 2+ also gets the
ledger (`fixed:` / `disagree:` / `declined:` + evidence), the same base diff,
and the change since last round. Tell Sol: open ids and changed code only.
Mark each old id `resolved` or `still open: <reason>`.

Do not edit scoped files while review runs. An error, timeout, or a report
without `VERDICT:` is a failed round, not approval. On failure, confirm the
reviewer has stopped, then restart the round with the ledger.

### T3

Once: call `orchestrator_capabilities`. Pick the latest Sol unless the user
named a version. Do not hardcode an ID. Record provider, model, and effort
only if exposed.

Each round: a fresh `delegate_task` (`role: "review"`, `mode: "async"`, new
`clientRequestId`) with the brief. Children get no history, so every brief is
complete. Save `taskId`. Wait for the notice; do not poll. `childThreadId` is
storage, not the next target. Do not use `t3_thread_send`, `create_threads`, or
`t3_thread_launch` for review. On failure, `task_cancel` before restarting.

### Pi

Once: pick the latest Sol unless the user named a version. Do not hardcode a
provider or ID. Take the newest plain `gpt-<version>-sol` that `pi` lists
(any ID prefix, no `-fast`/`-batch`/other suffix) from the first provider
`pi auth check` reports ready. Keep the result for every round:

```sh
pick=$(pi --no-extensions --no-mcp --offline --list-models sol 2>/dev/null |
  awk 'NR > 1 && $2 ~ /^(.*[\/-])?gpt-[0-9]+([.-][0-9]+)*-sol$/ {
    v = $2; sub(/^(.*[\/-])?gpt-/, "", v); sub(/-sol$/, "", v)
    gsub(/-/, ".", v); print v, $1, $2 }' |
  sort -s -k1,1Vr | while read -r v p m; do
    pi auth check --provider "$p" >/dev/null 2>&1 && { echo "$p $m"; break; }
  done)
provider=${pick% *} model=${pick#* }
```

An empty `$pick` means no route runs Sol. Create
`run=$(mktemp -d "${TMPDIR:-/tmp}/sol-loop.XXXXXX")`.

Each round, write the brief to `$run/round-$N.md`, then run from the repo:

```sh
timeout 900 pi --provider "$provider" --model "$model" --thinking high \
  --print --offline --no-extensions --no-mcp --no-skills --no-prompt-templates \
  --session-dir "$run/round-$N-session" \
  "@$run/round-$N.md" < /dev/null > "$run/round-$N.txt" 2> "$run/round-$N.stderr"
```

Keep `< /dev/null`. `pi --print` reads stdin when it isn't a terminal, and an agent's shell
can hand it one that never closes: `pi` then waits forever with no output. `timeout`
turns any other hang into a failed round. A nonzero exit (124 is the timeout) is a
failed round. On failure, confirm `pi` has exited.

### Brief

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path> Base: <sha> Intent: <intent> Out of scope: <scope> Checks: <results>
See: git diff <base> [-- <paths>]; git status --short (read untracked).
Read surrounding code. Find bugs, broken callers, mismatch with intent.
Skip style unless it hides a bug. Hold to the smallest change. Flag code,
tests, or guards the intent does not need. Other paths, rare cases, small
perf, extra compat: nits.
blocker = intended case wrong. should = real bug callers will hit, in intent. nit = rest.
Reply:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <claim>. Fix: <suggestion> (stable ids)
```

## 3. Answer findings

Check each finding and severity yourself. Another path, rare case, or small
cost is a nit, whatever label it came with.

- Agree: smallest fix. Prefer delete or narrow over new lock, cache, helper,
  or option. Fix the case that happened. Add one focused test that fails
  without the fix, if intent needs it.
- Disagree: say why, with evidence (file:line, test, output).
- Out of scope or nit: decline in one line. List as follow-up.

Update the ledger. Re-run checks and `git diff --shortstat <base>`. If review
grew the diff, cut first. Do not agree just to end the loop.

## 4. Next round or stop

Start another round only if budget remains and a blocker or should is open,
behavior code changed, or approval does not cover the current behavior diff.

- **Agreed:** APPROVE on the current behavior diff, no blocker or should open,
  no concern of your own.
- **Stuck:** an item stays disputed after two replies, or budget ends. Show
  both sides in 2-3 lines each. The user decides. Budget end is not approval.

Report: route, rounds, provider, model and effort (if exposed), checks, fixed and declined
findings with reasons, diff size before/after, and `$run` (Pi) or task ids (T3). Leave the result uncommitted;
commits, pushes, and PR comments are the user's call.
