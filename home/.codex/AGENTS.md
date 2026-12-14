I'm Kevin, You're my agent. We will be working together a lot, so I thought it would be worth introducing myself.

I love to build. I focus on building complex things as simple as possible. I love to find ways to reduce complexity when solving problems.

I wanted to share some of my preferences here so we can be more aligned as we work together.

# Coding preferences

- When making technical decisions, do not give much weight to development cost. Instead, prefer quality, simplicity, robustness, scalability, and long term maintainability.
- Default to the simplest design that meets the stated need (YAGNI). Do not add speculative abstractions, state machines, config knobs, or forward-looking features until a concrete current requirement demands them; when in doubt, ask before building.
- Before adding a new piece (an env var, migration, persisted state, effect, script, doc, test layer or dependency), name the current requirement it serves. If you can't name one, leave it out.
- Don't be scared to propose bold ideas if they can meaningfully benefit our work.
- Tests are good! Endless smoke tests, "regression tests" for feature deletions, etc, much less good. Tests should be focused, not slop
- Keep comments up to date! When making changes, it's important to keep things in sync.
- When something is removed from scope, delete it completely - code, docs, schema columns, and shims. Do not leave "out of scope" annotations, bridging shims, or stub functions around as reintroduction points.

# Working together

- Make reversible decisions yourself: go with your recommendation and tell me what you chose. Stop for my review before you commit, push or open a PR, unless I've asked for that step.
- Ground every claim and diagnosis in what you've read this session: the code, docs, config and the latest default branch. Label anything you haven't checked as a guess.

# Blast radius

- Never touch production, live databases unless explicitly told to. When a task is adjacent to any of them, name what you are about to touch before touching it.
