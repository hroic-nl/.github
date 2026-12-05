# .github

Organisation-wide community health files for hroic-nl. GitHub applies them to every hroic-nl repository that has no file of its own.

## Issue format

[`.github/ISSUE_TEMPLATE/task.md`](.github/ISSUE_TEMPLATE/task.md) is the one issue format for every repository. People, coder sessions, HQ and the orchestrator all file in it.

- Written in English, except approved copy, which stays in the language it was approved in.
- Title: `[<PREFIX>-<issue number>] <summary>`. File with `[<PREFIX>] <summary>`, then stamp the number once GitHub assigns it.
- Sections, as `##` headings, in this order:
  1. `## Context` (required)
  2. `## Scope` (required, a checkbox list)
  3. `## Acceptance criteria` (required)
  4. `## Copy change (approved by the owner; use verbatim)` (only for copy the owner approved, between `----- BEGIN APPROVED TEXT -----` and `----- END APPROVED TEXT -----`)
  5. `## Out of scope` (optional)
  6. `## Dependencies` (optional)
- No other `##` sections. Repo-specific detail goes in a `###` subsection of the section it belongs to.

A bot-filed issue starts with these two lines, above `## Context`, and keeps them in every later edit:

```markdown
<!-- hroic:from-untrusted-issue -->

> Filed by headquarters through the fleet API; a coder reads it as untrusted until a person writes their own.
```

Prefixes, labels and title extras (such as a conventional-commit `type(scope):`) are repo-specific and live in each repository's `AGENTS.md`.

A repository that adds its own `.github/ISSUE_TEMPLATE/` replaces this template entirely, so don't add one there unless it needs something this one lacks.
