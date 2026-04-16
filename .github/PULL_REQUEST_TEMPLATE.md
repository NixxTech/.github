## What Changed

<!-- One paragraph. Describe the change at a high level. What does this PR do? -->


## Why

<!-- This is the most important section. Explain the motivation behind this change.
     What problem were you solving? What decision did you make and why?
     A developer reading this PR six months from now needs to understand
     your reasoning — not just your code. -->


## Implementation Notes

<!-- Explain non-obvious implementation choices, tradeoffs, and anything
     a reviewer needs to know to evaluate the approach.

     Examples:
     - "I chose approach X over Y because Y would require..."
     - "This touches the dedup logic — see dedup.py lines 45-62 for context."
     - "The batch size of 100 is a Pinecone API limit, not arbitrary." -->


## How to Test

<!-- Step-by-step instructions for verifying this change works correctly.
     Be specific enough that someone unfamiliar with this area can follow them. -->

1.
2.
3.

**Expected result:**

## Screenshots / Output

<!-- For UI changes: before/after screenshots.
     For CLI/API changes: paste relevant terminal output.
     For backend changes: relevant log output or test results. -->

```
paste output here if applicable
```

## Linked Issues

<!-- Every PR must close or reference at least one issue.
     Use "Closes #N" to auto-close on merge. -->

Closes #

## Checklist

<!-- Complete every item before requesting review.
     Do not open the PR until all boxes can be checked. -->

- [ ] I have read the [NixxTech Engineering Standards](https://github.com/NixxTech/shared-configs/blob/main/standards/CONTRIBUTING.md)
- [ ] The commit message(s) follow the Conventional Commits format with a detailed body
- [ ] Every new function/method has a docstring explaining what it does, its arguments, and return value
- [ ] Complex logic has inline comments explaining *why*, not just *what*
- [ ] New features have corresponding tests in `tests/`
- [ ] Bug fixes have a regression test that would have caught the bug
- [ ] All tests pass locally
- [ ] Linting passes (`ruff check src/` or equivalent)
- [ ] Type checking passes (`mypy src/` or equivalent)
- [ ] No commented-out code left in the diff
- [ ] No `TODO` or `FIXME` comments without a linked issue number
- [ ] The PR is focused on one thing — unrelated changes have their own PRs
- [ ] I have self-reviewed my own diff before requesting review

## Breaking Changes

<!-- Does this PR change any public API, CLI interface, config format, or
     database schema in a non-backward-compatible way?
     If yes, describe the change and the migration path. -->

- [ ] No breaking changes
- [ ] Yes — describe below:

<!-- breaking change description -->
