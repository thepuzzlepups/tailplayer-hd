# TailPlayer HD Privacy Policy

Last updated: 1 January 2027

TailPlayer HD is an app for iPhone, iPad, Mac and Apple TV that plays the videos, photos and documents
on your own computer, through TailPlayer HD Server, an app you install on that computer. The computer can be a
Windows PC or a Synology NAS.

## What we collect

Nothing. TailPlayer HD has no accounts, no analytics, no advertising and no tracking. The developer
receives no data from the app or the server.

## What stays on your devices

- **On your computer:** TailPlayer HD Server keeps its settings, an index of your library folders, your
  playback positions, your star ratings, your smart playlists and, if you turn on a password, the devices you've
  signed in. It's stored on that computer only. Warnings and errors go to that computer's Windows event log, or to
  a log in the package's own folder on a Synology NAS. Files it prepares for download are kept in a folder you can
  choose, and deleted after a few days (3 unless you change it).
- **Thumbnails, if you turn them on:** TailPlayer HD Server makes a small picture from each of your videos and keeps
  them in a folder you choose, which can be on another computer or NAS. Anyone who can open that folder can see them.
  They stay there if you turn thumbnails off, until you delete them.
- **Files you rate 1 star** are only deleted if you choose them in the server's settings and confirm.
- **If you let the server run as a Windows user**, for folders on a NAS, the settings window hands that
  user's password to Windows, which keeps it for the service. TailPlayer HD doesn't store it.
- **On each Apple device:** the app keeps the addresses of your servers, playback positions and star ratings
  waiting to sync with your server, anything you download, and your settings. It can also keep copies of pictures
  and documents you've opened in its cache. Sign-in tokens, and the Mac and
  Apple TV PIN (as a one-way hash), are kept in the device's Keychain.
- **On an SD card or external drive, if you choose one on iPhone or iPad:** the files you download to it, and a
  small list of them (names, resolution, size, and which server they came from), so that they can be played on
  another iPhone or iPad. They're in a folder called "TailPlayer HD". The app doesn't read or change anything else
  on the drive. Files on the drive aren't encrypted or covered by the app's lock, so anyone who has the drive can
  open them.
- Deleting the app removes its server list, playback positions, settings and downloads from an iPhone, iPad or
  Apple TV. Sign-in tokens and the PIN's hash can stay in the device's Keychain after that. To delete a server's
  sign-in token, choose "Forget This Server" in the app before you delete it. On a Mac, the app's data folder
  (in Library/Containers) can also stay until you delete it. Files on an SD card or
  drive stay there until you delete them.

## Network connections

The app connects only to the TailPlayer HD Server you choose: on your home network, found with Bonjour,
or away from home through your own Tailscale network. TailPlayer HD Server answers your devices, and
opens folders on other computers only if you add them. Its settings window, or settings page on a
Synology NAS, talks only to the server on the same computer. None of them connects to any server run by
the developer.

## Face ID and Touch ID

If you lock the app, iOS and iPadOS check your face or fingerprint. The app is only told whether the
check passed; it never sees or stores biometric data.

## Children

TailPlayer HD doesn't collect information from anyone, including children.

## Changes

If this policy changes, the new version will be posted at this address with a new date.

## Contact

For questions about privacy, open an issue at <https://github.com/thepuzzlepups/tailplayer-hd/issues>. Please don't post personal details there.
