# Planning a bounded change

Apply [entry's proportionality and authority rules](agent-entry.md).
Use this guide when planning is requested or material uncertainty needs a
separate design pass. Small, understood changes need acceptance checks, not a
mandatory planner, plan document or extra approval.

## Ground the approach

Complete or refresh the [repository context check](agent-entry.md#repository-context-check)
before designing the approach. Carry its scoped instructions, selected skills,
source-resolved command recipes and applicable release obligations into the
plan; record gaps without treating unexecuted commands as passing checks.

Establish the requested outcome, exclusions, target/revision and acceptance
criteria from the request and existing contracts. Inspect applicable repository
instructions, current code, callers, tests and reusable patterns. Cite decisive
paths and lines; separate observed facts from assumptions and open questions.
Do not treat another agent's summary as verified source evidence.

Choose checks using the [behaviour-verification guidance](finish-task.md#verify-observable-behaviour):
independent expectations and relevant intermediate observations should distinguish
the requested outcome from plausible failures, not mirror the proposed code.
Use only techniques warranted by the change; planning does not execute them.

Compare the smallest viable approach with meaningful alternatives, including
no change where relevant. Explain compatibility, failure paths, migration risk
and maintenance cost. For UI changes, include applicable interaction,
accessibility and error-state contracts, not an unrequested visual redesign.

## Make the work executable

For multi-part work, identify complete, verifiable slices with their intended
changes, acceptance checks and actual prerequisites. Name slices clearly and
check dependencies for missing references, self-dependencies and cycles.
Only completed prerequisites unblock dependent work; failed or blocked work
does not. Do not turn a single change into a graph administration exercise.

Use the context receipt's validation recipes, working directories and source
locators, refreshing them for newly affected paths. Include required change
files or other release obligations in the relevant slices and acceptance
checks. Mark commands as proposed unless execution evidence is supplied.
For broad migrations, consider introducing compatibility first, moving callers,
then removing the old contract only after consumers no longer depend on it.

Assign one writer per shared surface. Concurrent edits require verified isolated
workspaces and an integration plan under [workspace guidance](start-task.md).
A plan does not authorise workspace creation, execution or publication.

## Return and hand off

Return the recommended approach and rationale, affected surfaces, slices and
dependencies where useful, acceptance checks, risks and unresolved decisions.
Keep the result in the conversation or existing authorised task storage; do not
create project tracking files or tracker tickets merely to plan.

Planning-only requests stay read-only. An existing bounded implementation request
does not require redundant approval after planning; material scope, behaviour,
safety decisions and host-required approvals still need resolution. A delegated
planner returns to its coordinator rather than starting implementation.
