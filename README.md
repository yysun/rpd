# RPD - Requirements, Planning, and Development Workflow

An AI agent skill that provides a structured workflow for requirements, planning, architecture review, implementation, verification, review, documentation, E2E execution, and commit. Works with Claude Code, Cursor, Copilot, Codex, Windsurf, Cline, Aider, and other AI coding tools.

![Direct uses the agent’s native workflow. No command needed. We recommend SA for the agent’s plan and CR for its implementation. Full RPD runs REQ → AP → AR → independent SA → SS → CR with scenario checks → TT → optional ET → VR → DD → GC. Steer restarts an existing story at AR and stops after DD. AR and SA return gaps to REQ or AP. CR and VR return fixes to SS. Standalone examples include EX, SA, CR, REQ, TT and DD.](rpd-loop.png)

RPD gives you [14 workflow commands](#commands-reference) you can use in conversation.

**Version:** `3.17.1`

The installable [skills/rpd/SKILL.md](skills/rpd/SKILL.md) is the normative workflow contract. This
README explains why RPD exists and how to use it.

## Why RPD

1. **Fast to invoke**: two- and three-letter command keywords keep prompts short and reduce friction during implementation, review, and iteration.
2. **Built on context engineering and spec-driven development**: spec-driven development helps you start correctly; RPD helps you finish correctly and improve the project's working context over time.
3. **PDCA-compatible with review gates**: the workflow follows a Plan-Do-Check-Act shape and adds explicit review gates as safety rails before work moves forward.
4. **Creates a searchable project knowledge base**: requirements, plans, tests, and completion notes accumulate into documentation that reduces technical debt and long-term context loss. Living docs (top-level `.docs/*.md` by default, plus any listed in `.docs/README.md` or project instructions) describe current behavior and are updated by the stories that change it. Dated story records preserve the history and are marked when a later story supersedes them.
5. **Preserves intent alongside code history**: combining the history of intent with the history of code gives humans and AI agents a stable map of what the team meant, making the system easier to hand off, extend, and change safely over time.
6. **Safer incremental change**: separating requirements, planning, implementation, testing, and review reduces the chance of skipping key checks or jumping from idea straight into risky code changes.
7. **Better onboarding and recovery**: when work is interrupted or handed to a new contributor, the requirement, plan, test, and done docs make it much easier to resume with the right context.
8. **Simple to learn and use**: the command set is small, the stages are easy to remember, and the workflow is straightforward enough to adopt without heavy process overhead.

## Quick Start

```text
Install RPD skill from GitHub yysun/rpd
```

The installable skill lives in `skills/rpd/`. Repository documentation, the workflow diagram, and everything under `.docs/` stay outside that directory and are not copied into client skill installations.

This repository uses RPD on itself: its requirements, plans, and maintainer checks are tracked in git under `.docs/`, following the same artifact paths the skill writes in any project. The compact maintainer suite lives under `.docs/tests/`.

Maintainers: test instructions live in [.docs/tests/README.md](.docs/tests/README.md).

## Workflow

### Explore an idea with `EX` (optional)

```text
EX Should we require squash merges on every pull request?
EX Should I run a paid watercolor workshop for beginners?
```

Use `EX` for coding or non-coding decisions, with or without a repository. The agent checks context,
then asks about five challenge questions, one at a time. Each answer shapes the next question.
Once the problem is clear, the agent must complete deep research before offering options.
It checks project evidence, external sources, counterarguments and feasibility. If research is
blocked, it tells you what's missing and holds back proposals.

Expect a cited comparison, a recommendation, the strongest objection and a small test that could
change the decision. You can keep exploring or drop the idea. EX makes no edits and runs outside
the RPD sequence. Ask for `REQ` to record the decisions, constraints and open questions you want
to carry forward.

### 1. Recommended: Full RPD workflow

Use `RPD` as the default for feature work when you want the workflow to carry a requirement through
planning, implementation, verification, documentation, and commit. It runs automatic review loops for
architecture, code, and requirement completion without pausing for human approval between stages,
except for clarification, blockers, destructive actions, or external writes. It also asks once before
editing a one-way change you have not specifically requested or approved (a data migration, a persisted
format older versions cannot read, or a breaking removal from a public contract), while independent
work continues. A planned probe or gate that gets skipped or dropped from the plan cannot pass; RPD
reports what is unverified and leaves the decision to you.

```text
RPD Implement JWT authentication
```

Sequence: `REQ → AP → AR* → SA → SS(+CR*) → TT → ET? → VR* → DD → GC`

`*` means the review or completion stage loops until no major issues remain. `?` means the stage runs only when the current story has a matching E2E test spec.

`AP` creates or updates the E2E spec when needed. Blocking findings in `AR` return to `REQ` for
requirements or `AP` for plans and E2E specs.

Only explicit `RPD` adds these two scenario checks.

- **After AR**, a fresh independent reviewer looks for a user task that could fail even if every
  planned check passes. Missing outcomes go to REQ and missing checks to AP. Repeat AR and SA
  after material revisions. Implementation waits for both passes, even on small changes.
  If no independent reviewer is available, RPD reports the blocker and records it in DD.
- **During CR**, the code reviewer traces scenarios through the implementation and tests, including
  interruptions and recovery. Code fixes return to SS. This adds no separate review or SA document.

Both checks and standalone `SA` rank findings by user impact and likelihood. SA follows the
project’s priority conventions or explains the order in plain language. The review rules
determine which findings block progress. In Full RPD, the agent fixes violations of agreed
requirements, asks for unresolved product decisions with a recommendation and trade-off,
and reports optional improvements for later. Standalone SA only recommends actions by default.

Create E2E specs for executable user flows, observable public or external boundaries, and
regression-prone critical paths. Skip them for pure internals without such a surface unless requested.
Each scenario must define its initial conditions, ordered executable actions, and observable expected
outcomes. Given/When/Then suits compact behaviors; numbered steps suit longer multi-step flows.

### 2. Targeted command workflow

Use an individual command when you want to run or resume a particular stage instead of starting the
complete workflow. For example, start requirement work with:

```text
REQ Implement JWT authentication
```

Follow with `AP` to create the architecture plan and needed E2E specs, `AR` to review and fix blocking
requirement, plan, or E2E spec flaws, `SS` to implement step-by-step, `TT` to run unit and integration
tests and fix failures, `CR` to review code and fix blocking findings, `ET` to run story E2E tests and fix
failures, `VR` to verify completion, `DD` to document completed work, and `GC` to commit.

Typical sequence: `REQ → AP → AR* → SS(+CR*) → TT → ET? → VR* → DD → GC`

`SS` automatically saves complete, independently revertible implementation milestones as local
commits, records verification status, and continues. These commits do not establish acceptance,
replace CR/TT/ET/VR, or push. CR reviews the whole story from its recorded Git base, including both
milestone commits and remaining changes. GC finalizes delivery with any work still uncommitted.
An explicit instruction not to commit overrides SS checkpointing.

`AP` records the relevant goal, context, decisions, validation, and real risks. It groups executable
checkbox tasks under numbered phase headings, names each phase for its outcome, and orders phases
and tasks by dependency. One phase is enough when the tasks form one coherent group. Each task
should name a concrete file, behavior, artifact, or command so `SS` can execute it without
rediscovering the architecture. Keep AR, CR, VR, DD, GC, staging, and committing out of the task list.

`AR` challenges weak or unclear requirements and plans instead of merely checking completeness. For
each part it asks whether the part needs to exist, whether existing code, the platform, or an installed
dependency already covers it, and whether removing code beats adding it; it never cuts safety, data
protection, compatibility, or required verification. AR can challenge a product or design decision you
stated or approved by showing what an alternative would gain and cost. A sound plan can pass with that
suggestion open, and your decision stands unless you explicitly approve changing or removing it. When a
consequential choice remains, it offers viable options with real tradeoffs, recommends one, asks only
what is necessary, and stops once the plan is clear enough to implement.

### 3. Automatic routing for ordinary requests

You do not need a workflow command for every request:

- Explanation, diagnosis, review, requirements, and planning requests stay read-only.
- A clear request to implement or fix something authorizes implementation without a special command.
- Clear, localized, reversible work with straightforward verification stops after implementation,
  verification, and CR. Existing focused tests, including E2E, can run without a story spec.
  A narrow protected-surface edit does not escalate merely because of its location.
- Material protected-boundary changes, coordinated cross-component design, difficult rollback,
  significant blast radius, or consequential uncertainty remaining after focused inspection take the
  planned path through DD. Explicit `RPD` is the only unconditional full-process trigger and continues
  through GC.
- Explicit commands select their named stage; the installable skill defines the exact authorization
  and risk rules.

For Direct work, ask for `SA` to spot missed scenarios in the agent’s own plan before coding.
This is optional. Direct already runs `CR` on the implementation after verification.

After a Direct fix, ask for `DD` to save a completion note and update affected living docs.
For example, `DD Document the reconnect fix` records the outcome, decisions, checks and limits
without creating a story or running VR.

### 4. Correct and restart the current story: `!!`

Use `!!` when a requirement changes after a story already exists:

```
!! SSO is enterprise-only; remove the fallback login flow
```

`!!` uses the story you name and asks if it cannot resolve that name. Without a name, it uses the
clearly active story in this session. Otherwise, it compares your correction with existing stories.
It announces a single match and proceeds, offers the closest candidates when several fit, or asks
which existing story you mean when none fit. Recency alone never decides. `!!` creates no story
and makes no edits until the target is clear.

The command reconciles the latest correction across the current story's REQ, AP, and E2E spec. It removes contradictions, reopens acceptance criteria and plan tasks whose evidence is stale, invalidates the previous AR pass, and then runs `AR* → SS(+CR*) → TT → ET? → VR* → DD`.

`!!` is approval to continue through implementation and documented completion after AR passes,
including SS milestone commits. It does not run final GC; invoke GC separately to finalize delivery.
The same blockers, destructive actions, external writes, and unapproved one-way changes pause `!!` and RPD.


## Artifact paths used by the RPD workflow

```
.docs/
├── README.md             # living-doc index, created by DD when the first living doc is added
├── *.md                  # living docs: current behavior
├── reqs/{yyyy}/{mm}/{dd}/req-{name}.md
├── plans/{yyyy}/{mm}/{dd}/plan-{name}.md
├── tests/test-{name}.md  # optional existing E2E spec
└── done/{yyyy}/{mm}/{dd}/{name}.md
```
`{name}` is a short kebab-case story slug (for example: `user-auth`, `offline-sync`) reused across related docs and commands. If omitted, the skill derives one from the requirement or task description, announces it, and continues unless the slug is ambiguous, collides with an unrelated story, or could attach work to the wrong docs.

REQ, AP, and DD keep the date from when the doc was first created; later updates modify the existing doc in place. E2E test specs are created during AP when needed, then reused by ET.

DD creates `.docs/README.md` when completed work adds the project's first living doc. The index maps each project area to its current living doc. DD updates it when living docs are added, superseded or change status. Projects that already have living docs can create the index manually. The skill's Docs Index section defines its shape.

For `VR` and mid-sequence `RPD`, the **current story** is the one you name or the one active
in this session. RPD uses the latest substantive REQ change only if it fits the task and workspace.
It ignores checkbox-only edits and asks when multiple stories remain plausible.

## Commands Reference

| Command | Purpose |
|---------|----------|
| `EX` | Explore an idea through individual challenge questions and deep research before comparing options |
| `SA` | Scenario Analysis finds gaps in how a feature handles real situations, e.g. `SA iPhone auto-connection`. Read-only by default. Also runs after AR in Full RPD. |
| `REQ` | Document requirements |
| `AP` | Create architecture plan and needed E2E specs; then trigger the required AR gate |
| `AR` | Review architecture and fix blocking requirement, plan, or E2E spec flaws before implementation |
| `SS` | Implement the plan and save local milestone commits |
| `TT` | Complete outstanding unit and integration checks and fix failures |
| `ET` | Reuse equivalent E2E results, run remaining scenarios and fix failures |
| `CR` | Review code and fix blocking findings, even when invoked alone. For a read-only review, ask in plain language. |
| `VR` | Verify each requirement. Rework implementation gaps. If evidence is unavailable, report the gap and resume verification when possible. |
| `DD` | Record planned work, including blockers and pending verification, or completed Direct work on request |
| `GC` | Finalize delivery and commit remaining story changes |
| `!!` | Reconcile the current story, restart through verified DD, and stop before GC |
| `RPD` | Full flow with independent SA after AR and scenario checks inside CR |

## Working context and verification

File headers help a new agent locate responsibilities, important constraints, and design reasons.
RPD reuses existing module documentation and updates it when those facts change. Source edits do
not need a running change log in the header; Git records that history.

Review independence and reviewer reuse keep implementation assumptions from carrying unchecked into
review. Results expose risk, review round, reviewer reuse, material findings, and a clear verdict.

Workflows that include `DD` also document blocked stories. The same note records completed work,
the current `VR` result (or that it hasn't run), missing evidence and how to resume. Update it in
place when work continues. A blocked note leaves acceptance criteria open and does not authorize
delivery.

Reviews follow the story base and relevant inputs rather than freezing the entire repository.
Unrelated work and commits preserving reviewed inputs and scope leave existing conclusions valid.
Follow project test selection and required gates. Reuse valid results across stages and review rounds.
After a fix, including during ET, rerun affected checks and widen coverage if the impact is unclear.
Material input changes need affected-area reassessment. Expanded scope, protected-boundary changes,
uncertain reach, or a different reviewer require full review. Reviewers remain read-only.

The skill is the single source for [authorization and risk routing](skills/rpd/SKILL.md#intent-and-routing),
[review rules](skills/rpd/SKILL.md#review-contract), [file headers](skills/rpd/SKILL.md#file-comment-blocks),
and [stage contracts](skills/rpd/SKILL.md#commands). Maintainer validation is documented separately in
[the test guide](.docs/tests/README.md).

## License

MIT
