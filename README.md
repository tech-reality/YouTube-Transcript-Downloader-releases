<h1><img src="docs/assets/app-icon.png" alt="" width="48" height="48" align="absmiddle"> YouTube Transcript Downloader</h1>

**Free, private YouTube transcripts for Mac.** Paste a YouTube link and get the video's existing captions as a clean, readable Word document, PDF or text file, ready to edit, print and cite. Every transcript keeps an untouched copy of the original captions and a record of where they came from. It works on your Mac. No account, no subscription, nothing locked behind a paywall.

### [Download YouTube Transcript Downloader 0.1.0 (free)](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/YouTube-Transcript-Downloader.dmg)

For Apple silicon Macs (M1 or later), macOS 13 or later · by [Tech Reality](https://tech-reality.co.uk) · [Website](https://tech-reality.github.io/YouTube-Transcript-Downloader-releases/)

![The app showing a transcript, with caption choices on the left and the reading copy on the right. The video shown is a made-up example.](docs/assets/app-ready.png)

## What it does

- Turns a video's captions into paragraphs, laid out on A4 in Word and PDF, plus plain text and an optional version with every timestamp.
- Never changes the words: no spelling fixes, added punctuation, summaries or guessed speakers.
- Saves the original captions byte for byte with every transcript, and a source record with SHA-256 checksums.
- Puts the video's title, channel, link, publication date and the captions used at the top of every document, so a printed copy can be cited.
- Lets you choose creator's or automatic captions and the language. Machine translations are never chosen for you.
- Can leave [Music], [Applause] and other bracketed notes out of the reading copy, or let you pick each one.

## Install

1. [Download `YouTube-Transcript-Downloader.dmg`](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/YouTube-Transcript-Downloader.dmg), open it, and drag the app into Applications.
2. The first time you open it, macOS says it cannot verify the app, because it has not been through Apple's paid notarisation. Approve it once in **System Settings › Privacy & Security › Open Anyway**. The [How to Open guide](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/How-to-Open-YouTube-Transcript-Downloader.pdf) shows every click. Please don't turn off Gatekeeper.
3. The first time you paste a link, click **Download yt-dlp for Me**. The app fetches the official yt-dlp from its GitHub releases and checks it against yt-dlp's published checksum.

To check the download is untouched, compare `shasum -a 256 YouTube-Transcript-Downloader.dmg` with [the checksum file](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/YouTube-Transcript-Downloader.dmg.sha256.txt).

## Privacy

The app sends only the video's link to YouTube, through yt-dlp. It never signs in and never reads your browser's cookies. It contacts GitHub only when you ask it to download or update yt-dlp. Your transcripts stay on your Mac, and nothing is sent to Tech Reality.

## Limits

It uses only captions a video already has, and captions can be wrong, so check anything important against the video. One video at a time. Videos that need signing in can't be fetched. Not affiliated with YouTube or Google.

## Licence and help

Free to use, but not open source: please share this page rather than the file. [Licence](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/YouTube-Transcript-Downloader-Licence.txt) · [Third-party notices](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/Third-Party-Notices.txt) · Help: support@tech-reality.co.uk

This repository holds only the downloads and the website. The source code is kept privately.
