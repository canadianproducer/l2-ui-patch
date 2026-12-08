# l2-ui-patch

A UI patch for the Lineage 2 game client: on-screen and chat notifications, extra skill
indicators and quality-of-life tweaks.

The patch changes only data files of the client (texts, icons, effect and interface data).
It does not touch executable files, does not run anything inside the game and does not
change how the game talks to the server. It can be removed at any time with `Uninstall.bat`,
which puts the original files back.

## How to install

Installer coming soon.

Each release here is an encrypted build made for one exact version of the game client
(the file name says which: `c<client>-s<serial>`). A build is unlocked with an activation
code.

## Activation code

You need a personal activation code to install the patch. One code works on one computer.
If you move to another computer, ask for the code to be moved.

## What is sent to the server

When the installer activates a code, it sends:

- the activation code;
- an anonymous hash of the device (a SHA-256 value; no names, no paths, nothing readable);
- the version of the game client and of the patch.

Nothing else is collected or sent.

## Contact

Telegram: @iOneWingSoul
