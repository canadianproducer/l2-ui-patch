# l2-ui-patch

A UI patch for the Lineage 2 game client: on-screen and chat notifications, extra skill
indicators and quality-of-life tweaks.

The patch changes only data files of the client (texts, icons, effect and interface data).
It does not touch executable files, does not run anything inside the game and does not
change how the game talks to the server. It can be removed at any time with `Uninstall.bat`,
which puts the original files back.

## How to install

1. Download
   [l2-ui-patch-setup.zip](https://github.com/canadianproducer/l2-ui-patch/releases/latest/download/l2-ui-patch-setup.zip).
   You do not have to unpack it: open it and run `Setup.bat` right from the zip (unpacking it
   into a folder first works too).
2. Give Setup the game folder (the one with the `system` and `.l2nx` folders; you can drag it
   into the window) and your activation code.
3. Setup downloads the build made for your game client, checks it and installs it. The patch
   goes into the folder `L2 UI Patch` inside the game folder, and the desktop shortcut
   **L2 UI Patch - Play** starts the game with it (it runs `Play.bat` in that folder; the
   launcher does not start a patched client).

New versions of the patch go into the same folder, and the shortcut keeps working. To remove
the patch, run `Uninstall.bat` in that folder: it puts the original files back, removes the
shortcut and offers to delete the folder.

When the game client is updated, `Play.bat` notices it and offers the build for the new
version, if there is one already. Your settings are kept.

Every time `Play.bat` starts the game it also checks (for at most 3 seconds) whether a newer
version of the patch is out, and offers it; without a network the game just starts. To turn
the check off, set `check_updates=0` in `settings.ini`. The patch never closes the game: if an
open game window holds files the update changes, close the game yourself and press Enter.

Each release here is an encrypted build made for one exact version of the game client
(the file name says which: `c<client>-s<serial>`). A build is unlocked with an activation
code; `Setup.bat` does it for you.

## Activation code

You need a personal activation code to install the patch. One code works on one computer.
If you move to another computer, ask for the code to be moved.

## What is sent to the server

When the installer activates a code, and when `Play.bat` checks for a new version, it sends:

- the activation code;
- an anonymous hash of the device (a SHA-256 value; no names, no paths, nothing readable);
- the version of the game client and the version and build id of the patch.

Nothing else is collected or sent.

## Contact

Telegram: @iOneWingSoul
