# Files to keep private

Keep the listed files out of git and away from other people.

This page lists the files that hold tokens, PIN hashes, keys or your own data. The full guide is in [docs/SECURITY.md](https://github.com/deansasek/claude-os/blob/main/docs/SECURITY.md).

## Before you begin

- You know the project folder, the one with `package.json`.
- You can run `git status` in that folder.

> [!WARNING]
> These files hold tokens, PIN hashes and your own data. Never commit them or share them.

## The files

These files are in `.gitignore`:

- `config.json`
- `claudeos-pin.json`
- `.hub-pin`
- `.ha-config.json`
- `.calendar-config.json`
- `profile.json` and `profile-photo.jpg`
- `instructions.txt`
- `hub-sessions.json`
- `meter-config.json`, which holds your weather location
- `.lists.json`
- `.routines.json`
- `.ha-layout.json`
- `.launcher-layout.json`
- `plugins-state.json`
- `claude-state.json`
- `photos/` and `logs/`
- Any keystore

## Step 1: Check git ignores the files

Run `git status` in the project folder. None of the files above should appear in the list of changes.

## Step 2: Keep keystores outside the repository

Keep a backup copy of each keystore outside the repository. Keystores are not in git.

## Step 3: Do not share the files

Do not send these files to anyone, and do not paste their contents into a chat or a ticket.

The hub never serves these files. It serves only `public/` and the browser code under `src/`.

## Next steps

- [Trust model and PINs](Keep-it-secure/Trust-model-and-PINs): Review who can unlock the hub.
- [Signing key rotation](Keep-it-secure/Signing-key-rotation): Keep the APK signing keystores safe.
- [Set up the PC hub](Get-started/Set-up-the-PC-hub): Set up the hub that holds the local files.

Source of truth: `docs/SECURITY.md`
