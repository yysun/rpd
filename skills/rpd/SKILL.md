---
name: rpd
description: >
  Run or explain the RPD development workflow. Use for ordinary repository work and command-like
  invocations of EX (explore any idea, including non-coding decisions), SA (Scenario Analysis), RPD, REQ, AP, AR,
  SS, TT, ET, CR, VR, DD, GC, or !!.
---

# RPD - Requirements, Planning, and Development Workflow

**Version:** `3.17.2`
**Repository:** https://github.com/yysun/rpd

## Principles

- Explicit user instructions override this skill. If a skill rule causes a pause, permission request,
  unfinished work, or departure from user intent, link its SKILL.md, quote the rule, and explain its
  application, distinguishing requirements from interpretation.
- Continue authorized work to its endpoint. Resolve routine choices and respect settled decisions.
  Ask only for missing authority or when progress depends on the user's choice about a material
  trade-off in behavior, scope, cost, compatibility, or acceptable evidence. Ask one focused
  question with a recommendation and the trade-off.
- Report actual work and evidence limits: versions, environments, verification levels, and pending
  runtime conditions. Establish feasibility before promising outcomes; declarations and local checks
  alone do not prove overall behavior.
- Return corrections to the stage responsible for the affected work. Apply its safeguards and
  revisit only the decisions, work, and evidence the finding invalidates.
- Follow project test selection and required gates. Use the smallest set of checks that covers
  affected behavior and contracts. Reuse valid results across stages. A stage change, review round,
  or commit alone never warrants a rerun. Expand coverage only for gaps, concrete risks, uncertain
  impact, or explicit requirements.
- Understand the cause and constraints; make the smallest sufficient change that meets current
  requirements and preserves unaffected contracts. Keep unrelated refactors and speculative
  abstractions, flags, fallbacks, compatibility layers, and artifacts out of scope.

## Intent and Routing

Natural-language implementation requests authorize changes; explanation, diagnosis, review,
requirements, and planning are read-only unless changes or artifacts are requested. Explicit commands
permit their stage's changes; REQ, AP, AR, and DD edit only their documented artifacts. Commands need
whitespace, punctuation, or message boundaries; code, noun uses (“GC pauses”), and trailing emphasis
`!!` are not invocations.

Inspect the repository before classifying risk. **Protected boundaries:** public/consumer contracts;
data/persistence, schemas, and migrations; authentication/security/privacy; external dependencies/integrations;
infrastructure/deployment; concurrency/performance/availability/reliability.

**Non-low-risk** work has material protected-boundary impact, compatibility/rollout coordination,
coordinated cross-component design, difficult reversal, significant blast radius, or an unresolved
consequential behavior/design/verification decision. Clear, localized, reversible work with straightforward
verification is low risk. File count, diff size, model identity, or touching a protected surface alone
does not escalate risk.

- **EX:** explore only, even for an imperative prompt. Never prepend EX to another workflow.
- **SA:** read-only by default. Only explicit RPD runs SA automatically.
- **Low risk:** implement, verify affected behavior, run CR, then stop without story artifacts.
- **Non-low risk:** `REQ → AP → AR* → SS(+CR*) → TT → ET? → VR* → DD`; stop before GC.
- **Explicit RPD:** the only unconditional full-process trigger; continue through GC.
- Standalone commands stop at their documented endpoint. `!!` restarts through DD without GC.

On routes that include DD, finish all actionable work and run DD for the identified story before
ending, even if work is blocked or verification is pending. DD alone never grants acceptance or
authorizes GC. Stopping before GC can include SS milestone commits.

For bugs, reproduce or localize the failure, fix its cause, and verify regression coverage.

## Conventions

- Use one unique kebab-case `{name}` per story. Derive and announce it unless ambiguous. Update in place.
  For `!!`, follow its story selection rules below. Otherwise prefer the user's selection,
  then the current session. Fall back to the most recently changed REQ
  only if the task and workspace support it. Ignore checkbox-only edits. Ask if multiple stories
  remain plausible.
