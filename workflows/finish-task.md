# Delivery

## Authority and personal defaults

This guide defines safe delivery, not standing permission to publish. Use the
current user's explicit task or trusted personal/host instructions. A teammate
cloning this library does not inherit the owner's commit/push consent.
An existing explicit opt-out delivery preference remains valid: when the user
has selected it, completed implementation includes commit, push and maintaining
an existing PR without repeatedly asking. Otherwise establish the affected
operation's authority before performing it.

For a user with that standing preference, "do not commit", "do not push",
"keep local" or narrower instructions limit the affected operation. Record
the restriction and carry it through delegation and resumption. Otherwise
repeat delivery for completed follow-up fixes within the same approved scope.
Creating a PR is opt-in: create one only when the user requests it.
Skip opted-out steps without repeatedly asking to perform them. PR metadata
must describe the published head, not claim that local-only work was delivered.

The owning coordinator/publisher performs authorised delivery once for the task.
Delegated workers return their changes and evidence to that owner; this does not
make every implementation worker an independent committer or publisher.

Delivery applies to authorised implementation, not review, diagnosis,
planning or suggestions. It does not authorise unrelated edits, merging,
approving/submitting reviews, posting comments, changing draft/ready state,
destructive Git actions, changing remotes/tracking, or activating a scheduler.
The host's permissions and repository policies still control. If they require
a task-specific permission that a standing instruction cannot satisfy,
report the exact restriction and obtain that permission rather than bypassing
it or silently skipping delivery.

Load this workflow before implementation, together with
[Git safety](../conventions/git-safety.md), the target repository's instructions
and applicable authentication/setup overlays. Apply
[publication checks](../conventions/publication.md) before uploading content.

## Establish ownership and destination

Record initial staged/unstaged changes and task-owned hunks before editing.
Keep unrelated changes and pre-existing staged content out of the commit.
A file path alone does not establish ownership: if edits overlap and cannot
be separated confidently, pause the affected commit rather than stage the
whole file or rewrite another person's work.

Verify the owning task/session, actual checked-out branch, account, configured
publishing remote/repository/branch and any existing PR identity. Use the
recorded explicit user-approved destination for an existing task where
applicable; otherwise resolve local configuration through
[branch naming](../conventions/create-branch.md). An explicitly selected standing
default supplies authority, not missing configuration or destination evidence.
Do not infer the push target from an upstream or similar branch name, switch
branches, provision a duplicate worktree or choose a default/protected branch
automatically.

Resolve a task's existing PR from the recorded locator or a unique verified
match for its exact head repository and publishing branch, confirming task
scope and intended base. Record that identity. Ambiguous matches block PR
metadata editing, not independently safe commit/push steps. A closed/merged PR
is not an edit target or permission to create a replacement.

## Verify observable behaviour

Ground acceptance checks in the request and authoritative contracts, not only
what the implementation currently does. Identify the expectation's source,
relevant boundaries and limits. Resolve conflicting expectations before treating
a result as correct. Use existing task context or tests, not a mandatory new
specification document.

Choose the smallest existing check that distinguishes the intended behaviour
from the failure. Add focused regression coverage where appropriate; a
documentation-only change may need only source/link inspection. Do not require
an oracle framework, property or mutation testing, installations or additional
agents by default.

For stateful, algorithmic or other behaviour that simple examples may miss,
select the useful techniques rather than impose the whole list:

- Derive a simple expected result or independent reference model from the
  contract. Reusing the production calculation to generate its expected answer
  can reproduce the same defect.
- Check meaningful intermediate states or events as well as final output.
  Exercise relevant boundaries and sequences, not just a successful end state.
- Where safe and useful, confirm the check rejects the known violation or a
  deliberately wrong observation. For example, an ordering check should reject
  a result with two contractually ordered items reversed. Keep such challenges
  within the worker's execution/edit authority and isolated fixtures, not live
  systems or production data. An unrelated crash does not demonstrate that the
  intended assertion detects the violation.

Neither the implementation nor its reference model is automatically right.
Resolve disagreements against the expectation's authority; agreement between
agents is not a substitute. When a bug escapes a check, determine whether the
check reached the case, observed its effects and enforced the expected behaviour.
Strengthen the relevant check where warranted and report remaining evidence
gaps; a passing result does not prove that the checker can detect every failure.

## Delivery sequence

1. [Verify the requested outcome](#verify-observable-behaviour) against the
   acceptance checks established before implementation, not merely whether
   the patch or tests exist.
   Complete repository-required and task-relevant validation. Distinguish new
   failures from established baseline failures and optional/unavailable checks.
   Do not claim completion or silently waive required failing/unavailable checks;
   explain the blocker and obtain direction if delivery needs an exception.
2. Inspect the final task diff. Stage only owned changes using explicit paths
   or hunks, then inspect the exact index, including filenames and modes.
   Commit the completed task changes with the repository's message/trailer
   rules. Do not amend or create an empty/duplicate commit on a resumed run.
3. Recheck account, destination, local branch and current remote tip. Apply
   [existing-task push checks](../conventions/git-safety.md#updating-an-existing-task-branch);
   push normally with the explicit publishing refspec. Do not force push,
   rename destinations or change tracking to repair a failure. Verify the
   remote branch equals the intended committed revision.
4. If the task has an existing open PR, synchronise its metadata below against
   the final net diff and intended base. No PR is a normal outcome when its
   creation was not requested; it is not a reason to stop before commit/push.
5. Verify the saved metadata and report the actual delivery state concisely:
   committed/pushed revision, existing PR if any, or exact blocked steps.
   Retain the workspace under [workspace retention](start-task.md#retain-or-propose-cleanup);
   delivery never authorises cleanup.

## Keep an existing PR current

Re-read the PR's live state, head/base and title/body after pushing and
immediately before editing. Confirm the remote PR head is the intended revision.
Review the final net change, not just the latest commit or the original task
description. Update a stale title to describe the actual scope while retaining
required prefixes, issue references and deliberate author wording where accurate.
Do not rewrite an already accurate title merely to show activity.

Refresh the task-owned summary, relevant validation/limitations and evidence.
Preserve the live repository template, headings, comments, checklists,
unrelated author content, attachments and draft/ready state. Reconcile
concurrent edits using the host/provider's guarded edit mechanism; re-read and
merge on a conflict rather than overwrite newer content. Follow the provider's
supported metadata tools and authentication rules.

Where the host requires an Agent assessment, refresh its single versioned block
at the top using the host's exact schema, current final head revision and
observed evidence. Honour an explicit opt-out. Never fabricate scores or CI
results, duplicate the block or introduce a GitHub-only format into another
provider without a requirement. The exact required assessment revision field
must be preserved even when a personal profile otherwise restricts revision
hashes in ordinary PR prose. Do not impose that personal style on other users.

If publication or metadata editing fails or has an uncertain result, inspect
the remote/PR before retrying. Do not repeat successful steps or create
another commit/PR to recover. Report partial delivery explicitly, for example
"pushed; PR description update blocked by authentication", with the remaining
action. Never turn a metadata failure into an assertion that nothing was pushed.
