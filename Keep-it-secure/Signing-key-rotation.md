# Signing key rotation

Check the three signing files before you build an APK update.

This page covers the signing key lineage, the passwords the build reads and the planned release signing. The full guide is in [docs/SETUP.md](https://github.com/deansasek/claude-os/blob/main/docs/SETUP.md).

## Before you begin

- The tablet app is installed from an earlier build.
- You can set environment variables on the PC.
- You have a backup copy of both keystores outside the repository.

> [!WARNING]
> If you lose `android/hub-new.keystore`, Android refuses every later update. Keep a backup copy of both keystores outside the repository.

## How the key works

The app's signing key was rotated with an APK Signature Scheme v3 lineage. The lineage proves that the original key hands over to the new key. Android 13 and later accept the update without a factory reset.

The build uses three files in `android/`:

- `android/hub.keystore`: the original key. The installed app was first signed with this key.
- `android/hub-new.keystore`: the new key. The build signs with this key as the current signer.
- `android/hub.lineage`: the lineage. It holds public certificates only and is in git.

The keystores are not in git.

## Step 1: Check the three files

Confirm that these files exist in `android/`:

- `hub.keystore`
- `hub-new.keystore`
- `hub.lineage`

The build stops with a message if a file is missing.

## Step 2: Set the two passwords

Set these environment variables on the PC before you build:

- `CLAUDEOS_KEYSTORE_PASS`: the password of `android/hub.keystore`.
- `CLAUDEOS_KEYSTORE_PASS_NEW`: the password of `android/hub-new.keystore`.

Do not write either password in any file. The build stops with a message if a variable is missing.

## Step 3: Build the update

Run:

```
node android/build.ts
```

The build signs the APK with the new key as the current signer.

## Step 4: Do not make the lineage again

The lineage was made once with `apksigner rotate`. You do not need to make it again.

## Planned: release signing from repo secrets

Release signing is planned to read the keystores from repo secrets. No release workflow does this yet. See [issue #441](https://github.com/deansasek/claude-os/issues/441).

## Next steps

- [Set up the tablet](Get-started/Set-up-the-tablet): Build and install the tablet app.
- [Trust model and PINs](Keep-it-secure/Trust-model-and-PINs): Review the trust model first.
- [Release and APK updates](Build-and-change-ClaudeOS/Release-and-APK-updates): Build and ship the signed APK.

Source of truth: `docs/SETUP.md`