- Living docs describe current behavior and stay current: top-level `.docs/*.md` by default, plus
  anything the Docs Index or project instructions list. A story's REQ, AP, E2E spec, done note, and
  any project reports are story records: later stories change them only with a one-line superseded
  note, while `!!` and reruns of the same story update them in place. Earlier stories' records are
  history: confirm their rules against code and living docs before relying on them. Report conflicts
  between documents; stop only when one blocks a decision.
- `*` repeats until pass or blocked; `?` runs only with a matching E2E spec. Stop stalled loops and
  report failures outside the current task's scope.
- Discover verification commands from scripts, manifests, CI, and docs. Full unit/integration suites
  belong to TT and story E2E scenarios to ET. Low-risk work may run existing focused tests at any
  level, including E2E, without a story spec. RPD maintainer scenarios run only when explicitly
  planned and never substitute for the current story's TT/ET.
- In TT and ET, stop at the first failure when possible. Fix the cause without weakening tests.
  After material changes, including fixes during ET, rerun invalidated checks and finish any remaining tests.
- Commits include only intended story changes and preserve unrelated staged/unstaged work. They do
  not authorize automatic push or history rewriting.

## Docs Index

`.docs/README.md` maps project areas to their living docs. It records what is current, not how to work.

- **Create:** if `.docs/README.md` is absent and the completed work adds living docs to a project
  that previously had none, DD creates the index from the living docs current at completion. Use the
  living-doc conventions above to determine which docs count. Users can also create an index manually
  for projects that already have living docs.
- **Update:** when the index exists, DD updates it when work adds, supersedes, or changes the
  status of a living doc, and removes "Not yet covered" entries the new doc covers. Edits inside a
  living doc leave the index unchanged.
- **Use:** when present, read it before relying on any `.docs/` document. Route by area to its living
  doc; treat story records as history. REQ uses it to name changed and superseded living docs; CR uses
  it for the stale-docs check. When no area matches, search story records, confirm against code, and
  report the gap.
- **Shape:** a header stating that code is the truth for behavior and dated records are history; one
  row per area with what it covers (topics and governed paths), a link, and status (`current` or
  `superseded → link`); optionally, "Not yet covered" areas with links to the records holding their
  rules. Keep it to about one screen; leave out rule content, dates, owners, story lists, and procedure.

## File Comment Blocks

For every source-editing command, add a short header when effective module documentation is absent.
Describe responsibilities, important constraints, and necessary design reasons; update only when those
facts change. Reuse existing documentation; omit code inventories and change histories. Exempt `.docs/`.

## Review Contract

- AR, CR, and VR use the routing risk definition. The primary agent reviews low-risk work;
  non-low-risk work uses an independent subagent when available, otherwise the same checklist locally
  with disclosure.
- Give reviewers artifacts, stable implementation/diff paths, evidence, and the stage checklist without
  authoring history or the author's conclusions. Reviewers stay read-only; the primary agent owns fixes.
- Review inputs include the story base, requirements, implementation, dependencies/configuration,
  tests, and evidence. Unrelated concurrent work, evidence-neutral progress, and commits preserving
  inputs and scope leave conclusions valid; no repository-wide snapshot is required.
- After material input changes stabilize, reassess affected conclusions before passing. Judge impact
  by behavior and evidence, not paths alone. Reuse the reviewer to cover unresolved findings, affected
  areas, and cross-cutting effects; reopen settled conclusions only when new evidence invalidates them.
  First review, changed reviewer, protected-boundary changes, expanded scope, or uncertain reach require
  full review.
- Block only on unmet requirements, violated constraints, missing required evidence, or concrete
  material risks within the change's impact. Explain the failure condition and consequence;
  speculative improvements and stylistic preferences are non-blocking.
