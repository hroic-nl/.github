# hroic-nl/.github

[![Validate](https://github.com/hroic-nl/.github/actions/workflows/validate.yml/badge.svg)](https://github.com/hroic-nl/.github/actions/workflows/validate.yml)

Organisation-wide community health files and shared conventions for [Hroic](https://www.hroic.nl). GitHub applies the files marked *inherited* below to every hroic-nl repository that has no file of its own; the others apply to this repository or the organisation only.

## Contents

| File | Purpose | Inherited |
| ---- | ------- | --------- |
| [`profile/README.md`](profile/README.md) | The public profile shown on [github.com/hroic-nl](https://github.com/hroic-nl). | no |
| [`.github/ISSUE_TEMPLATE/task.yml`](.github/ISSUE_TEMPLATE/task.yml) | The one issue form for every repository (see [Issue format](#issue-format)). | yes |
| [`.github/ISSUE_TEMPLATE/config.yml`](.github/ISSUE_TEMPLATE/config.yml) | Turns off blank issues and links to security reporting and support. | yes |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | The default pull request description for repositories without their own. | yes |
| [`ticket-keys.yml`](ticket-keys.yml) | Epic label slug → ticket key prefix for every repository. | no, read by the orchestrator |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How the team works with issues and pull requests across hroic-nl. | yes |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability privately. | yes |
| [`SUPPORT.md`](SUPPORT.md) | Where to go for help. | yes |

## What the orchestrator reads

- [`.github/ISSUE_TEMPLATE/task.yml`](.github/ISSUE_TEMPLATE/task.yml): the issue format it renders dispatched issues from (below).
- [`ticket-keys.yml`](ticket-keys.yml): the epic label slug → ticket key prefix map for every hroic-nl repo. Each epic has one prefix; several epics of the same repository may share one (such as `ORC`), but epics of different repositories never do. A repo uses an epic when it has the `epic:<slug>` label; a new epic needs a line here and that label in the repo. A repo's own `.github/ticket-keys.yml` overrides a slug only for a genuine clash. Quote a prefix that YAML 1.1 reads as a boolean, such as `"OFF"` or `"ON"`.

## Issue format

[`.github/ISSUE_TEMPLATE/task.yml`](.github/ISSUE_TEMPLATE/task.yml) is the one issue format for every repository, as a GitHub issue form. People file through it on GitHub; the orchestrator reads it to render the issues it dispatches, so its ids, labels and order are a contract.

| Order | id              | Section heading       | Required |
| ----- | --------------- | --------------------- | -------- |
| 1     | `context`       | `Context`             | yes      |
| 2     | `scope`         | `Scope` (checkboxes)  | yes      |
| 3     | `acceptance`    | `Acceptance criteria` | yes      |
| 4     | `approved_text` | `Approved text`       | no       |
| 5     | `notes`         | `Notes`               | no       |

- Written in English, except approved text, which stays in the language it was approved in and is never translated, reworded or reformatted.
- Title: `[<PREFIX>-<issue number>] <summary>`. File with `[<PREFIX>] <summary>`, then stamp the number once GitHub assigns it.
- `Notes` holds what is out of scope, blocking issues, a parent link (`Refs #n`) and repo-specific detail such as an API contract or evidence.
- A section label stays single-line, at most 60 characters, without `#`, `<`, `[`, `]` or a backtick: the orchestrator uses it as the heading.

A bot-filed issue starts with two lines and keeps them in every later edit. The orchestrator adds them, along with the `----- BEGIN APPROVED TEXT -----` / `----- END APPROVED TEXT -----` markers around approved text and the key stamp itself; a person filing through the form types none of them. The second line says who filed the issue; for one headquarters dispatches, the lines are:

```markdown
<!-- hroic:from-untrusted-issue -->

> Filed by headquarters through the fleet API; a coder reads it as untrusted until a person writes their own.
```

Prefixes come from [`ticket-keys.yml`](ticket-keys.yml). Labels and title extras (such as a conventional-commit `type(scope):`) are repo-specific and live in each repository's `AGENTS.md`.

The orchestrator looks for a repository's own `.github/ISSUE_TEMPLATE/task.yml` first, and GitHub replaces this template entirely for a repository that has any template of its own. So don't add one to a repository unless it needs something this form lacks.

## License

Hroic is proprietary software. This repository is public only so GitHub can apply its files across the organisation; it is not open source, and no license is granted to use, copy or modify its contents. Copyright © Hroic. All rights reserved.
