# Scoped repository context

Before substantive planning or codebase research, gather the context below for
the assigned scope. This read-only discovery is the check itself, not another
planning stage or a reason to provision a workspace. For a small question, a
short receipt is enough; do not inventory unrelated packages.

Establish the target repository, revision, relevant dirty state and task paths.
Distinguish directly observed metadata from caller-supplied evidence and unknown
values. When paths are not yet known, record provisional scope and refresh it
when the investigation identifies the affected paths.

- **Instructions:** Read applicable root guidance such as `AGENTS.md`,
  `CLAUDE.md`, `.github/copilot-instructions.md` and contribution guides. For
  each task path, check its ancestor directories from the root for nested
  instructions, plus matching path-scoped rules such as
  `.github/instructions/*.instructions.md`. Follow the host's scope and
  precedence rules; do not invent precedence or treat every discovered file
  as globally applicable.
- **Skills:** Check the available host catalog and repository skill metadata,
  including `.agents/skills/*/SKILL.md` or other declared locations. Identify
  relevant skills and load their required references through the supported
  host mechanism, subject to current permissions. Record selected sources and
  gaps; file presence alone does not establish registration or tool availability.
  Do not load unrelated skill bodies or install skills to complete this check.
- **Commands:** Read relevant manifests, lockfiles, scripts and contribution/CI
  guidance. Resolve applicable install, lint, test, typecheck and build recipes,
  following script references rather than guessing from a script name. Record
  each exact command, repository/package working directory, prerequisites and
  source path/line. Label a recipe **source-resolved, not executed**; retain
  unresolved recipes as gaps. An **executed** result needs the actual revision,
  working directory, command, exit code and observed output; preserve supplied
  execution evidence as supplied, not independently verified.
- **Release obligations:** Check affected-package contribution and release
  rules, including change files, generators, versioning and documented
  exemptions. Record what applies, its source and any required recipe using the
  command fields above. For example, discover whether the scoped Fluent UI
  change requires a change file; do not assume one command or a docs exemption
  applies to every package. Unknown policy is not proof that none is required.

Do not execute discovered commands while gathering context. The check grants
no setup, install, edit, generation, release or publication authority. Missing
or conflicting guidance blocks only the dependent claim or action; state what
is missing rather than inventing a command or silently waiving a requirement.

Keep the receipt in the conversation or existing private task storage using the
[handoff guide](task-handoff.md), not a mandatory target-repository `context.md`
or a committed task log. Include sources, selected skills, command evidence
status, release obligations and gaps. Reuse it only while the revision, task
paths and relevant instruction, skill, command and policy sources are unchanged;
refresh affected portions on drift, including uncommitted changes.
