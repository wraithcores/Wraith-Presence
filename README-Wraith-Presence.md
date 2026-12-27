# Wraith Presence

**A lightweight, local Discord Rich Presence desktop companion for Windows.**

Wraith Presence lets you customize the activity shown on your Discord profile, use built-in templates, add Discord Rich Presence artwork, and reconnect automatically while the app is running.

**Created by Wraith.**

---

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Install the app](#install-the-app)
- [First-time Discord setup](#first-time-discord-setup)
- [Using Wraith Presence](#using-wraith-presence)
- [Adding images](#adding-images)
- [Automatic connection and Windows startup](#automatic-connection-and-windows-startup)
- [Building from source](#building-from-source)
- [Troubleshooting](#troubleshooting)
- [Privacy and security](#privacy-and-security)
- [Known limitations](#known-limitations)

## Features

- Activity types: **Playing**, **Listening**, **Watching**, and **Competing**.
- Editable activity name, details, and state.
- Large and small Rich Presence image asset keys, with hover text.
- Six built-in templates:
  - Gaming session
  - Now listening
  - Movie night
  - Competitive mode
  - Coding mode
  - Just vibing
- Saves the current editor form locally between launches.
- Detects the Discord desktop process every five seconds.
- Can restore the saved activity automatically when Discord is detected.
- Optional launch at Windows sign-in.
- Controls to set, clear, or disconnect Rich Presence.
- Local-first design using a native Rust RPC layer.

## Requirements

For normal use:

- Windows 10 or Windows 11.
- The Discord **desktop application**, installed and signed in.
- A Discord Application ID created in the Discord Developer Portal.

For building from source:

- Node.js 20 or newer and npm.
- Rust stable toolchain and Cargo.
- Microsoft C++ Build Tools (MSVC) and a Windows SDK.
- WebView2 Runtime.

## Install the app

1. Download the Wraith Presence Windows installer from the project's release page.
2. Run the `.exe` installer (or `.msi`, if that is the package provided).
3. Follow the installer prompts.
4. Open **Wraith Presence** from the Start Menu.
5. Complete the Discord setup below.

Only download installers from a release page or source you trust.

## First-time Discord setup

Wraith Presence connects to Discord using your **Application ID**.

1. Open the [Discord Developer Portal](https://discord.com/developers/applications).
2. Sign in to Discord.
3. Select **New Application** and give the application a name.
4. Open the application you just created.
5. Find **Application ID** in the application's General Information page.
6. Copy the Application ID.
7. Open Wraith Presence and go to **Presence editor**.
8. Paste the ID into the **Application ID** field.

**Security warning:** Enter only the public Application ID. Never enter your Discord password, bot token, client secret, or account token. Wraith Presence does not need those credentials.

Keep the Discord desktop app open and signed in when setting your activity. The browser version of Discord is not supported for the local IPC connection.

## Using Wraith Presence

### Create an activity manually

1. Open **Wraith Presence**.
2. Select **Presence editor** in the left sidebar.
3. Under **Activity type**, choose one:
   - **Playing** — for a game or other activity.
   - **Listening** — for music or audio.
   - **Watching** — for a show, stream, or video.
   - **Competing** — for a tournament or competition.
4. Enter the **Application / Activity Name**. Examples: `Minecraft`, `Spotify`, or `Visual Studio Code`.
5. Enter **Details** for the first activity line.
6. Enter **State** for the second activity line.
7. Add image asset keys and hover text if you have uploaded artwork. See [Adding images](#adding-images).
8. Confirm that your Application ID is entered.
9. Click **Set Rich Presence**.
10. Check your Discord profile to see the activity.

The preview in the app is an approximate layout preview. Discord controls the final appearance.

### Use a built-in template

1. Select **Templates** in the left sidebar.
2. Choose a template:
   - **Gaming session**
   - **Now listening**
   - **Movie night**
   - **Competitive mode**
   - **Coding mode**
   - **Just vibing**
3. The app returns to the editor with the template's example values filled in.
4. Customize any fields you want.
5. Click **Set Rich Presence** to publish the activity.

Templates are starting points. You can change their text, activity type, and image keys.

### Clear or disconnect your activity

- **Clear activity** removes the current Rich Presence activity while keeping the RPC connection available.
- **Disconnect RPC** closes the app's current connection to Discord.
- To publish an activity again after disconnecting, return to the editor and click **Set Rich Presence**.

## Adding images

Images are uploaded to your Discord application. Wraith Presence uses the **asset key/name** from Discord; it does not upload local image files itself.

### Upload artwork to Discord

1. Open the [Discord Developer Portal](https://discord.com/developers/applications).
2. Select the same Discord application whose Application ID you entered in Wraith Presence.
3. Open **Rich Presence → Art Assets**.
4. Upload your artwork.
5. Give each uploaded asset a simple key/name and note it exactly.

For example, you might upload:
- A Minecraft cover and name it `minecraft`.
- A Wraith logo and name it `wraith_logo`.

### Enter the image keys in the app

In **Presence editor → Rich visuals**:

- **Large Image Key:** the exact key/name of your main uploaded image.
- **Large Image Hover Text:** text shown when someone hovers over the large image.
- **Small Image Key:** the exact key/name of the smaller overlay image.
- **Small Image Hover Text:** text shown when someone hovers over the small image.

Example:

| Field | Example |
|---|---|
| Large Image Key | `minecraft` |
| Large Image Hover Text | `Building my world` |
| Small Image Key | `wraith_logo` |
| Small Image Hover Text | `Wraith` |

Then click **Set Rich Presence**.

Important:
- Asset keys must match the names uploaded to the same Discord application.
- A local path such as `C:\Users\YourName\Pictures\cover.png` will not work.
- If an image does not appear, check the spelling and confirm that the asset belongs to the same application as your Application ID.
- Discord controls how and when uploaded assets appear.

## Automatic connection and Windows startup

Open **Settings** in Wraith Presence.

### Auto-connect to Discord

When enabled, Wraith Presence checks whether the Discord desktop process is running every five seconds. If Discord is detected and an Application ID is saved, the app attempts to apply the current saved activity.

Auto-connect works only while Wraith Presence itself is running.

### Start with Windows

When enabled, Wraith Presence registers itself to launch when you sign in to Windows.

This does not install the app as a Windows service and does not keep it running after you manually exit it. To monitor Discord, Wraith Presence must be open.

### Disconnect RPC

Use **Disconnect RPC** in Settings to close the current local RPC connection.

## Building from source

### Install build prerequisites

1. Install [Node.js](https://nodejs.org/) (version 20 or newer).
2. Install Rust using [rustup.rs](https://rustup.rs/). Use the standard installation.
3. Install [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with **Desktop development with C++**, MSVC, and a Windows SDK.
4. Make sure the WebView2 Runtime is installed.
5. Close and reopen your terminal after installing Rust so that Cargo is available in PATH.

Verify Rust and Cargo:

```bash
rustc --version
cargo --version
```

Both commands should print version information.

### Install dependencies and run in development

Open a terminal in the project folder (the folder containing `package.json`) and run:

```bash
npm install
npm run tauri dev
```

### Build the Windows installer

Run:

```bash
npm run tauri build
```

The generated installer packages are placed under:

```text
src-tauri/target/release/bundle/
```

Depending on the configured bundle targets, look for an installer in the `nsis` (`.exe`) or `msi` (`.msi`) subfolder.

## Troubleshooting

### `cargo metadata ... program not found`

Rust/Cargo is missing or the terminal cannot find it.

1. Install Rust from [rustup.rs](https://rustup.rs/).
2. Close all open terminals and VS Code windows.
3. Reopen a terminal.
4. Run `cargo --version`.
5. Retry `npm run tauri build`.

### `icon.ico not found`

Make sure the project includes:

```text
src-tauri/icons/icon.ico
```

If it is missing, use the complete official project source package rather than deleting the icon entry from the Tauri configuration.

### Discord is not detected

- Open the Discord desktop application, not Discord in a browser.
- Make sure Discord is signed in.
- Check that Discord is not blocked from running by security software.
- Keep Wraith Presence open.

### `Add your Discord Application ID first`

Open **Presence editor** and paste the Application ID from your Discord Developer Portal application.

### Discord connection fails

- Make sure the Discord desktop app is open and signed in.
- Confirm that the Application ID is correct.
- Check that you did not paste a bot token or client secret by mistake.
- Retry **Set Rich Presence**.

### Images do not appear

- Upload the image under **Rich Presence → Art Assets** in the correct Discord application.
- Enter the asset key/name, not the image's filename or local path.
- Check spelling and capitalization.
- Confirm the Application ID belongs to that same Discord application.

### Activity does not return automatically

- Make sure **Auto-connect to Discord** is enabled in Settings.
- Make sure Wraith Presence is still running.
- Confirm the Application ID and activity fields are saved.
- Open Discord after Wraith Presence is running, or restart Wraith Presence after signing in.

## Privacy and security

Wraith Presence is designed to communicate with the Discord desktop client through its local IPC interface.

- The current editor form and settings are saved in local app webview storage on the PC.
- The app does not require your Discord password, bot token, or client secret.
- The app does not use a cloud account or cloud profile sync.
- Do not share your Discord account tokens or credentials with anyone.

The app's local storage is not a cloud backup. Removing the app's local data may remove saved settings and editor values.

## Known limitations

- Windows is the primary supported platform. Windows startup registration is Windows-only.
- Discord's desktop application must be installed and running for local RPC.
- Auto-detection runs only while Wraith Presence is open.
- The app does not currently run as a Windows service or system-tray background process.
- The preview is approximate; Discord determines the final activity layout.
- The current app saves one editor form locally. It does not currently provide a manager for saving and switching between multiple named custom profiles.
- Discord's own platform behavior and policies determine which activity types and artwork are displayed.

---

## Credits

**Wraith Presence**  
Designed and built by **Wraith**.

Made for people who want more control over how their Discord activity looks.
