# Branch naming and publishing identity

For new task provisioning, load the selected entry's `branching` strategy in
ignored `config/repositories.yaml` and check it against the target repository's
contribution policy. Do not apply a default repository's policy to another task.

## Resolve the name

- `explicitBranchRequired: true` requires the exact user-supplied branch.
- Otherwise establish whether the task is linked to a real issue/work item or
  explicitly issue-free from the request and verified task context. Unknown
  association is not issue-free. A linked task with a missing or ambiguous
  identifier blocks naming; do not select an issue-free form to bypass it.
- Select the configured task type. A template may be a string or a mapping with
  exactly `linked` and `unlinked` strings. Select the variant by task association,
  not by whether an identifier happens to have been supplied. Linked templates
  must contain `{identifier}` before `{description}`; unlinked templates must
  contain `{description}` and omit `{identifier}`. Apply the same compatibility
  check to a legacy string; a mismatch blocks rather than changing it ad hoc.
- Supply every selected placeholder: `{alias}`, `{identifier}`, `{description}`.
  Preserve configured prefixes and required aliases. Do not invent identifiers,
  substitute PR numbers for issue/work-item identifiers, or use unsupported
  types/prefixes. Multiple candidate issues require clarification of the task's
  naming identifier.
- Descriptions are concise lowercase kebab-case subjects, not filler sentences.
  An illustrative `fix/{identifier}-{description}` yields `fix/123-focus-dismissal`.
- A GitHub head label's `owner:` names a fork, not a branch prefix.
- Validate the complete result against repository policy and
  `git check-ref-format --branch`; Git syntax alone does not establish policy.

For example, a docs strategy can support both task associations:

```yaml
templates:
  docs:
    linked: docs/{identifier}-{description}
    unlinked: docs/{description}
```

With an actual issue `123` and description `rendering-guidance`, this resolves to
`docs/123-rendering-guidance`; an explicitly issue-free task resolves to
`docs/rendering-guidance`. The same selection rules apply to other task types,
without imposing a universal prefix or changing explicit-branch strategies.

Resolve the exact name before provisioning or delegating new implementation.
Verify the actual owning checkout/branch before edits or commits.
Keep review-only work on the PR's actual branch. Never rename an active/published
branch, change tracking/PRs or create duplicate workspaces to repair a mismatch.
Such migrations need a separate decision and applicable protected-action approval.

## Host-specific local branch mapping

Only when the selected host cannot provision the configured name, distinguish
its actual local task branch from the configured publishing branch. Prefer a
supported exact-name option; never misuse a base-branch parameter for naming.
An app-generated local branch may remain unchanged in its verified task worktree.
Record both names in the owning context and delegated assignment.

When publication is authorised, use the recorded exact publishing repository,
remote and branch, not an inferred upstream or generated local name:

```sh
git push <pushRemote> HEAD:refs/heads/<configured-branch>
```

Apply [Git safety](git-safety.md#updating-an-existing-task-branch) before the
first and every subsequent publication. Do not add `-u`, change tracking,
rename destinations or publish another branch to accommodate an app tool.
PR creation must target the actual published head; report scope limitations
if a tool cannot select it. Branch mapping grants no push or PR authority.
