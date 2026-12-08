# BontaFlowStack

@AGENTS.md

## Working here

- Some checks run only in CI (Windows host tests in the `core` job on `windows-latest`); say which
  checks were left to CI.

## Authority

External actions need the owner's explicit approval, one action at a time; the global rules
(`~/.claude/CLAUDE.md`) own the detail. Here that includes publishing to npm and creating a release or
tag. Push, pull request and merge of prose changes follow the home repo's "Standing approval".
A passing local check is not a release approval.
