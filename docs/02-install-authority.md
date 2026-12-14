# Install authority

## Decided
- The fleet tablets are provisioned with device owner powers, so updates can install silently (D-003). Device owner status persists across reboots, unlike Shizuku's adb mode.

## Constraints (UNVERIFIED on the user's Android 10 build)
- Setting a device owner needs a tablet with no accounts and no secondary users (`dpm set-device-owner` over adb).
- A device can have only one device owner.
- Removing it takes the owner app itself or a factory reset, so test on a spare tablet, never the dev tablet.

## Proposal: who holds device owner (waiting for the user)
Option A (recommended): s7upd itself is the device owner, the standard Android Enterprise pattern in which the fleet manager is the device policy controller. One trust root, matching the signed-allowlist model. As owner it can also allow InExact into lock task (kiosk) mode (`setLockTaskPackages`) and hand narrow powers to other apps through delegated scopes (Android 8+), without sharing full owner rights.

Option B: Dhizuku holds device owner and shares it with s7upd and other apps through its API. Useful when several tools each want owner powers (for example on a non-fleet tablet). Costs: a third-party intermediary in the trust path that can pass full owner rights to any app it approves, which cuts against the no-single-point-of-failure model.

## Proposal: silent updates for softfog core apps
softfog core's updater gets an installer backend, chosen at run time:
1. s7upd present: hand the APK to s7upd, which checks it against the signed allowlist and installs it silently.
2. Dhizuku present (non-fleet devices): install through Dhizuku (UNVERIFIED: silent install through the Dhizuku API).
3. Otherwise: the system installer, with its confirmation prompt.
Update checks run as periodic WorkManager work, which survives reboots.
