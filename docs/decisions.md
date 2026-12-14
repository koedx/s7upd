# Decisions

Append-only. One entry per decision: what, why, supersedes.

## D-001 · 2026-12-14
What: s7upd is revived as its own project: InExact's companion updater and customer fleet manager for the Keefe Score 7T, set apart by a crypto-enforced package allowlist with online or out-of-band (censorship-resistant) updates and no single point of failure. It follows the user's global app patterns. softfog core's updating code may be adapted; a merge with softfog may come later.
Why: User decision (2026-12-13T15:55Z, chat): "lets revive s7upd, it is meant as a companion to the inexact project".
Supersedes: the 2026-09 skeleton's open status.

## D-002 · 2026-12-14
What: Application id and namespace `app.softfog.s7upd` (was `com.softfog.s7upd`), matching the user's newer apps.
Why: User decision (2026-12-14T07:19Z): "move to app...". Nothing was installed with the old id.
Supersedes: `com.softfog.s7upd`.

## D-003 · 2026-12-14
What: Fleet tablets are provisioned with device owner powers so s7upd's updates install silently.
Why: User decision (2026-12-14T07:19Z), answering whether they would provision device owner: "yes". Which app holds device owner (s7upd or Dhizuku) is still open (status.md).
Supersedes: nothing.
