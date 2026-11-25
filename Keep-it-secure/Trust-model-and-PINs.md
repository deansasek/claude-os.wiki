# Trust model and PINs

Set a PIN and review who can open and unlock ClaudeOS.

This page covers the trust model, the two PINs and the action log. The full guide is in [docs/SECURITY.md](https://github.com/deansasek/claude-os/blob/main/docs/SECURITY.md).

## Before you begin

- The PC hub runs on your PC. See [Set up the PC hub](Get-started/Set-up-the-PC-hub).
- You know which networks your PC and tablet use.
- You can open Settings, then Security, on the tablet or in the web UI.

> [!WARNING]
> ClaudeOS serves plain HTTP with no sign-in. Never expose the hub to the internet, and never forward its port on your router.

## The trust model

- The hub trusts your home network. Anyone on that network who can reach the PC can open the page.
- The page can read and answer your Claude Code sessions. Claude Code acts on your PC with your account.
- Run the hub only on a network you trust. Guest Wi-Fi, a shared house and an office network do not count.

A web page from another site cannot reach the hub. The hub refuses cross-site requests with a 403 response. It also accepts only JSON on POST routes.

## Step 1: Set the ClaudeOS PIN

1. Open Settings, then Security.
2. Set the ClaudeOS PIN. Use 4 to 6 digits.
3. Set the PIN before you let anyone else open the page.

The tablet asks for the PIN when it wakes. The hub stores only a salted PBKDF2 hash in `claudeos-pin.json`. Five wrong tries give a 30-second wait.

## Step 2: Know the reply lock

Once a ClaudeOS PIN is set, it also guards replies and approvals in the Claude app. An unlock lasts 10 minutes past the last action. With no PIN set, anyone at the screen can reply and approve.

## Step 3: Clear a forgotten PIN

Delete `claudeos-pin.json` on the PC. Then set a new PIN in Settings, then Security.

## Step 4: Check the action log

Every reply and approval from the page goes to `logs/hub-actions.log`. Read this file to see what was sent or approved.

## Next steps

- [Files to keep private](Keep-it-secure/Files-to-keep-private): Keep secrets and PIN hashes out of git.
- [Signing key rotation](Keep-it-secure/Signing-key-rotation): Rotate the APK signing key.
- [Set up the PC hub](Get-started/Set-up-the-PC-hub): Set up the hub that enforces these rules.

Source of truth: `docs/SECURITY.md`
