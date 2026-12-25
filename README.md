# SwiftSeed

A small, fast downloader for Windows. It handles torrents and ordinary files in one simple window, and can take over downloads from your browser.

![SwiftSeed downloading two files](docs/screenshot.png)

## Download

Get **SwiftSeed.exe** from the [latest release](../../releases/latest) and open it. There is nothing to install.

Windows may say **"Windows protected your PC"**, because the EXE is not signed with a paid certificate. Click **More info**, then **Run anyway**. You can compare the file's SHA-256 with the one on the release page.

Works on Windows 10 and 11, 64-bit. It uses Microsoft Edge WebView2, which Windows 11 and most Windows 10 PCs already have.

## What it can download

| Kind | Examples |
| --- | --- |
| Torrents | Magnet links and `.torrent` files |
| Programs | EXE, MSI |
| Archives and disc images | ZIP, RAR, 7Z, ISO |
| Video and music | MP4, MKV, MP3, from a direct link to the file |
| Documents and pictures | PDF, DOCX, JPG, PNG |

Any other file works too, as long as the link leads straight to the file.

## What it cannot download

- Videos or music from streaming sites such as YouTube, Netflix or Spotify.
- Files that need you to be signed in to a website. Your browser keeps downloading those itself.
- Files a page creates inside the browser, whose links start with `blob:`.
- Links that open a web page instead of a file.

Only download and share what you have the right to.

## Features

- **Uses your full connection.** Ordinary files download over up to 8 connections at once. There is no speed limit unless you set one.
- **Uses web mirrors.** Some torrents also name a website with the same files. SwiftSeed downloads from both, and checks every piece.
- **Time left** on every download and the time it will finish, with an estimate before you start.
- **Shows who made a program.** SwiftSeed checks the digital signature of finished EXE and MSI files from websites, and tells you if the maker cannot be verified.
- **Carries on after anything.** If the internet drops, the PC shuts down or the power goes out, downloads continue from where they stopped. While something is unfinished, SwiftSeed reopens when you next sign in to Windows. You can turn that off in Settings. A few websites cannot continue a stopped download, so those files start again.
- **Rescues expired links.** If a website's link runs out halfway, click the download on the site again. SwiftSeed checks that it is the same file and continues from where it stopped.
- **Checks for viruses.** Finished programs, ZIP files and torrents with several files are checked by Windows Defender. If Windows thinks something may be harmful, you choose: delete it or keep it. SwiftSeed deletes nothing without asking. If Defender is off, SwiftSeed says the file was not checked.
- **Saves mobile data.** Downloads wait on connections Windows marks as metered, such as many phone hotspots, and continue on ordinary Wi-Fi. **Download anyway** is one click.
- **Downloads at night.** Choose the hours, for example 12 AM to 6 AM. The PC must be on, with SwiftSeed open.
- **Sleep or shut down when everything is done**, with a one-minute countdown you can cancel.
- **Waits when the drive is full**, says how much space to free up, and continues by itself.
- **Checks if a file is genuine.** Paste the SHA-256 code from the official website, and SwiftSeed tells you whether the file matches.
- **Pause and resume** whenever you like.
- **Choose files** inside a torrent, and reuse files you already have.
- **Finish by a set time.** Other torrents slow down if one is running late.
- **Explains slow downloads** in plain words, and warns about files that can run code.
- **Keeps the PC awake** while downloading. The screen can still turn off.
- **Updates in one click.** SwiftSeed tells you when there is a new version and what changed, then installs it and carries on with your downloads.
- **Light and dark**, following Windows.

## Open browser downloads in SwiftSeed

This uses a small add-on called **SwiftSpeedExtension**, which comes inside the EXE. It is for Microsoft Edge, Google Chrome and Brave, and has been tested in Edge and Brave.

1. Open SwiftSeed, click **Get the extension**, then **Download the extension**. It is saved in your Downloads folder as `SwiftSpeedExtension`.
2. In your browser, go to `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the `SwiftSpeedExtension` folder. Keep that folder, because the browser needs it.

Clicking a download now opens it in SwiftSeed, even if SwiftSeed was closed. The browser's own download is cancelled only after SwiftSeed confirms it can get the same file. Otherwise, the browser carries on as usual. Downloads in private windows stay in the browser.

SwiftSeed never opens the files it downloads. You decide when to run an installer.

If you move the EXE, open it once from its new place so your browser can find it.

## The red "Close other apps" button

This lists other apps that are connected to the internet, so you can close them and leave more speed for your downloads.

**Unsaved work in the apps you close can be lost.** Nothing is ticked for you. Apps are first asked to close normally, so they can offer to save. Force closing is a separate second step. Windows itself and SwiftSeed are never listed.

## Privacy

SwiftSeed has no account, adverts or tracking, and opens no web server on your PC. It asks GitHub now and then whether there is an update, and sends nothing about you or your downloads. You can turn that off in Settings, under Advanced. Your list and settings stay in `%LOCALAPPDATA%\SwiftSeed`. As with every torrent app, people sharing the same torrent can see your internet address.

## Uninstall

Remove SwiftSpeedExtension from your browser, turn off "Open torrents with SwiftSeed" in Settings, then delete the EXE and the `%LOCALAPPDATA%\SwiftSeed` folder. Your downloads are kept.

## Licence

SwiftSeed is free to use, but it is not open source. You may not copy, re-upload, modify or sell it. Please share a link to this page instead. The full terms are in [LICENSE](LICENSE).

It is built with open-source libraries, which keep their own licences: see [THIRD-PARTY.md](THIRD-PARTY.md) and [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt). Torrents run on [librqbit](https://github.com/ikatson/rqbit) 9.1.0 (Apache-2.0), changed to save progress sooner, finish the last pieces faster and use Windows-safe file names.
