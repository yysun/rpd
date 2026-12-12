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

- [ ] Run the story scenarios in isolated Codex conversations and check for unintended writes.

## Validation

No ordinary unit or integration suite for this Markdown skill. Run Tier 0 separately.
Use ET for the two conversation paths, using the installed skill and the existing Codex
subscription. Review the explicit REQ handoff, follow-up behavior and unchanged routing
against the contract. No general Tier 2 fixture runs.