- A planned probe, gate, or rehearsal that is skipped, or removed or replaced by a plan update, cannot
  pass what it was meant to prove unless the user approved that change, or approved removing the claim
  from the REQ, in conversation or project instructions; a plan or REQ edit is not approval. Report
  the unverified claim, who is affected, the potential loss, and the recovery path; the user decides.
- When review stops making substantive progress, identify the unresolved decision or missing evidence
  instead of repeating the same review. Provide evidence sufficient for the verdict without extra
  tracking fields or reporting artifacts beyond the stage contract.
- Report all material findings in priority order. Fix blocking findings, narrowly verify, and rerun
  until passed or blocked. Include stage evidence, its exact terminal verdict, and:
  `STAGE risk: low|non-low — <reason>`
  `STAGE review round: <n>; reviewer: <new|reused|not applicable>`

## Commands

- **EX** — Explore an idea in conversation. Start from relevant context, with or without a
  repository. For non-coding ideas, use the user's situation and evidence. Stay read-only
  across follow-ups until the user changes intent. Create no files or stories and leave the
  current story unchanged.
  1. Ask about five challenge questions, **one per turn**. Ask for one answer only. Never
     bundle separate asks into one sentence. Wait for each reply and build on it.
     Probe who struggles, how they cope, evidence of the problem, the riskiest assumption
     and what outcome would justify the cost. Challenge weak answers.
     Stop early when the important uncertainties are clear or follow a consequential contradiction
     further. Withhold solutions, including options disguised as questions.
  2. After questioning, **complete deep research before presenting any options or recommendation**.
     Investigate the uncertainties the answers exposed. Check available evidence (including
     project history, code and docs where relevant) against credible external sources and
     comparable approaches. Seek contrary evidence and check feasibility, costs and constraints.
     Cite the evidence and distinguish facts, assumptions and gaps.
     If required research is blocked, explain what is missing and withhold options and
     recommendations until it can be completed.
  3. Compare 2–4 distinct approaches when warranted, including simplifying or doing nothing
     where credible. Explain what each solves and leaves open, tradeoffs, evidence and likely
     failure modes. Recommend a direction, give the strongest case against it, what would change
     the decision, the smallest test with a decision threshold and what to exclude.

  Keep discussing as needed. Research new uncertainties before offering revised options. Let the
  user decide whether to proceed. Only on request, carry agreed decisions, constraints and open
  questions into REQ, leaving discarded ideas behind.

- **SA** — Analyze a feature, change, or user situation for overlooked scenarios. No story required.
  For standalone SA, follow the Review Contract only for reviewer selection. Brief any independent
  reviewer with the user’s task and scope in a fresh context, withholding the primary agent's scenario list and conclusions.
  The primary agent consolidates findings.
  Walk through the user's task. Vary relevant starting conditions, interruptions, competing actions,
  event order, recovery, and restart. What should continue, stop, or be preserved? For a reported
  incident, look for related failures. Compare expected behavior with code, tests, and available
  evidence. Distinguish inferred expectations from agreed requirements.
  Before recommending a fix, ask “Are we overcomplicating this?” Would a simpler default,
  removing a choice, or changing existing behavior cover the scenario while preserving agreed
  outcomes and constraints? Recommend the simplest sufficient solution.
  Report missing, incorrect, or unverified behavior with evidence and recommended outcomes.
  In standalone SA, after AR and within CR, rank findings by user impact and likelihood using
  the project’s priority conventions.
  If none exist, list the highest priority first and briefly explain the ranking without inventing
  a scale. Priority alone does not determine whether a finding blocks review. State coverage limits.
  Standalone SA recommends actions and stops without edits or artifacts unless explicitly requested.
  In Full RPD, the primary agent handles SA findings after AR and within CR as follows:
  - For an agreed requirement violation, automatically correct and verify it through the responsible
    stage, subject to existing authorization and review rules.
  - For an unresolved product decision needed to proceed, ask one focused question with a
    recommendation and its trade-off. Continue independent work.
  - Report optional improvements and defer them by default.

