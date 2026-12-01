# gated-change 1.0.3

A patch release. Two fixes; nothing to do for an installed kit unless you write one ledger from several kit copies.

## Fixed

- **The ledger write lock held up on Ubuntu 26.04.** Its default `mkdir` is the Rust uutils one, which under a race can report success for a directory that already exists. Two parallel `ledger.sh add` calls could both hold the lock and chain to the same predecessor, which `verify` reports as "record N links to record N-2" (R-044). A writer now needs the lock directory and an exclusively created `<ledger>.lock/owner` file. In a stress run on Ubuntu 26.04 (6 writers, 400 rounds, 10 busy CPUs) the old lock broke 23 times and the new one 0.
- **The lock is safer around symlinks and crashes.** A symlink at the lock path is never followed. The lock directory hides itself from git, so a crashed writer's leftover cannot be committed. When the lock cannot be taken, the refusal prints the one remedy that fits the path, and the printed directory remedy re-checks the path when you paste it. `reconcile.sh` does not count a crashed writer's untracked `owner` file as a change.
- **The plugin's compliance skill gives a verdict again** (R-039). It runs `ledger.sh compliance --change <name> --tier <T0-T4> --round <N>`, which the kit accepts.

## Action required

None for an installed kit. Kit copies older than this release still take the lock with a bare `mkdir`: do not write one ledger from an old and a new copy at once. The plugin's install and update skills now clone the tag `v1.0.3`.

## Known edges

Listed in `project/risks.md` as R-049 (rare lock edges: two waiters breaking one stale lock at the same instant, a writer that outlives the two-minute stale age) and R-050 (`ledger.sh add` follows a symlinked `ledger.jsonl`; to be fixed in its own change).

Security review: `security-reports/2026-12-01-ledger-lock-claim.md`.
