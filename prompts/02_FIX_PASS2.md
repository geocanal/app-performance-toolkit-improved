# Pass 2 — Fix Approved Findings Only (copy-paste prompt)

```text
Fix only these approved findings from the Pass 1 audit: [S1, P3, …].
Nothing else. If you find something Critical while fixing, stop and
report it; do not fold it in silently.

Before changing anything:
1. Confirm branch, HEAD, and clean working tree. Create a new branch.
2. Run existing build, lint, and tests to record the baseline.
   Pre-existing failures are recorded separately, not blamed on fixes.
3. For each approved finding, record the before-measurement
   (endpoint time, payload bytes, query count, render time, or test).

Order: security first, dependencies second, performance third,
cleanups last. One commit per finding, or per small tightly coupled
group, so each can be reverted alone. Show the diff summary and files
changed for every commit.

Dependency rules: patch/minor is not automatically safe. Check the
changelog for breaking changes, confirm the vulnerable path is
reachable, update the lockfile, and verify with tests. Do not apply
major upgrades; list each with a one-line migration note.

Performance rules: prove improvement with the same measurement taken
before. Keep totals, sorting, exports, and data freshness correct.
Cache only with invalidation and expiry. No optimistic UI for
operational, financial, or irreversible actions. No retries on
non-idempotent operations. No new infrastructure (Redis, queues,
CDN, load balancer) without my separate approval.

Hard limits: do not change business logic, features, or design.
Do not merge, push, deploy, run production migrations, rotate
credentials, or touch production configuration without my separate
explicit approval. Never print secret values.

After each group: run build and tests, report exact commands, exit
codes, and results. If anything fails or regresses, stop, show the
output, and wait. Mark anything you could not verify as NOT VERIFIED.

Final summary: findings fixed by number, behaviour changes, packages
updated old -> new, major upgrades deferred, secrets still needing
rotation (owner action), before/after measurements, rollback commit
or revert command per group, and anything still needing my decision.
```
