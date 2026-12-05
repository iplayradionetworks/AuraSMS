![AuraSMS](banner.png)

# AuraSMS

A personal SMS app for Android — I got tired of the stock messengers, so I built the one I actually wanted to use. This repository is where releases live.

AuraSMS works as your normal default SMS/MMS app: messages go over your carrier like always and everything stays on the phone. On top of that you get the customization and privacy options most stock apps don't have.

## Screenshots

Straight from the phone — Greek locale, dark theme, the bundled wallpapers & bubbles as they actually render (tap any thumbnail for the full-size image):

| | | | |
|---|---|---|---|
| [<img src="Screenshots/Screenshot_20261205_224841_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_224841_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_224922_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_224922_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_224941_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_224941_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_224956_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_224956_AuraSMS.jpg) |
| [<img src="Screenshots/Screenshot_20261205_225008_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225008_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225039_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225039_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225054_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225054_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225107_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225107_AuraSMS.jpg) |
| [<img src="Screenshots/Screenshot_20261205_225128_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225128_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225152_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225152_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225211_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225211_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225225_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225225_AuraSMS.jpg) |
| [<img src="Screenshots/Screenshot_20261205_225249_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225249_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225310_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225310_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225326_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225326_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225346_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225346_AuraSMS.jpg) |
| [<img src="Screenshots/Screenshot_20261205_225359_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225359_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225418_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225418_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225430_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225430_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225450_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225450_AuraSMS.jpg) |
| [<img src="Screenshots/Screenshot_20261205_225502_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225502_AuraSMS.jpg) | [<img src="Screenshots/Screenshot_20261205_225555_AuraSMS.jpg" width="170" alt="AuraSMS">](Screenshots/Screenshot_20261205_225555_AuraSMS.jpg) | | |

## Free — for everyone, forever

Everything needed for everyday texting is free and stays free:

- SMS + MMS, group messaging, proper APN/MMSC setup for fussy networks
- Spam blocking — number, keyword and regex rules with quarantine. Blacklist ships **empty on purpose**: you decide what gets blocked, import your own lists if you have any
- Schedule messages, plus delayed send with an undo window
- Themes, bubble shapes, per-conversation colours, accent colours
- Categories with emoji tabs, pin conversations, swipe actions, read/unread marking, stars
- Reactions between Android/iPhone senders, voice memos
- Lock the app behind biometrics, blur message previews in the list
- Full English + Greek interface
- Export conversations, and plain backups you own

## AuraSMS Pro — €4.99, one time

The deep stuff — no subscription, no account, your key works offline:

- **Stealth mode** — hide conversations entirely behind a secret phrase, secret search bar PIN
- **Conversation vaults** — each chat lockable individually behind biometrics/PIN
- **Encrypted backups** — passphrase-protected export of everything (plain export stays free)
- **Wallpaper studio** — wallpaper for list & chat, per-chat wallpapers, opacity slider, blur, bundled wallpaper library
- **Parcel tracking** — courier messages recognised automatically and tracked in-app
- **Calendar pickup** — appointment texts turned into events on their own
- **Emergency GPS beacon** — send your location in one tap when typing is not an option
- **Greek SMS optimizer** — squeezes Greek text into true 160-char GSM-7 messages
- **Sound packs** — curated delivery/notification tones (picking your own ringtone is free)

Buying works through the unlock page in the app's Settings once Pro goes live; the release that introduces it will be announced right here.

## Installing

1. Download `AuraSMS-v*.apk` from **Releases**
2. Open it on your phone and allow installs from your browser/file manager when Android asks
3. On first run choose AuraSMS as your default SMS app

This app is not on Google Play, sideload prompts from Android are expected. If installation fails with "app not installed", an older build with a different signature is still on the phone — uninstall it first, your messages won't move (they live in the system SMS storage).

## Releases & bug reports

Every version is published as a GitHub Release with the APK attached. Updates show up here and nowhere else — no in-app updaters, no email lists.

Found something that breaks? Open an issue, I read them. Please don't review broken builds elsewhere, note it here instead so it can actually be fixed.

## Data & privacy

There are no accounts and no tracking code in this app. Messages, settings, rules and locks live on your device only — the app has no server to send them to. The network traffic you'll ever see is carrier MMS and things you initiate yourself.

## Credits

Built by **iplayradio networks** — [https://iplayradio.net](https://iplayradio.net)

Free to use as your messaging app. Don't resell it, don't rehost the APKs somewhere else — grab them from Releases only.
