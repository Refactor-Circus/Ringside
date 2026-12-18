# Carry composer.local.overrides.json into job worktrees

Suite packages now regenerate their gitignored `composer.local.json` with
`bin/composer-local.php`, which links each sibling checkout as a local git
repository, and set their job worktrees up with `composer local:update`. Which
checkout a sibling links (a job worktree of an unreleased change, say) comes
from the package's gitignored `composer.local.overrides.json`.

A job worktree is a fresh checkout, so it has no overrides file: its
`composer local:update` would link the siblings' main checkouts, not the ones
the package links.

## Change

- `Worktree::setup()` copies the package root's `composer.local.overrides.json`
  into the worktree before any setup, `auto` or a command, when the worktree
  has none. A worktree's own file is left alone.
- README: the `setup` paragraph says so.

## Test

- `WorktreeTest`: the file is copied for `auto` and for a command, and a
  worktree's own copy is kept.
