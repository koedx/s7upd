# s7upd — project instructions

## Global rules
The user's global workflow is canonical in koedx/dotfiles `docs/workflow/` and applies here. Claude's memory holds a condensed copy: `/preferences.md`, plus `/rules/apps.md` before app work. If that memory isn't visible in this session, read `docs/workflow/` from the dotfiles repo before starting. This file holds only s7upd's own rules; never restate global ones here.
- Candidates for the global rules or reference files (a new preference, glossary, wordlist or proper-name entry): when the user agrees, attach koedx/dotfiles and commit one fragment, `docs/inbox/s7upd-<UTC timestamp>.md`, to `main` (format in `docs/inbox/README.md`), editing nothing else.

## s7upd
- An app updater for the Keefe Score 7T tablets (Jetpack Compose). APKs build in GitHub Actions only (no Gradle toolchain on the tablet).
- Application id: `com.softfog.s7upd`. Never change it without asking the user.
- Signing keys are managed in OpenKeychain; never commit keys or passwords.
- Roadmap items recorded so far: a clock sanity check (the tablets can reset to ~2024 when the battery runs flat), light/dark theme following the system, and a small marketplace for gated helper APKs or modules.
- REVIEW: last pushed 2026-09-23. The in-app updater now lives in softfog core (koedx/softfog), and newer apps use the `app.softfog.*` namespace. Ask the user whether s7upd is revived, merged or archived before building on it.
