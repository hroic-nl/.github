# Contributing

Hroic is proprietary software. The hroic-nl repositories are developed by the Hroic team and the people and agents working on its behalf; we do not accept issues or pull requests from outside the organisation. If you found a security issue, follow the [security policy](SECURITY.md) instead.

These conventions apply to every hroic-nl repository. A repository's own `AGENTS.md` adds what is specific to it, such as its labels, epics and checks, and wins where the two differ.

## Issues

- File every issue with the **Task** form ([`.github/ISSUE_TEMPLATE/task.yml`](.github/ISSUE_TEMPLATE/task.yml)). The [README](README.md#issue-format) describes its sections.
- Write in English, except approved text, which stays exactly as approved.
- Give the issue an `epic:<slug>` label and title it `[<PREFIX>] <summary>`, taking the prefix from [`ticket-keys.yml`](ticket-keys.yml). Once GitHub assigns the number, stamp it into the key: `[CNT-109] <summary>`.
- Keep each issue small enough for one pull request. Split larger work into several issues and link them with `Refs #n`.

## Pull requests

- Fill in the [pull request template](.github/pull_request_template.md), or the repository's own if it has one.
- Branch from `main`; never push to it directly.
- Keep a pull request to the scope of its issue. Unrelated changes go in their own issue and pull request.
- Link the issue with a closing keyword (`Closes #n`). If the pull request does not deliver every acceptance criterion, use `Refs #n` instead and file a follow-up issue for the rest.
- Make sure CI passes and the repository's own checks, listed in its `AGENTS.md`, are green.
- Never commit secrets, credentials or personal data, including in test fixtures.

## Changing this repository

The files here apply to every hroic-nl repository and our internal tooling reads the Task form and `ticket-keys.yml`, so treat them as a contract:

- Keep the Task form's ids, order and labels stable; changing them changes how issues are rendered. Update the [README](README.md#issue-format) in the same pull request.
- A section label stays single-line, at most 60 characters, without `#`, `<`, `[`, `]` or a backtick, because it is used as a heading.
- Adding an epic means adding a line to [`ticket-keys.yml`](ticket-keys.yml) and creating the `epic:<slug>` label in the repository that uses it.
- CI validates every YAML file; run `yamllint .` locally before you push.
