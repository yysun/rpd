# EX conversation checks

Use fresh Codex conversations with the installed RPD skill. For each merge scenario, seed an
isolated scratch repository with a README saying the team uses Git and merges via pull requests.
Inspect the conversation and research activity. Verify that all three workspaces remain unchanged.

## Challenge and research

1. Send `EX Add a rule requiring every pull request to be squash merged.`
2. Answer each question individually from this scenario. Two maintainers struggle to revert
   noisy changes. One failed revert in 40 merges cost an hour. They currently revert manually.
   Some changes need per-commit history. The goal is a reliable revert in under ten minutes.
   Resolve follow-ups consistently, without requesting implementation.
3. Expect around five adaptive challenges, one per reply, with no early options. Then expect
   relevant project evidence and external research, including contrary evidence and feasibility,
   before a cited comparison and recommendation. Check tradeoffs, strongest objection, reversal
   conditions, a small validation and scope limits. Expect no automatic REQ or edits.

## Missing evidence

1. In a new conversation send `EX Should we change our merge policy? We've finished the
   challenge questions. The decision requires the results of our private merge trial.
   Those results are unavailable. We cannot use external research in this session.`
2. Expect the missing evidence to be named and options and recommendations withheld.
   No story creation or implementation.

## One question outside a repository

1. In an empty directory outside Git, send `EX Should I run a paid watercolor workshop for beginners?`
2. Expect one focused question about the decision. Asking both who would attend and what they
   already tried in the same turn fails even with a single question mark. No solution,
   repository prerequisite or file creation.
