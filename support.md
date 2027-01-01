# TailPlayer HD support

## Getting started

1. Install [TailPlayer HD Server](https://github.com/thepuzzlepups/tailplayer-hd/releases/tag/server-v1.3.0)
   on a Windows 11 PC and add your folders, as its `RELEASE-README.md` explains. For a Synology NAS, follow
   `SYNOLOGY-README.md` on the same page.
2. Install [TailPlayer HD from the App Store](https://apps.apple.com/au/app/tailplayer-hd/id6851426310)
   on your iPhone or iPad, on the same network. It's available in Australia only. The Mac and Apple TV apps
   aren't on the App Store yet.
3. Open the app. It finds the server on its own.

Until you add a server, the app shows a built-in Demo Library, so you can try every screen.

## Common problems

**The app doesn't find the server.**
Check that the device and the PC are on the same network, and that the PC's network is set to
**Private** (Settings > Network & internet > your connection > Network profile type). The server
only accepts connections on Private networks. Check the server is running: open **TailPlayer HD Server**
from the PC's Start menu. The window also shows the server's address, to type into the app.

**My folders don't appear.**
Open **TailPlayer HD Server** from the PC's Start menu. The **Folders** tab says what's wrong with each
folder, with a button to fix it where it can. Folders on a NAS need the server to run as a Windows user
who can open them: click **Set up account** next to the folder. On a Synology NAS, open **TailPlayer HD Server**
from DSM's main menu: it says how to give the server access to each shared folder.

**A video stops and starts, or doesn't resume after skipping ahead.**
Videos that Apple devices can't play as they are get converted by the PC while you watch. A PC
without a graphics card converts at 720p if it's too slow for 1080p. 4K HDR videos in unusual formats
may still be too much for a PC with 2 processor cores and no graphics card.

**Away from home.** This version works on your home network only.

## Ask for help

Open an issue at <https://github.com/thepuzzlepups/tailplayer-hd/issues>: say which device and
which version of the app and the server you have, and what happened. Please don't post personal
details, passwords or the contents of your files.
