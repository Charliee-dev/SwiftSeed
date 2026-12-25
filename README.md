<div align="center">

<img src="docs/logo.svg" width="88" alt="">

# SwiftSeed

**Download torrents and ordinary files on Windows, in one simple window.**

<a href="https://github.com/Charliee-dev/SwiftSeed/releases/latest/download/SwiftSeed.exe"><img src="docs/download.svg" width="260" alt="Download for Windows"></a>

Free. No installation, account or adverts. About 10 MB, for Windows 10 and 11 (64-bit).

<img src="https://img.shields.io/badge/Rust-b7410e?style=flat-square&logo=rust&logoColor=white" alt="Rust">
<img src="https://img.shields.io/badge/HTML-e34f26?style=flat-square&logo=html5&logoColor=white" alt="HTML">
<img src="https://img.shields.io/badge/CSS-1572b6?style=flat-square&logo=css&logoColor=white" alt="CSS">
<img src="https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/app-dark.png">
  <img src="docs/app-light.png" width="860" alt="SwiftSeed downloading a video, a program and a ZIP file, with the time left for each">
</picture>

</div>

## Start in three steps

1. **[Download SwiftSeed.exe](https://github.com/Charliee-dev/SwiftSeed/releases/latest/download/SwiftSeed.exe)** and open it.
2. **Paste a link** to a file, or a magnet link. You can also click a magnet link on a website, or open a `.torrent` file.
3. **Click Download.** SwiftSeed shows the time left and tells you when it's ready.

> [!NOTE]
> **Does Windows say "Windows protected your PC"?** It shows this for new apps without a paid certificate. Click **More info**, then **Run anyway**. To be sure you have the real file, compare its SHA-256 code with the one on the [release page](https://github.com/Charliee-dev/SwiftSeed/releases/latest).

## What can it download?

| Works | Does not work |
| :--- | :--- |
| Torrents and magnet links | YouTube, Netflix, Spotify and other streaming sites |
| Programs: EXE, MSI | Files you must sign in to a website to get |
| ZIP, RAR, 7Z and ISO files | Links that open a web page instead of a file |
| Videos, music, photos and documents, from a direct link | Files a page makes inside the browser (`blob:` links) |

Only download and share what you have the right to.

## Why use it?

**Fast**
- Uses up to 8 connections at once for ordinary files, with no speed limit unless you set one.
- Shows the time left and the finish time for every download.
- A red **Close other apps** button helps you free up internet for your downloads.

**Reliable**
- Carries on from where it stopped after a crash, a power cut or lost internet. A few websites don't allow this, so those files start again.
- Continues an expired website link when you click the download on the site again.
- Waits when your drive is full, and tells you how much space to free up.

**Careful**
- Asks Windows Defender to check finished programs, ZIP files and torrents. If something looks harmful, you choose to delete or keep it.
- Checks whether a file is genuine, using the SHA-256 code from the official website.
- Waits on metered connections, such as many phone hotspots, to save your mobile data.

**Handy**
- Downloads only at night, if you like, and can sleep or shut down the PC when finished.
- Lets you choose which files to get from a torrent.
- Updates in one click, and shows you what changed first.

<table>
<tr>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/files-dark.png"><img src="docs/files-light.png" alt="Choosing which files to download from a torrent"></picture></td>
<td width="50%"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/settings-dark.png"><img src="docs/settings-light.png" alt="Settings for virus checks, mobile data and download hours"></picture></td>
</tr>
<tr>
<td align="center">Choose the files you want</td>
<td align="center">Settings in plain words</td>
</tr>
</table>

## Open browser downloads in SwiftSeed

Add the free **SwiftSpeedExtension**, and downloads you click in Edge, Chrome or Brave open in SwiftSeed. It comes inside the app.

1. In SwiftSeed, click **Settings**, then **App**, then **Get the extension**, and download it. It is saved in your Downloads folder.
2. In your browser, open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the `SwiftSpeedExtension` folder. Keep the folder, because the browser needs it.

If SwiftSeed can't get a file, your browser downloads it as usual. Downloads in private windows stay in the browser.

## Questions

<details>
<summary><b>Is it safe?</b></summary>
<br>

SwiftSeed has no adverts or tracking, and never opens the files it downloads. It also checks who made the programs you download from websites, and tells you if that can't be verified. Its own code is not public, so you can't inspect it. If you want a second opinion, check the EXE with a virus scanner you trust.
</details>

<details>
<summary><b>What does it send over the internet?</b></summary>
<br>

It connects to the sites and torrents you download from. It also asks GitHub now and then whether there is an update, and sends nothing about you or your downloads. You can turn that off in **Settings**, under **App**. As with every torrent app, people sharing the same torrent can see your internet address.
</details>

<details>
<summary><b>What happens if I turn off my PC during a download?</b></summary>
<br>

The download continues when you sign in to Windows again. SwiftSeed opens by itself only while something is unfinished, and you can turn that off in **Settings**.
</details>

<details>
<summary><b>What does "Close other apps" do?</b></summary>
<br>

It lists apps that are connected to the internet, and you pick which ones to close. **Save your work first, because unsaved work in those apps can be lost.** Nothing is ticked for you, and Windows itself is never listed.
</details>

<details>
<summary><b>It won't open. What can I do?</b></summary>
<br>

SwiftSeed needs Microsoft Edge WebView2. Windows 11 and most Windows 10 PCs already have it. If yours doesn't, get it free [from Microsoft](https://developer.microsoft.com/microsoft-edge/webview2/).
</details>

<details>
<summary><b>Which app opens magnet links?</b></summary>
<br>

SwiftSeed does, unless another torrent app already opens them on your PC. You can change this in **Settings**, under **App**, with **Open torrents with SwiftSeed**. SwiftSeed remembers your choice.
</details>

<details>
<summary><b>It says Windows does not let it save in a folder. What can I do?</b></summary>
<br>

Your Windows account may only read that folder or drive. Choose another folder in **Settings**, such as Downloads. Then click **Try again**, or add the link again.
</details>

<details>
<summary><b>I moved the EXE and links stopped opening in it.</b></summary>
<br>

Open SwiftSeed once from its new place, so Windows and your browser can find it again.
</details>

<details>
<summary><b>How do I remove it?</b></summary>
<br>

Turn off "Open torrents with SwiftSeed" in **Settings**, and remove SwiftSpeedExtension from your browser. Then delete the EXE and the `%LOCALAPPDATA%\SwiftSeed` folder. Your downloads are kept.
</details>

**Found a problem or have an idea?** [Tell me here](https://github.com/Charliee-dev/SwiftSeed/issues/new).

## Languages

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/languages-dark.svg"><img src="docs/languages-light.svg" width="440" alt="Rust 56.9%, JavaScript 31.2%, CSS 5.7%, HTML 4.2%, Other 2.0%"></picture>

The app is written in Rust, and its window in HTML, CSS and JavaScript.

## Licence

SwiftSeed is free to use, but it is not open source. You may not copy, re-upload, modify or sell it. Please share a link to this page instead. See the full [licence](LICENSE).

It uses open-source libraries, which keep their own licences: see [THIRD-PARTY.md](THIRD-PARTY.md) and [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt). Torrents run on [librqbit](https://github.com/ikatson/rqbit) 9.1.0 (Apache-2.0), changed to save progress sooner, finish the last pieces faster and use Windows-safe file names.
