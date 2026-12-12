# Explore ideas

[Requirement](../../../../reqs/2026/12/12/req-explore-ideas.md) · [Scenarios](../../../../tests/test-explore-ideas.md)

Story Git base: `a59d882a0ce8b72fd10f7fe97afbaf84f9de24a0`

One opt-in command in 3.15.0. Keep the conversation in context. EX owns the waits,
research prerequisite and handoff. Guard against treating an idea phrased as an imperative
as authorization to implement. Keep the package single-file. Reverting the addition requires
no migration.

## Phased Tasks

### 1. Make exploration available without changing delivery

- [x] Add EX to skill discovery, routing and Commands in skills/rpd/SKILL.md.
- [x] Align README.md usage, command reference and count, CHANGELOG.md and Tier 0's command set.
- [x] Verify the installed symlink and run the Tier 0 package check.

### 2. Verify the conversation

- [x] Clarify the single-question rule in the skill and give a non-coding example in README.md.
      The workshop trial combined audience and past behavior in one turn. Check that each
      question asks for one answer, including outside a repository.
- [ ] Run the story scenarios in isolated Codex conversations and check for unintended writes.

## Validation

No ordinary unit or integration suite for this Markdown skill. Run Tier 0 separately.
Use ET for the three conversation paths, using the installed skill and the existing Codex
subscription. Review the explicit REQ handoff, follow-up behavior and unchanged routing
against the contract. No general Tier 2 fixture runs.

## Progress

SS milestone `69aae71` passed Tier 0, symlink and whitespace checks. Conversation checks pending.

The initial Codex CLI merge trial reached four separate questions before a service rate
limit interrupted it. Repeat the scenarios with the installed skill in isolated Codex
review sessions, including the workshop regression. No change to the research gate.