- **REQ** — Create/update `.docs/reqs/{yyyy}/{mm}/{dd}/req-{name}.md`, then stop.
  What can be left out without sacrificing the user's goal or agreed commitments?
  Record the problem, outcome, verifiable checkbox acceptance criteria, constraints, non-goals, and blocking
  questions; specify outcomes rather than implementation steps. Name earlier requirements, plans, or
  living docs the story supersedes, and the living docs whose rules it changes.
  Use SA's questions to discover where different user intentions call for different outcomes.
  Record only scenarios that change acceptance criteria, constraints, or consequential decisions.

- **AP** — Create/update `.docs/plans/{yyyy}/{mm}/{dd}/plan-{name}.md`; auto-run AR. Standalone AP stops there.
  Inspect first and keep the plan proportional to the work. Record outcomes, boundaries, consequential
  decisions, sufficient validation, and real risks. In `## Phased Tasks`, group executable checkbox tasks
  under numbered headings named for each phase's outcome. Order phases and tasks by dependency and
  call out prerequisites when the reason for the order is unclear. Use a single phase when the tasks
  form one coherent group. Tasks name files, behavior, or commands and serve requirements or preserved
  contracts. Leave routine implementation choices to SS. Omit downstream review/delivery bookkeeping.
  Use SA's questions to plan checks for consequential variations. Specify how to trigger each
  and observe the expected outcome. Apply AR's feasibility-probe rule.
  Include tasks updating the living docs whose rules change. Identify one-way changes: data migrations,
  persisted formats older versions cannot read, and breaking removals from a public contract.
  Create `.docs/tests/test-{name}.md` for executable user flows, observable public/external boundaries,
  or regression-prone critical paths; skip pure internals without such a surface. Scenarios need
  initial conditions, actions, and observable outcomes. AP executes no tests and edits no source;
  implementation requires AR to pass and, in explicit RPD, SA to pass.

- **AR** — Review REQ, AP, and any E2E spec for testability, simplicity, architecture, boundaries,
  dependencies, phase and task order, edge cases, compatibility/rollback, one-way changes, executable
  tasks, coverage, constraints, and non-goals. Challenge the REQ and plan rather than audit them: ask
  what the user would lose if each part were removed; whether project code, the platform or standard library, or
  an installed dependency already covers it; and whether removing or changing code beats adding it.
  Cut unnecessary implementation work while preserving safety, data protection, compatibility, and
  required verification.
  Independently use SA's questions to find a plausible sequence where every criterion passes
  but the user's task fails. Challenge defaults and interactions. Would the planned
  checks catch that failure?
  Raise concrete gaps under the Review Contract without expanding scope or adding a separate report.
  Review against the agreed outcome. A product or design decision the user stated or approved stays in
  the REQ, plan, and E2E spec unless the user explicitly approves that specific change or removal; AR
  may challenge it by stating what the alternative gains and what the user gives up, and may pass with
  that suggestion open. Resolve blocking decisions, including a genuinely unclear outcome, with viable
  options, tradeoffs, and a recommendation; when the choice is the user's, block with one focused
  question. Pass a feasible, sufficiently verifiable plan
  with no blocking flaws even when an optional suggestion is open. Do not manufacture alternatives or
  require routine implementation details. Inspect tests, configuration, and evidence without executing
  verification commands. Required runtime feasibility becomes a bounded first SS probe with decision
  criteria, not a full suite or E2E. Failed probes or material architecture changes stop dependent work,
  update story artifacts, and return to AR.
  For blocking flaws, return to REQ for requirements and AP for plans or E2E specs as needed.
  Revise affected documents in place, then rerun AR. No source edits.
  Report `AR passed: no blocking architecture flaws`, `AR fixed: <summary>; rerun result passed`, or
  `AR blocked: <reason>`. A block stops implementation.

