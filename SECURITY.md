# Security Policy

This repository distributes the compiled IMO app and its documents. The source
code lives in a private repository; nothing here is source.

## Reporting a vulnerability

Please do not open a public issue for a security problem.

Use GitHub's private reporting: **Security** tab -> **Report a vulnerability**.
Include the app version, the Android version, what you observed and how to
reproduce it.

This is a personal project maintained by one person, so expect a first reply
within about a week.

## Supported versions

Only the newest published release is supported. Older APKs are not patched;
update instead.

## What is in this repository

- `README.md`, `USER-GUIDE.md`, `PRIVACY.md`, `TERMS.md` and `LICENSE` only.
- No source code, no keys, no build files. Nothing here can leak a credential
  because nothing here is code.
- A published APK can still be modified and repackaged by someone else. Install
  only from this repository's releases, and check the version before installing.

## Account security

Two-factor authentication must stay on for the GitHub account that publishes
these releases: whoever controls it controls what users install.

## Scope

- The published APK: unexpected permissions, unexpected network traffic, data
  leaving the device that `PRIVACY.md` does not describe.
- The accuracy of `PRIVACY.md`, `TERMS.md` and `USER-GUIDE.md` against the app's
  actual behaviour.
