# TailPlayer HD

TailPlayer HD plays the videos, photos and documents on your own computer on iPhone, iPad, Mac and
Apple TV. They play from **TailPlayer HD Server**, a free app you install on a Windows PC on your home
network.

The apps will be free. They aren't on the App Store yet; this page will link to them when they are.

## Download TailPlayer HD Server

**[TailPlayer HD Server 1.0.0 for Windows 11 x64](https://github.com/thepuzzlepups/tailplayer-hd/releases/tag/server-v1.0.0)**

On that page:

- `TailPlayerHD-Server-1.0.0-x64.msi`: the installer. It includes the .NET runtime and FFmpeg.
- `TailPlayerHD-Server-1.0.0-x64.msi.sha256`: its SHA-256 hash, to check the download.
- `RELEASE-README.md`: how to check the download, install, add your folders and uninstall.
- `THIRD-PARTY-NOTICES.txt`: the licences of the software included.
- The source code of the FFmpeg build inside the installer (see below).

You need Windows 11 on an Intel or AMD PC (x64), with your network set to Private. The installer
isn't code-signed, so Windows SmartScreen may warn you: click **More info**, then **Run anyway**.

After installing, the server's window opens: click **Add a folder**, then **Save and restart**. Later, open
it from the icon by the clock or from the Start menu. The server runs in the background, even when nobody is
signed in.

## Help

- [Support](support.md): setting up, common problems and how to ask for help.
- [Privacy policy](privacy-policy.md): TailPlayer HD collects nothing.

## FFmpeg

The server uses [FFmpeg](https://ffmpeg.org) to repackage and convert video. The installer includes an
FFmpeg build licensed under the GNU GPL version 3 or later. The complete source code of that build is
published with each release of the server. TailPlayer HD isn't affiliated with the FFmpeg project.
