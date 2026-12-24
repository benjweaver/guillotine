---
name: verify
description: Build Guillotine, run its fake-hardware tests, and list the checks that need real hardware. Use before committing a code change, and when asked to verify a change to this project.
---

# Verify Guillotine

"Verified" means the builds have no warnings, the fake guard and helper tests pass, the
app tests pass somewhere it is safe to launch the app, and anything touching the panel,
keyboard backlight, sleep, or power has been confirmed on a real MacBook.

## Build and test

Run from the repository root, one `xcodebuild` at a time. The `.xcodeproj` is committed.
After changing `project.yml` or adding or removing a file, run `xcodegen generate` and
commit the project with the change.

1. `xcodebuild -project Guillotine.xcodeproj -scheme Guillotine -configuration Release -derivedDataPath build CODE_SIGN_IDENTITY=- ARCHS='arm64 x86_64' ONLY_ACTIVE_ARCH=NO build`
   Proves both architectures compile with warnings as errors, signed ad hoc.
2. `xcodebuild -project Guillotine.xcodeproj -scheme Guillotine -destination 'platform=macOS' -derivedDataPath build CODE_SIGN_IDENTITY=- build-for-testing`
   Proves the app tests compile, and builds the Debug tools for the next two steps.
3. `python3 scripts/test-guard.py build/Build/Products/Debug/GuillotineGuard`
   Proves the guard's ownership, lease, recovery, battery, thermal, mute, and display
   event logic against fake hardware. Takes about two minutes.
4. `python3 scripts/test-lid-helper.py build/Build/Products/Debug/GuillotineLidHelper`
   Proves the helper restores power settings on disconnect, expiry, and crash, using
   files in place of system settings.
5. Only in a clean macOS VM, or on a Mac where Guillotine is neither installed nor
   running: the command in step 2 with `test` in place of `build-for-testing`.
   The tests are hosted in the app, so this launches it. At launch it adds a menu bar
   item, registers the restore shortcut, and runs session recovery against the real
   journal in the user's Application Support folder.

## Checks that need a real run

Run the interface checks in a clean macOS VM rather than on the developer's own desktop
when the machine has one.

- Menu dismissal, the settings window, and the headless guide.
- VoiceOver and keyboard navigation alone in the menu and settings, in light and dark,
  with text contrast of at least 4.5:1.

A VM cannot certify a panel, backlight, or lid. For those, follow the manual acceptance
checklist in `docs/TESTING.md` on a real MacBook, with the owner's agreement, since it
turns the screen off. Know the restore shortcut (Control-Option-Command-Space) first.
Never heat or drain a machine to test a cutoff.

The privileged helper only accepts matching trusted signatures, so ad hoc builds can't
exercise real XPC. Don't run `scripts/release.sh` to verify a change: it publishes.

## Report

Say which commands ran and whether each passed, the test counts for each suite, whether
there were warnings, whether step 5 ran and where, which hardware checks a person
confirmed, and which were not run. Fake tests are not evidence that a panel went dark.
