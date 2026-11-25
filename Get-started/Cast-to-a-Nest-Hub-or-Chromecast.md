# Cast to a Nest Hub or Chromecast

Send the ClaudeOS page to a Nest Hub or Chromecast.

This page covers the optional cast device setting, the `catt` requirement and how the hub keeps the page on the device. The full guide is in [docs/SETUP.md](https://github.com/deansasek/claude-os/blob/main/docs/SETUP.md).

## Before you begin

- The PC hub is set up. See [Set up the PC hub](Get-started/Set-up-the-PC-hub).
- You know the address of the Nest Hub or Chromecast on your home network.
- `catt` is installed and on your PATH. `catt` is a command-line caster. See [catt on GitHub](https://github.com/skorokithakis/catt).

> [!WARNING]
> Anyone on your home network can open the page, and the page shows your Claude sessions. Cast only to a screen in a room you trust.

## Step 1: Install catt

1. Install `catt` from the link above.
2. Check that `catt` runs from a terminal. If it does not, set `cattPath` in `config.json` to the full path of the command.

## Step 2: Set the cast address

Choose one:

- Run `npm run setup` and enter the device address when it asks for the cast device.
- Set `cast` in `config.json` to the device address.
- Pass `--cast <address>` when you start the hub. A command-line argument wins over `config.json`.

The `theme` key sets the theme of the cast page. The default is `time`.

## Step 3: Start the hub

Run:

```
npm start
```

The hub keeps the page cast to the device.

## Next steps

- [Set up the PC hub](Get-started/Set-up-the-PC-hub): Set up the hub that sends the cast.
- [Trust model and PINs](Keep-it-secure/Trust-model-and-PINs): Learn who can open the page.
- [Troubleshooting](Reference-and-help/Troubleshooting): Fix cast problems.

Source of truth: `docs/SETUP.md`
