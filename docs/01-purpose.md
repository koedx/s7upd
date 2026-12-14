# Purpose

s7upd is InExact's companion: an updater and customer fleet manager specific to the Keefe Score 7T tablets (Android 10, armeabi-v7a).

## What sets it apart
- A package manager with no single point of failure: the tablet installs only packages on a cryptographically enforced allowlist, signed by the user's keys.
- Updates can arrive online or out of band (a censorship-resistant, transport-agnostic design: the security must not depend on the route an update takes).
- Updating code from softfog core (koedx/softfog) may be adapted; the trust and transport model is s7upd's own. s7upd stays its own project for now; a merge with softfog may come later.

## Candidate model (proposal, not yet decided)
The established pattern for this is TUF (The Update Framework): signed metadata split into roles (root, targets, snapshot, timestamp), a threshold of keys per role so no single stolen key is enough, protection against rollback and frozen updates, and mirrors treated as untrusted so any transport works. Uptane, TUF adapted for vehicle fleets, adds a per-device "director", the closest model to a customer fleet manager. F-Droid's Nearby swap is an Android precedent for tablet-to-tablet transfer. See `status.md`, open questions.

## Roadmap items recorded so far
- A clock sanity check: the tablets can reset to about 2024 when the battery runs flat (no backup clock battery suspected). Relevant to update freshness checks, which depend on the time.
- Light and dark theme following the system setting.
- A small marketplace for gated helper APKs or modules (for example xcoder).
- The user's earlier roadmap on out-of-band and censorship-resistant updating is not in this repo yet (it may be in the claude.ai Project "s7 updater"); import it before designing the trust model.
