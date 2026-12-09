# Workbench

A portable workflow library with optional specialist skills and separate personal
configuration. Target repositories remain the authority for shared contribution
policy. Read the Markdown directly: there is no runtime, dependency installation,
test suite or validation CI required to use this library. This is not an
installed agent framework or scheduler.

## Start here

Read [AGENTS.md](AGENTS.md) and [agent entry](workflows/agent-entry.md). Entry
contains proportionate triage and routes to operational guides:

| Need | Guide |
| --- | --- |
| Establish repository context before planning or research | [Context check](workflows/repository-context.md) |
| Select, validate, create or retain a workspace | [Workspace](workflows/start-task.md) |
| Implement, commit/push or maintain an existing PR | [Delivery](workflows/finish-task.md) |
| Choose checks for the intended behaviour | [Verification](workflows/finish-task.md#verify-observable-behaviour) |
| Address feedback on owned work | [Feedback](workflows/address-feedback.md) |
| Review code or a plan | [Review](conventions/review-protocol.md) |
| Plan an uncertain or multi-part change | [Planning](workflows/plan-task.md) |
| Hand an existing PR to Teg for bounded maintenance | [Teg workflow](workflows/teg.md) |

Load only the applicable sections. The short legacy convention files remain
compatibility pointers for existing host instructions; they are not extra
prerequisites. See [retiring pointers](#retiring-compatibility-pointers) before
removing one. Reviews and planning remain read-only. Protected Git effects,
new PRs, review submission, scheduler activation and cleanup need their own
authority. A clone does not grant publication consent.

The context check gathers scoped instructions, relevant skills, source-resolved
commands with working directories and applicable change-file/release rules.
It does not run those commands or require a `context.md` in target repositories;
keep its receipt in the conversation or existing private task storage.

## Personal use versus team adoption

For team use, select the shared entry point and the capabilities actually needed.
Each person supplies their own repository configuration and explicit authority.
Do not copy the owner's private files or presume their automatic delivery,
editor, review-depth or styling preferences apply to somebody else.

A trusted personal host instruction can explicitly designate this checkout as
the current user's personal workbench. Only that selection enables loading an
ignored `.local/agent-profile.md`, unless that instruction explicitly chooses
use without a profile. Missing/unreadable profiles are disclosed, not silently
skipped; expected profiles block only decisions that depend on them, as defined
in [entry](workflows/agent-entry.md#personal-selection-and-authority).
Merely contributing to this repository or finding the file does not select it.

For example, configure the selected host through its supported personal settings:

```text
Use <absolute-workbench-root> as my personal workbench.
Read its workflows/agent-entry.md for each new task, review and resumed assignment.
Load my .local/agent-profile.md; if unavailable, report it and pause dependent work.
```

Replace the placeholder locally. This example does not change host settings,
create a profile or establish consent on anyone's behalf. Preserve already
explicit standing instructions and task opt-outs across delegation/resumption;
do not make an opted-in user repeatedly request ordinary delivery.

For repository-dependent setup, inspect
[the example](config/repositories.example.yaml) and create an ignored
`config/repositories.yaml` with verified paths, remote roles and branch strategy.
Never overwrite existing configuration or use the example as a fallback.
The [configuration guide](config/schema.md) explains the settings. Generic
read-only work does not require a workstation inventory.

## Optional capabilities

### Agents

[Researcher](.github/agents/researcher.agent.md) answers bounded codebase
questions with read/search tools. It traces callers, contracts and failure paths,
identifies reusable mechanisms and returns cited evidence and uncertainties.
It does not execute checks, edit source or turn research into an unrequested
implementation plan.

[Planner](.github/agents/planner.agent.md) provides a read/search-only design
pass using entry and the planning guide. It compares practical approaches and
returns evidence-backed steps, dependencies and acceptance checks without
editing or executing. Use it when planning is requested or uncertainty warrants
it, not as a mandatory stage for every change.

[Implementer](.github/agents/implementer.agent.md) makes a bounded authorised
change using the entry, workspace and delivery guides. Its tools permit
read/search, editing and shell. It preserves existing work, runs covering checks
and returns changes and evidence; the owning coordinator retains authorised
delivery and arranges required independent review or verification.

[Reviewer](.github/agents/reviewer.agent.md) is an optional
Copilot custom-agent definition. It reads the existing entry and review protocol
rather than duplicating them. Its tool list permits read/search, not shell,
editing or posting. The caller supplies complete diff, PR-comment and execution
evidence and coordinates any required independent second pass.

[Tester](.github/agents/tester.agent.md) independently runs existing covering
checks and verifies acceptance criteria using the entry, workspace and delivery
guidance. Its tools permit read/search and shell, not dedicated editing tools.
It reports actual commands, results and gaps; fixes and publication remain with
their authorised owner. Shell can still write files, so execution permissions
and workspace safeguards remain necessary.

[Accessibility](.github/agents/accessibility.agent.md) diagnoses Fluent
accessibility claims through the existing specialist skill and W3C WAI
references. Its tools permit read/search, shell and web research, not dedicated
editing tools. Runtime and assistive-technology capabilities depend on the host;
missing evidence remains a limitation. It returns diagnosis and fix directions,
leaving source fixes and publication to their authorised owner.

[CI fixer](.github/agents/ci-fixer.agent.md) reproduces a reported failing job,
makes a bounded local correction and reruns the relevant checks. Its tools
permit read/search, editing and shell. The caller supplies run/revision/log
context; infrastructure and pipeline changes return to the coordinator.
It never weakens validation or equates a local pass with successful remote CI.
Delivery and remote CI operations remain with their authorised owner.

[Debugger](.github/agents/debugger.agent.md) reproduces and diagnoses a
reported application/runtime defect, traces relevant source and contracts, and
returns evidence-backed conclusions and a focused fix direction. Its tools
permit read/search and execution, not dedicated editing tools; it does not
modify source, tests or configuration. It is distinct from the CI fixer, which
can make a bounded local correction to an assigned failing job.

[Feedback fixer](.github/agents/feedback-fixer.agent.md) classifies supplied
feedback on owned work against current code and fixes only items the user or
task scope authorises. Its tools permit read/search, editing and shell. The
caller supplies complete feedback, including inline threads, and its retrieval
limits. It returns draft replies; replies, thread resolution and delivery remain
with their authorised owner.

The `.github/agents/` location supports repository-scoped discovery in compatible
Copilot hosts; it does not install the agent globally or expose it automatically
in other repositories. For cross-repository use, explicitly provide the actual
authorised Workbench root and use the selected host's documented loading
mechanism. Keep the referenced guides available alongside the definition.

Before relying on an agent, verify it appears in the host's catalog, the guides
can be read and the effective tools match the declared list. Definition creation
is not a live compatibility or permission-enforcement test. No plugin, runner or
automatic review pipeline is included.

### Specialist skills and host guidance

[Fluent accessibility diagnosis](skills/fluent-a11y-diagnosis/SKILL.md) contains
evidence-backed diagnosis and supervised remediation, with plain-language
Markdown findings. W3C WAI is its primary standards reference.
[Runnable PR evidence](skills/fluent-a11y-diagnosis/references/pr-evidence.md)
is required only when selected by task, repository or personal policy.

Skills are not automatically registered. Explicitly load their entry and
stage-specific references, or verify the host's supported registration.
Instructions alone do not prove diagnostic accuracy or browser/AT execution.

The [scheduler checklist](integrations/scheduler.md) is optional guidance,
not an installed or verified adapter. Start with one selected host and bounded
trials of loading, delegation, resume and opt-outs. Do not activate integrations
merely to read these documents.

## Publication and private state

Tracked files contain sanitised shared guidance, optional skill instructions and
an illustrative configuration. The explicit `.gitignore` allowlist excludes
real config, profiles, account/setup overlays, internal assessment material,
browser/debugging helpers, originals and task history. New files require
deliberate review and an exact allowlist entry; never force-add them.

Private visibility and passing scanners do not establish disclosure permission.
Inspect staged filenames, modes, links and contents; already tracked files are
not protected by ignore rules. Follow [publication](conventions/publication.md).
Git is not a backup of ignored state: use [private recovery](conventions/local-recovery.md).

## Keeping instructions useful

Read changed guidance in context, follow its references and confirm it agrees
with the current user/host permissions and target repository policy. Check local
configuration only when the operation depends on it. Do not install tooling
merely to read or maintain these instructions.

Start a guidance change from observed friction or a missed outcome, not a desire
to add more rules. Keep authority and safety boundaries explicit while leaving
task-solving choices to the agent within those boundaries. Prefer a short route
to the relevant source over copying its details into every entry or agent.

For consequential workflow changes, define success before assessing the candidate
and compare it with the current guidance on representative routine and tricky
cases. Keep an unused case for a later check when practical, rather than tuning
only to the example that prompted the change. Inspect completed outcomes,
unnecessary questions and rework first; record time or token overhead only when
actually observed. Note the relevant revision, host/model and execution conditions;
different conditions limit the comparison, and one successful run is not proof
of a general improvement.

Use authorised task workspaces and existing private session storage for these
trials. Do not execute live side effects merely to test guidance, publish task
records, or add a runner, mandatory benchmark or extra stage to routine work.
Keep changes that improve the observed outcome without losing required safeguards;
revise or reject those that do not. Distinguish source/link inspection from a
live-host trial and state what remains untested.

For code changes in a target project, its own relevant tests and validation still
apply; this instruction library does not replace them. Neither a
[handoff receipt](workflows/task-handoff.md) nor polished instructions prove
agent compliance or host enforcement. Those claims need observed behaviour.

Design references include [Freehand](https://arxiv.org/abs/2612.02442) for reducing
preset task-solving decisions, [TanStack Oracles](https://tanstack.com/blog/introducing-tanstack-oracles)
for independent behavioural expectations and checks that can detect violations,
and [EvalOpt](https://github.com/microsoft/EvalOpt) for evaluating criteria against
human preferences and held-out examples. These are references, not dependencies
or installation instructions. Their results do not establish benefits for this
Workbench or justify changing host permissions or personal safeguards.

## Retiring compatibility pointers

These are aliases, not separate policy owners:

| Legacy convention | Canonical guidance |
| --- | --- |
| `task-triage.md`, `change-assessment.md` | [Entry decisions](workflows/agent-entry.md#decision-and-proportionality) |
| `code-review.md` | [Review](conventions/review-protocol.md) |
| `worktree-lifecycle.md`, `create-worktree.md` | [Workspace](workflows/start-task.md) |
| `config-validation.md` | [Workspace validation](workflows/start-task.md#validate-a-workspace) and [configuration](config/schema.md) |

Keep the current pointers: configured host instructions still use legacy paths.
When changing a host configuration with its owner's permission, point new
references at the canonical guide. Remove an alias only after positively
accounting for its configured host/user/overlay references and relevant active
or resumable tasks, migrating them with permission. Repository search alone
cannot establish that external callers are gone. Retaining a tiny alias is
preferable to breaking an unknown caller; no deadline requires deletion.
