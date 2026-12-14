# Publication boundary

Private visibility does not authorise disclosure. Keep secrets, personal paths,
internal source/process material, task records and private overlays outside
the published history. `.gitignore` is a deliberate new-file allowlist, not
protection for already tracked content or a proof of permission.

Before adding a file, inspect its contents and dependencies, choose its exact
allowlist entry and verify the intended path is no longer ignored. Never use
force-add as a workaround. Keep generated reports and local configuration
excluded. Inspect the exact staged snapshot, including filenames, modes,
links and references, after the last staging change and before committing.
Avoid broad staging commands. Recheck account, destination and actual branch
before any publication authorised under the
[delivery authority](../workflows/finish-task.md) or a task-specific request.

Read the final staged content and follow local links to confirm their targets
are intended published files, not private overlays or missing paths. Check for
personal paths, internal material, credentials and disclosure/licensing
restrictions; no scanner or passing check establishes publication permission.
If a leak is discovered, stop publication and follow the owning service's
incident process; ignore rules cannot remove existing history.

## Copy-ready comments and Markdown

Provide a requested draft comment in one fenced `text` block containing the
complete raw Markdown to copy. Keep explanations outside the block; do not
include the enclosing fence in a posted comment. Drafting does not authorise
posting, editing or submitting a review.

For GitHub, use plain `@username` mentions rather than profile hyperlinks.
Write each intentional link once as `[readable label](URL)`. Never nest links,
wrap existing Markdown in another link, or copy rendered mention/link markup
back into a draft. Preserve useful links and mentions rather than removing
them to avoid formatting them correctly.

Before handing over or publishing a comment, inspect its entire raw body,
including the greeting, every mention and every link. A formatting correction
must address all occurrences, not only the example the user flagged. When
publication is authorised, verify the saved body; inspect rendered output when
available and disclose any rendering limitation instead of claiming it was
checked.

Do not produce nested links or turn mentions into profile links:

```text
[[CLA bot's instructions](https://github.com/OWNER/REPO/issues/123#issuecomment-456)](https://github.com/OWNER/REPO/issues/123#issuecomment-456)
Thanks, [@contributor](https://github.com/contributor)!
```

Appropriate raw content inside the copy-ready block:

```text
Thanks, @contributor! Please follow the [CLA bot's instructions](https://github.com/OWNER/REPO/issues/123#issuecomment-456).
```
