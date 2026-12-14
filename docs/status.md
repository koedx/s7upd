# Status

Updated 2026-12-14T07:20Z.

## Answered
- 2026-12-13: revive s7upd as InExact's companion (D-001).
- 2026-12-14: application id `app.softfog.s7upd` (D-002); device owner provisioning: yes (D-003).

## Open questions (waiting for the user)
1. Who holds device owner: s7upd itself (recommended) or Dhizuku (`02-install-authority.md`).
2. Silent updates for softfog core apps through an installer backend (s7upd, Dhizuku, then the system installer): adopt? Needs a matching change in koedx/softfog.
3. Trust model: adopt TUF (or Uptane's per-device director) as the basis (`01-purpose.md`)?
4. Import the earlier out-of-band and censorship-resistance roadmap from the claude.ai Project "s7 updater".

## UNVERIFIED
- Setting device owner over adb on the user's Android 10 build (needs no accounts, no secondary users).
- Silent install through the Dhizuku API on Android 10.
- s7upd updating itself silently as device owner on Android 10.

## Next steps
1. Import the roadmap (question 4) and settle questions 1 and 3 (Opus: security architecture).
2. Bring the app up to the global app patterns: version HUD (`APP_VERSION`, `REVISION_DATE`), Stable and Dev channels, `CHANGELOG.md`, licence holder "SoftFog Studios", softfog core as a submodule, CI on push for dev builds (Sonnet: scaffolding).
3. Test device-owner provisioning on a spare tablet, never the dev tablet.
4. Local clone at `~/dev/s7upd/repo/` (global directory layout).
