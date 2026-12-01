---
name: conventional-commits
description: Write or review commit messages using Conventional Commits 1.0.0 when preparing, amending, or evaluating a commit.
---

# Conventional Commits

Inspect the actual changes before choosing a message. Follow the [Conventional Commits 1.0.0 specification](https://www.conventionalcommits.org/en/v1.0.0/).

Use this structure:

```text
<type>[optional scope][!]: <short description>

[optional body]

[optional footer(s)]
```

- Use `feat` for a new feature and `fix` for a bug fix. Choose another accurate type, such as `docs`, `refactor`, `test`, `build`, `ci`, or `chore`, for other changes. Other types have no implicit version effect.
- Add a scope only when it identifies a useful part of the codebase. The scope is a noun in parentheses.
- Put `!` immediately before the colon for a breaking change, or add a `BREAKING CHANGE: <description>` footer. A breaking change can use any type.
- Keep the description short and specific to the change. Separate an optional body from the description with a blank line; use the body for context that the subject cannot convey.
- If a change spans distinct types, prefer separate commits when practical. Do not claim a feature, fix, or breaking change that the diff does not support.