- **SS** — Implement the current plan; without an AR pass since its latest material change, enter
  planned routing. In explicit RPD, wait for the post-AR SA pass as well.
  Read story artifacts and execute the approved tasks in order without adjacent improvements.
  Prefer existing patterns and direct solutions. Avoid abstractions for hypothetical reuse.
  Every changed line should serve the requested outcome or a necessary safeguard.
  When implementation departs from the plan, update the plan with the reason
  before continuing, not after the code. Check off tasks only when repository/command evidence proves
  their outcomes; TT/ET close their own tasks.
  Before editing a one-way change the user has not explicitly requested or approved as that specific
  change, stop once for approval, even in explicit RPD; this is missing authorization, so independent
  in-scope work continues. A one-way change found during SS is a material architecture change and
  returns to AR. When stopping or yielding partway through a hard-to-undo step (a migration, removing
  an old flow or its tests, switching a core flow), first reach a consistent point or record decisions,
  open items, and risks in AP.
  Before editing, record the story's Git base in AP; recover the earlier story base when resuming and
  preserve it across reruns. Include relevant changes already present at entry in the story scope.
  After completing an independently revertible implementation milestone, automatically commit locally,
  record its hash and verification status in AP, and continue. SS authorizes these commits unless the
  user forbids them. Stage commits do not mean acceptance or replace CR/TT/ET/VR.
  Reuse current verification; run additional focused checks only for changed behavior or unresolved
  uncertainty. Complete SS implementation tasks and batch remaining checks before auto-running CR.
  Do not insert CR between tasks or milestones. Later material changes to implementation, tests,
  requirements, or plan trigger CR under the Review Contract. Task boundaries,
  commits, test execution without edits, and checkbox updates alone trigger neither checks nor CR.

- **TT** — Use project-selected tests and valid prior results to cover affected behavior. Run only
  outstanding unit and integration checks. Report missing suites or coverage gaps.

- **CR** — Review the story's entire change since its Git base: all story commits plus remaining
  staged, unstaged, and untracked changes. Recover a missing base from story/history before reviewing
  committed work; use the uncommitted diff when there are no story commits. Evaluate the change against
  requirements, plan, and tests for scope, architecture, correctness, edge cases, performance,
  maintainability, security, migrations, compatibility, coverage, and stale docs, including living docs
  that contradict the change. Block deleted or rewritten tests whose guarantees have no passing
  replacement unless the intended behavior change comes from the user's request or approval.
  Could the same outcome be achieved with less code, fewer abstractions, fewer states or fewer
  dependencies? Identify unnecessary complexity introduced by this change.
  In explicit RPD, apply SA within this same CR review. Trace the agreed scenarios through the
  implementation and tests. Look for new failures caused by interactions, interruptions or recovery.
  Report the sequence and evidence in CR without another reviewer or SA verdict. Route requirements
  and coverage gaps back through REQ or AP and the affected gates.
  In planned workflows, return blocking implementation fixes to SS. Apply SS safeguards, verify
  the fix, and rerun CR. Direct and standalone CR fix and verify in place before repeating CR.
  Report `CR passed: no major findings`, `CR fixed: <summary>; rerun result passed`, or
  `CR blocked: <reason>`.

- **VR** — Compare each acceptance criterion with the plan, E2E spec, code behavior, tests, docs,
  and review state without adding goals or preferred designs. Reuse valid review and test evidence;
  investigate gaps or contradictions rather than repeating completed verification. Record
  complete/incomplete/blocked with concrete evidence; update REQ checkboxes and uncheck stale claims.
  Do not relax criteria to pass. Could the observed results still occur if the promised behavior
  failed? Mark unsupported claims incomplete.
  Pass only with every criterion evidenced and every AP task complete; DD is not a prerequisite.
  Report `VR passed: all acceptance criteria complete` or `VR incomplete: <missing work>`.
  For implementation gaps, update story artifacts, run `SS → CR* → TT → ET?`, and rerun VR.
  For evidence gaps, run missing checks. If required evidence is unavailable, report what blocks
  verification, keep the claim incomplete, and resume verification when possible.

