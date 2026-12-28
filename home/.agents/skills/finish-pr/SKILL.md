---
name: finish-pr
description: Trigger this when the user says 'finish pr' or asks to finish the PR.
---

# Finish PR

Take implemented work on this branch through cleanup, review, and proof to a filed PR.

The base is the existing PR's base, the parent branch for stacks, otherwise the repo default.

## Steps

1. **Simplify.** Run `simplify-swarm`. Done when its fixes are applied.
2. **Quality review.** Spin up a subagent to run the `thermo-nuclear-code-quality-review` skill on the diff against the base, then apply its recommended action for each finding. Where a finding offers options, pick the simpler one. Done when every finding is fixed or skipped with a reason; report the skipped ones under **Decided without you** in the `file-pr` catch-up.
3. **Sol review.** Run `sol-loop` on the diff for large architectural changes or complex logic, such as new concurrency, persistence or isolation designs.
4. **Deslop.** Run `deslop`. Remove comments that restate the code; keep only those explaining a non-obvious why. Done when the diff carries no slop.
5. **Prove.** Use the repo's `verify-*` skill when it has one, and run the checks its CI runs. For UI or runtime behavior, run the app and look at the change, since green mocked tests do not prove it. Show the user what you observed for each behavior change, and ask about any you could not prove. Done when you have observed evidence yourself in this session for every behavior change in the diff.
6. **File.** Run `file-pr`.
