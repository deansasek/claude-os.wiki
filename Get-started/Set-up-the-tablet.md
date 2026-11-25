# Set up the tablet

Build the tablet app on your PC and install it on the tablet.

This page covers the build tools, the host address the build needs, the signing keystore and the install command. The full guide is in [docs/SETUP.md](https://github.com/deansasek/claude-os/blob/main/docs/SETUP.md).

## Before you begin

- The PC hub is set up and runs. See [Set up the PC hub](Get-started/Set-up-the-PC-hub).
- The tablet is connected to the PC over USB, or over Wi-Fi debugging.
- You know the PC's address on your home network, such as `192.168.1.20`.

> [!WARNING]
> Losing the keystore blocks every later update to the tablet app. Keep a backup copy of `android/hub.keystore` outside the repository.

## Step 1: Set the host address

1. Open `config.json` in the project folder.
2. Set `host` to the PC's address on your home network. For example, `192.168.1.20`.

The build stops with a message if `host` is `0.0.0.0`.

## Step 2: Set up the build tools

Run these commands from the project folder:

```
node android/setup-tools.ts
node android/setup-voice.ts
```

The scripts download the JDK and Android SDK into `tools/`, inside the project folder. You do not need Android Studio or Gradle. `setup-tools.ts` accepts the Android SDK licence for you. Running a step again is safe.

## Step 3: Build the APK

Run:

```
node android/build.ts
```

The build writes the APK to `android/build/claude-hub.apk`. It signs the APK with `android/hub.keystore`. The build stops if that file is missing. It never makes a new key, because Android refuses an update signed with a different key.

The build reads the keystore password from the `CLAUDEOS_KEYSTORE_PASS` environment variable. Set it on the PC before you run the build. Do not write the password in any file. For a first install on a new tablet, see the key steps in [docs/SETUP.md](https://github.com/deansasek/claude-os/blob/main/docs/SETUP.md).

## Step 4: Install on the tablet

Run one of these commands:

```
node android/build.ts --install
node android/build.ts --install --device <serial>
```

Use the second form when more than one device is connected.

## What the tablet does on start

The tablet starts ClaudeOS from the page inside the APK. It boots with the PC off. The PC serves only the `/api/` routes and the APK updates. A web change reaches the tablet only in a new APK.

## Next steps

- [Set up the PC hub](Get-started/Set-up-the-PC-hub): Start the hub before you set up the tablet.
- [Signing key rotation](Keep-it-secure/Signing-key-rotation): Check the APK signing key before you build an update.
- [Home screen](Use-ClaudeOS/Screens/Home-screen): See the first screen after setup.

Source of truth: `docs/SETUP.md`