- **ET** — Use the named E2E file or the current story's matching spec. If absent, ask for its path
  without creating one. Reuse passes under equivalent conditions and run the remaining scenarios.
  Record expected and observed behavior for failures.

- **DD** — Write `.docs/done/{yyyy}/{mm}/{dd}/{name}.md`. Update the same record when work resumes.
  Use a short PR-style Summary, Verification, and specific Notes. Avoid duplicating other docs or
  the changelog. Maintain `.docs/README.md` per Docs Index.
  - **Planned work:** Include the complete current VR result verbatim or state that VR has not run
    for these changes. A VR pass is required to report completion and mark documents listed in
    REQ as superseded with a one-line note.
  - **Blocked work or pending verification:** State the limitation up front. Record completed work,
    blockers, outstanding criteria or evidence, and how to resume. Keep unmet criteria open.
  - **Completed Direct work:** Run DD only on request. Derive scope and name from the request,
    session, and relevant Git changes. Ask only if scope is ambiguous. Record the outcome, decisions,
    actual checks, results, and limitations. Update affected living docs. Do not create a story,
    reconstruct REQ, AP, or E2E artifacts, run VR, or claim a VR pass.

- **GC** — Finalize delivery: inspect status, ensure relevant verification is current, and commit any
  remaining intended story changes with a conventional delivery message. Preserve earlier milestone
  commits and report the hashes; if nothing remains, report existing commits without an empty commit.
  Stop on ambiguous unrelated changes. GC does not trigger CR.

- **!!** — Resolve an existing story before making any edits. Never create a story or select by
  recency alone.
  1. Use the story the user names. If the name is ambiguous, list the closest candidates and ask
     the user to choose. If it cannot be found, ask which existing story they meant.
  2. If none was named, use the clearly active story in this session.
  3. Otherwise compare the correction with existing stories and workspace evidence. If exactly one
     story fits, announce it and proceed.
  4. If several fit, list the closest candidates and ask the user to choose.
  5. If none fit, ask which existing story the correction belongs to.

  When clarification is needed, ask one focused question and wait for the answer.
  Once resolved, reconcile the correction across
  REQ, AP, and E2E spec; reopen stale criteria/tasks, including affected living-doc tasks, reapply AP's E2E decision, and invalidate AR.
  Reconciliation is documentation-only. Run `AR* → SS(+CR*) → TT → ET? → VR* → DD`; stop before GC.

- **RPD** — Run `REQ → AP → AR* → SA → SS(+CR*) → TT → ET? → VR* → DD → GC` without inter-stage approval.
  After AR passes, require independent SA even for low-risk work. Use a fresh read-only subagent
  distinct from the author and AR reviewer. Give it the user task, scope, REQ, plan, any E2E spec
  and relevant existing behavior. Withhold prior review conclusions and separately proposed scenarios.
  Ask which realistic user sequence could defeat the agreed outcome despite passing the planned checks.
  Apply the Review Contract with this reviewer rule. If independence is unavailable,
  report `SA blocked: <reason>` instead of substituting self-review.
  Return material omissions to REQ for outcomes or AP for plans and tests. Preserve agreed decisions
  and record corrections in existing artifacts only. After material changes to
  requirements, plan or E2E spec, rerun AR then independent SA before dependent SS work. Report
  `SA passed: no blocking scenario gaps` or `SA blocked: <reason>` with evidence and coverage limits.
  On resume, require current AR and subsequent independent SA before continuing implementation or
  accepting it. Reuse CR only if it covered implemented scenarios. Code-only fixes retain valid SA.
  Once VR passes, complete DD and then GC before reporting the story complete. Report the final local
  delivery commit hash or, if GC finds nothing left to commit, the existing story commit hashes.
  Treat SS milestone commits as progress and continue through the remaining stages.
  If blocked or missing authorization, finish independent work, run DD for the identified story,
  and report the blocked stage or criteria, cause, and how to resume. Mid-sequence entry skips only
  fresh matching artifacts and gates passed after their latest material update.
