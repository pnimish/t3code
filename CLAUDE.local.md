# Fork notes

- `main` merges official `pingdotgg/t3code` main and tracks `mine/main` (the pnimish fork).
- `scripts/t3code-update.sh [--force]` builds and installs the clean checked-out commit.
  Run with `--sync` on `main` to merge official upstream, confirm before building, and offer to push
  to `mine` after installation.
