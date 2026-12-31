<h1><img src="docs/assets/app-icon.png" alt="" width="48" height="48" align="absmiddle"> YouTube Transcript Downloader</h1>

**Free, private YouTube transcripts for Mac.** Paste a YouTube link and get the video's existing captions as a clean, readable Word document, PDF or text file, ready to edit, print and cite. Every transcript keeps an untouched copy of the original captions and a record of where they came from. It works on your Mac. No account, no subscription, nothing locked behind a paywall.

### [Download YouTube Transcript Downloader 0.9.2 (free)](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/YouTube-Transcript-Downloader.dmg)

For Apple silicon Macs (M1 or later), macOS 13 or later · by [Tech Reality](https://tech-reality.co.uk) · [Website](https://tech-reality.github.io/YouTube-Transcript-Downloader-releases/)

![The app showing a transcript, with caption choices on the left and the reading copy on the right. The video shown is a made-up example.](docs/assets/app-ready.png)

## What it does

- Turns a video's captions into paragraphs, laid out on A4 in Word and PDF, plus plain text and an optional version with every timestamp.
- The app never changes the words: no spelling fixes, added punctuation, summaries or guessed speakers. A word you correct yourself is always marked.
- Saves the original captions byte for byte with every transcript, and a source record with SHA-256 checksums.
- Puts the video's title, channel, link, publication date and the captions used at the top of every document, so a printed copy can be cited.
- Lets you choose creator's or automatic captions and the language. Machine translations are never chosen for you.
- Can leave [Music], [Applause] and other bracketed notes out of the reading copy, or let you pick each one.
- **0.9.2 is a small maintenance version.** Settings gives a clearer warning when yt-dlp is old. 0.9.1 made My notes safer when two copies of the app are open or a save fails, so if you use My notes and have 0.9.0, please update. See the [release notes](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest).
- **New in 0.9.0: subtitles.** Open More formats and tick Subtitles for a `.srt` file that opens in most video players and editors, with any words you corrected and no marks. The Library can make one from any transcript you have already saved.
- **New in 0.9.0: your own notes, and a Library you can narrow.** Write notes about a saved transcript; they are kept apart from the captions and never put in the saved files. List transcripts by channel, by when they were saved, or only those with notes, and search just those.
- **New in 0.9.0: a tidier window.** The less used formats are under More formats, and you can choose the app's colour in Settings.
- **Since 0.8.0: correct a wrong word.** Select it, right-click and choose Correct This…, then type what was said. Your documents mark each correction and list it at the end with YouTube's wording. The original captions stay as they were. Open a saved transcript later to carry on, and find corrected words in the Library. The app doesn't check your corrections, and any you haven't saved are lost if it crashes.
- **Since 0.8.0: quote with the source.** Select a passage, right-click and choose Copy Quote with Source, then paste it where you are writing. The words come with the channel, title, publication date and time, which captions they are from, any corrections you made, and a link that opens the video there. Check a quote against the video before you rely on it.
- **Since 0.8.0: a numbered copy.** Tick Numbered copy, under More formats, to add a second Word document, PDF or both, with a number and a time above every paragraph, so you can cite "paragraph 7". The numbers stay the same when you correct words or leave out notes. Give the short numbering code too: copies with the same code have the same numbers. The numbers follow YouTube's captions, and the code doesn't show that the words are right or that a document is genuine.
- **Since 0.5.0: hear the words for yourself.** Click the time beside a paragraph, or right-click any words and choose Hear This in YouTube, and the video opens in your browser about two seconds before them. In 0.8.0 it no longer starts too early when your selection begins with the full stop of the caption before.
- **Since 0.4.0: playlists.** Paste a playlist link, tick the videos you want, up to 50 at a time, and the app saves their transcripts one after another. Videos already saved are marked, and you can stop and continue.
- **Since 0.3.3:** the top and bottom rows of the main window are no longer cut off, and the choices on the left scroll when the window is short.
- **Since 0.3.2:** when a transcript comes from YouTube's automatic captions, a clear note says they may contain mistakes, above the transcript and near the top of every document.
- **Since 0.3.1:** Help › Suggest a Feature or Report a Problem… and Email Support…, which open an email for you to check and send (the app sends nothing itself), and Check for Updates… in the app menu.
- **Since 0.3.0:** Check for App Updates in Settings, which looks for a newer version only when you click and never installs anything itself; and an option to hide the `>>` speaker marks in the reading copy.
- **Since 0.2.0: the Library.** Search every transcript you have saved for a word or an exact phrase. Each match shows its time, and one click opens the video two seconds before that moment. Off until you turn it on, and kept on your Mac.
- Keeps each video's saves together: one folder per video, with a folder for each save named by date, language and caption type. Transcripts saved by 0.1.0 are left as they are.

## Install

1. [Download `YouTube-Transcript-Downloader.dmg`](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/YouTube-Transcript-Downloader.dmg), open it, and drag the app into Applications.
2. The first time you open it, macOS says it cannot verify the app, because it has not been through Apple's paid notarisation. Approve it in **System Settings › Privacy & Security › Open Anyway**. The [How to Open guide](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/How-to-Open-YouTube-Transcript-Downloader.pdf) shows every click. Each update needs approving once more. Please don't turn off Gatekeeper.
3. The first time you paste a link, click **Download yt-dlp for Me**. The app fetches the official yt-dlp from its GitHub releases and checks it against yt-dlp's published checksum.

To check the download is untouched, compare `shasum -a 256 YouTube-Transcript-Downloader.dmg` with [the checksum file](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/YouTube-Transcript-Downloader.dmg.sha256.txt).

**Updating from 0.5.0 or earlier:** if you use the Library, the new version keeps a copy of it and then updates it the first time it is opened. Version 0.5.0 and earlier can't open it after that. Your saved transcripts are not affected. Coming from 0.8.0 or later, your Library needs no update.

**Version numbers:** 0.6.0 and 0.7.0 were never released. Everything made for them has been in the app since 0.8.0.

## Privacy

The app asks YouTube, through yt-dlp, for the details and captions of the videos you choose, and for a playlist's list of videos if you ask for one, and nothing more; as with any visit, YouTube sees your internet address. It never signs in, never uses your browser's cookies and never downloads the video itself. It contacts GitHub only when you ask it to download or update yt-dlp, or click Check for App Updates, which sends only the app's name and version. Your transcripts stay on your Mac, and nothing is sent to Tech Reality. If you turn on the Library, its copy of your transcripts' text stays on your Mac too, in the app's Application Support folder.

## Limits

It uses only captions a video already has, and captions can be wrong, so check anything important against the video. Machine translations are YouTube's own and can be poor; the app is tested mostly with English, and in PDFs of some scripts (such as Hindi, Bengali, Tamil, Arabic and Hebrew) copied or searched text can come out wrong, though Word and text files are not affected. Playlists are saved up to 50 videos at a time, with a pause between them; channels, and playlists only you can see, are not supported. Videos that need signing in can't be fetched. The Library is tuned for English; languages written without spaces between words, such as Chinese, Japanese and Thai, aren't reliably found yet.

**YouTube's terms.** YouTube's Terms of Service restrict automated access and downloading, except where YouTube allows it. YouTube has not authorised or endorsed this app or yt-dlp. Check that your use fits YouTube's terms and the law where you are. Not affiliated with YouTube or Google.

## Licence and help

Free to use, but not open source: please share this page rather than the file. [Licence](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/YouTube-Transcript-Downloader-Licence.txt) · [Third-party notices](https://github.com/tech-reality/YouTube-Transcript-Downloader-releases/releases/latest/download/Third-Party-Notices.txt) · Help: support@tech-reality.co.uk

This repository holds only the downloads and the website. The source code is kept privately.
