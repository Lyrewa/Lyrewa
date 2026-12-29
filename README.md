<img src="assets/hero.svg" width="100%" alt="Petro Knysh. Android apps and Telegram bots. A night sky with two constellations: an open book and a paper plane.">

I build Android apps in Kotlin and Telegram bots in Python. My main project is an e-book reader: 15,000 lines of Kotlin, no ads and no trackers.

**[Portfolio in Ukrainian](https://lyrewa.github.io/portfolio/)** &nbsp;·&nbsp; **[TextReader website](https://lyrewa.github.io/textreader/)** &nbsp;·&nbsp; **[Download the APK](https://github.com/Lyrewa/textreader/releases/latest/download/TextReader.apk)**

## TextReader, an e-book reader for Android

<a href="https://lyrewa.github.io/textreader/"><img src="assets/reader.webp" width="100%" alt="Four TextReader screens: a page with a highlighted paragraph, translation settings, reading statistics, and the black-and-white e-ink mode"></a>

- **Seven formats.** EPUB, FB2, PDF, HTML, TXT, and CBZ and CBR comics.
- **Translation without internet.** More than 50 languages on the phone itself, or AI translation with your own OpenAI, Gemini or Anthropic key.
- **Its own page engine.** The first page appears right away while the rest is laid out in the background. Your place survives a font change.
- **E-ink mode.** It recognises Onyx BOOX, PocketBook, Bigme and Meebook, then turns off colour and animation and uses the page buttons.

Built with Kotlin, Jetpack Compose, Material 3, CameraX and ML Kit.

## Telegram bots

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/bot-video.webp" width="100%" alt="Chat with the video bot: quality buttons with file sizes, then the finished video">
<h3>Video downloader</h3>
<p>Send a link, pick a quality or audio only, and the video arrives in the chat. A self-hosted Bot API server raises the file limit to 2 GB.</p>
<p><sub>Python, aiogram, yt-dlp, ffmpeg, SQLite</sub></p>
</td>
<td width="50%" valign="top">
<img src="assets/bot-convert.webp" width="100%" alt="Chat with the converter bot: format buttons for a DOCX file, then the finished PDF">
<h3>File converter</h3>
<p>Converts documents, spreadsheets, slides, images, audio and video, and merges several files into one PDF. Every file is opened in a sandbox.</p>
<p><sub>Python, aiogram, LibreOffice, ffmpeg</sub></p>
</td>
</tr>
</table>

The source code of these projects is private. The websites above show how they work.
