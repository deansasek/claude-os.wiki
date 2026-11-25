# Set up the PC hub

Install, configure and start the hub on your PC, then set a PIN.

This page covers the tools to install, the setup questions, how to start the hub and the PIN you set in Settings. The full guide is in [docs/SETUP.md](https://github.com/deansasek/claude-os/blob/main/docs/SETUP.md).

## Before you begin

- A PC on your home network that stays on.
- Node.js 22.18 or newer, from nodejs.org.
- The Claude Code CLI, signed in to your Claude account.

> [!WARNING]
> Anyone on your home network can open the page until you set a PIN. Set the PIN in Settings, then Security, before you start the hub for others to use.

## Step 1: Install the tools

1. Install Node.js 22.18 or newer from nodejs.org.
2. Install the Claude Code CLI. Run `claude` once and follow the prompts to sign in.

## Step 2: Install the hub

Open a terminal in the project folder, the one with `package.json`. Run:

```
npm install
npm run setup
```

`npm run setup` asks for three values and writes `config.json`:

- **Address**: this PC's address on your home network, such as `192.168.1.20`. `0.0.0.0` listens on every address.
- **Port**: 8000 unless another program uses it.
- **Cast device**: optional. The address of a Nest Hub or Chromecast. Needs `catt` on your PATH.

Setup never replaces an existing `config.json` without asking. You can also copy `config.example.json` to `config.json` and edit it.

## Step 3: Start the hub

Run:

```
npm start
```

The hub prints the address it serves. Open `http://<your PC's address>:8000` in a browser on your home network.

On Windows, `host/ClaudeHubHost.exe` runs the hub from the tray and restarts it if it stops. The tray app works on Windows only. macOS and Linux run the hub with `npm start`.

## Step 4: Set a PIN

1. Open Settings, then Security.
2. Set the ClaudeOS PIN. Use 4 to 6 digits.

See [Trust model and PINs](Keep-it-secure/Trust-model-and-PINs) for what the PIN guards.

## Config

The keys in `config.json`:

| Key | Default | Meaning |
|---|---|---|
| `host` | `0.0.0.0` | Address to listen on. |
| `port` | `8000` | Port to listen on. |
| `cast` | none | Nest Hub or Chromecast address to keep the page cast to. |
| `cattPath` | `catt` | The `catt` command used for casting. |
| `theme` | `time` | Theme of the cast page. |
| `projectsDir` | `~/.claude/projects` | Where Claude Code keeps its session logs. |
| `ownerName` | empty | Your name. Not used yet. |

Command-line arguments win over `config.json`: `--host`, `--port`, `--cast`, `--catt`, `--theme` and `--projects`. An empty or missing key takes the default.

## Next steps

- [Set up the tablet](Get-started/Set-up-the-tablet): Build and install the tablet app once the hub runs.
- [Cast to a Nest Hub or Chromecast](Get-started/Cast-to-a-Nest-Hub-or-Chromecast): Add a cast device to the hub.
- [Trust model and PINs](Keep-it-secure/Trust-model-and-PINs): Learn who can open and unlock the hub.
- [Troubleshooting](Reference-and-help/Troubleshooting): Fix hub start-up problems.

Source of truth: `docs/SETUP.md`
