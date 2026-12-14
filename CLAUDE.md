# s7upd — project instructions

## Global rules
The user's global workflow is canonical in koedx/dotfiles `docs/workflow/` and applies here. Claude's memory holds a condensed copy: `/preferences.md`, plus `/rules/apps.md` before app work. If that memory isn't visible in this session, read `docs/workflow/` from the dotfiles repo before starting. This file holds only s7upd's own rules; never restate global ones here.
- Candidates for the global rules or reference files (a new preference, glossary, wordlist or proper-name entry): when the user agrees, attach koedx/dotfiles and commit one fragment, `docs/inbox/s7upd-<UTC timestamp>.md`, to `main` (format in `docs/inbox/README.md`), editing nothing else.

## s7upd
- Purpose: InExact's companion: an updater and customer fleet manager specific to the Keefe Score 7T. Revived 2026-12-13 as its own project (a merge with softfog may come later, not now).
- What sets it apart: a resilient package manager model with no single point of failure: a cryptographically enforced allowlist of packages, with updates that can arrive online or out of band (censorship-resistant transport). Updating code from softfog core may be adapted; the trust and transport model is s7upd's own.
- Spec: `docs/` (read `docs/index.md`, then `docs/status.md`, each session). Follows all the user's app patterns (`/rules/apps.md`): version HUD, update channels, changelog, softfog core as a submodule.
- APKs build in GitHub Actions only (no Gradle toolchain on the tablet). Signing keys are managed in OpenKeychain; never commit keys or passwords.
- Roadmap items recorded so far: a clock sanity check (the tablets can reset to ~2024 when the battery runs flat), light/dark theme following the system, and a small marketplace for gated helper APKs or modules.
- Application id and package: `app.softfog.s7upd` (D-002). Never change it without asking the user.
- Device owner work is tested on a spare tablet, never the dev tablet (removal needs the owner app or a factory reset).
