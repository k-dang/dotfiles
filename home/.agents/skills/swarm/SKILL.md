---
name: swarm
description: "Run a multi-stage subagent swarm: optional pre-scout, parallel cheap workers, one strong synthesis pass, and optional post-review spikes."
---

# Swarm

Spend cheap parallel compute for breadth across **disjoint** angles, then one strong **lossless** pass for truth.

Use the active harness's subagent tools. When the harness can run orchestration as a script, run the whole pipeline in one script so worker output never passes through the main session. Either way, the handoff is files: every worker writes its raw report to a fresh run folder in the system temp directory (`<temp>/swarm-<run>/worker-<name>.md`), never the repo, and returns only the path plus a compact summary.

## Pipeline (Stage 0 and Stage 3 are optional; **never skip Stage 2**)

1. **Stage 0: Optional pre-scout (walking in cold).** When you don't yet know what the real tracks are, run 3–5 quick read-only scouts on a fast, cheap model to map the terrain, then turn their reports into a concrete list of disjoint tracks for Stage 1. Done when every track has a one-line scope that overlaps no other.
2. **Stage 1: Parallel deep swarm (`0`–`30` workers).** Scale worker count to real unknowns (skip the swarm when a few files or one query settle it). Launch workers concurrently on a fast, cheap model (read-only unless the lens needs to run something) across non-overlapping lenses: prior art & postmortems, primary source & specs, correctness & edge cases, simplify / delete half, API & boundaries, adversarial / negative search, live data & economics, physical floor, hot-path perf & UX torture, or 1–2 wildcards. Done when every worker has finished or failed and each finished report is on disk; one failure never drops the batch.
3. **Stage 2: One lossless strong pass.** Hand every raw worker report, unsummarized and unfiltered, to **one strong-model subagent** by file path. Have it spot-check high-impact worker claims against real files and numbers, and emit the synthesis plus, when relevant, a list of open hypotheses or spikes to test. Done when every load-bearing claim in the synthesis is verified or marked as a guess.
4. **Stage 3: Optional post-review verification / prototype / profile swarm.** When Stage 2 surfaces load-bearing guesses, risky fixes, or performance claims, fan out another parallel swarm to run cheap spikes, prototypes, benchmarks, or profiles against the real system. If measurements contradict the synthesis, feed the results back to the strong model once to revise. Stop as soon as nothing real turns up.

## Rules

- **Keep worker returns compact:** concrete numbers, `file:line` or URLs, and contradictions up front; the raw report stays on disk.
- **Respect the harness's concurrency limits:** batch workers to fit them rather than dropping lenses.
- **Gate every fast-worker claim:** even for a 1-worker lookup or scorecard, a fast worker's numbers, quotes, or comparisons reach the user only after the strong pass or your own read of the raw source confirms them.
