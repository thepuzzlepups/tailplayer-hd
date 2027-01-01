# TailPlayer HD

TailPlayer HD plays the videos, photos and documents on your own computer on iPhone, iPad, Mac and
Apple TV. They play from **TailPlayer HD Server**, a free app you install on a Windows PC or a
Synology NAS on your home network.

## Get the app

**[TailPlayer HD for iPhone and iPad on the App Store](https://apps.apple.com/au/app/tailplayer-hd/id6851426310)**

It's free, needs iOS 18 or iPadOS 18 or later, and is available in Australia only. The Mac and Apple TV apps
aren't on the App Store yet; this page will link to them when they are.

## Download TailPlayer HD Server

**[TailPlayer HD Server 1.3.0 for Windows 11 x64 and Synology NAS](https://github.com/thepuzzlepups/tailplayer-hd/releases/tag/server-v1.3.0)**

On that page, for Windows:

- `TailPlayerHD-Server-1.3.0-x64.msi`: the installer. It includes the .NET runtime and FFmpeg.
- `TailPlayerHD-Server-1.3.0-x64.msi.sha256`: its SHA-256 hash, to check the download.
- `RELEASE-README.md`: how to check the download, install, add your folders and uninstall.
- `THIRD-PARTY-NOTICES.txt`: the licences of the software included.
- The source code of the FFmpeg build inside the installer (see below).

You need Windows 11 on an Intel or AMD PC (x64), with your network set to Private. The installer
isn't code-signed, so Windows SmartScreen may warn you: click **More info**, then **Run anyway**.

After installing, the server's window opens: click **Add a folder**, then **Save and restart**. Later, open
it from the icon by the clock or from the Start menu. The server runs in the background, even when nobody is
signed in.

For a Synology NAS with an Intel or AMD processor and DSM 7.2 or later:

- `TailPlayerHD-Server-1.3.0-0001-x86_64.spk`: the package. It's new, and hasn't been tested on a real NAS yet.
- `SYNOLOGY-README.md`: how to install it, and how to give it access to your shared folders.

## Help

- [Support](support.md): setting up, common problems and how to ask for help.
- [Privacy policy](privacy-policy.md): TailPlayer HD collects nothing.

## FFmpeg

The server uses [FFmpeg](https://ffmpeg.org) to repackage and convert video. The installer and
the Synology package each include an FFmpeg build licensed under the GNU GPL version 3 or later. Each release
of the server has the complete source code of the Windows build, and says where to download the exact source
code of the Synology build. TailPlayer HD isn't affiliated with the FFmpeg project.
