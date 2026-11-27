# Desktop Pet

Up to three pixel-art cats that live on your macOS desktop. The app sits in the menu bar and has no Dock icon.

## Requirements

- A Mac with Apple Silicon.
- macOS 12 or later. Only macOS 27 was tested.

## Install

1. Download the `.dmg` file from the [latest release](https://github.com/Bajara-it/desktop-pets-releases/releases/latest). The app uses the `.zip` file and `update.json` for updates.
2. Open the `.dmg` file.
3. Drag `DesktopPet` onto `Applications`. The app cannot update itself when you run it from the disk image.
4. Eject the disk image.
5. Open the app from Applications.

## First open

macOS blocks the app the first time. The message says that Apple could not verify that "DesktopPet" is free of malware. The reason: the app is not notarized by Apple.

Close the warning. Do not move the app to the Trash. Then use **one** of these two ways. You do this once.

**Way A: System Settings**

1. Open System Settings > Privacy & Security.
2. Scroll down and select **Open Anyway**.
3. Confirm that you want to open the app.

**Way B: Terminal**

1. Open Terminal.
2. Run this command:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/DesktopPet.app"
   ```

3. Open the app again.

Use these steps only if you downloaded the app from this page. Way B skips Apple's first-open check for this app.

## Use

- The menu bar item adds or removes cats and sets their colour and size.
- Press Ctrl+Option+B to throw a ball.
- Drag, drop or flick a cat with the mouse.
- Select **Quit** in the menu to close the app.

## Updates

The app checks for updates by itself. When an update is ready, select **Restart to update** in the menu.
