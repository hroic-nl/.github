# hroic-nl/.github

[![Validate](https://github.com/hroic-nl/.github/actions/workflows/validate.yml/badge.svg)](https://github.com/hroic-nl/.github/actions/workflows/validate.yml)

Organisation-wide community health files and shared conventions for [Hroic](https://www.hroic.nl). GitHub applies the files marked *inherited* below to every hroic-nl repository that has no file of its own; the others apply to this repository or the organisation only.

Looking to report a security issue? See [SECURITY.md](SECURITY.md).

## Contents

| File | Purpose | Inherited |
| ---- | ------- | --------- |
| [`profile/README.md`](profile/README.md) | The public profile shown on [github.com/hroic-nl](https://github.com/hroic-nl). | no |
| [`.github/ISSUE_TEMPLATE/task.yml`](.github/ISSUE_TEMPLATE/task.yml) | The one issue form for every repository (see [Issue format](#issue-format)). | yes |
| [`.github/ISSUE_TEMPLATE/config.yml`](.github/ISSUE_TEMPLATE/config.yml) | Turns off blank issues and links to security reporting and support. | yes |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | The default pull request description for repositories without their own. | yes |
| [`ticket-keys.yml`](ticket-keys.yml) | Epic label slug → ticket key prefix for every repository (see [Ticket keys](#ticket-keys)). | no |
| [`.github/CODEOWNERS`](.github/CODEOWNERS) | Requests the maintainers' review on changes to `ticket-keys.yml` and the issue form. | no |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How the team works with issues and pull requests across hroic-nl. | yes |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability privately. | yes |
| [`SUPPORT.md`](SUPPORT.md) | Where to go for help. | yes |

## Issue format

[`.github/ISSUE_TEMPLATE/task.yml`](.github/ISSUE_TEMPLATE/task.yml) is the one issue format for every repository, as a GitHub issue form.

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
- Labels and title extras (such as a conventional-commit `type(scope):`) are repo-specific and live in each repository's `AGENTS.md`.

GitHub replaces this form entirely for a repository that has any issue template of its own, so don't add one unless the repository needs something this form lacks.

## Ticket keys

[`ticket-keys.yml`](ticket-keys.yml) maps each `epic:<slug>` label to the prefix of its ticket keys, for every hroic-nl repository.

- Each epic has one prefix. Several epics of the same repository may share one (such as `ORC`), but epics of different repositories never do.
- A repository uses an epic when it has the `epic:<slug>` label. A new epic needs a line here and that label in the repository.
- A repository's own `.github/ticket-keys.yml` overrides a slug only for a genuine clash.
- Quote a prefix that YAML 1.1 reads as a boolean, such as `"OFF"` or `"ON"`.

## License

Hroic is proprietary software. This repository is public only so GitHub can apply its files across the organisation; it is not open source, and no license is granted to use, copy or modify its contents. Copyright © Hroic. All rights reserved.
