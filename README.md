English · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md)

# Weverse DM Archiver (UNIS Exclusive)

> **UNIS DM closed on 2 October 2026, but it is not too late.** Old messages, photos, videos and
> voice notes can still be archived. Using a version older than 1.8.0? Get the
> [latest download](https://github.com/Hauitsu/weverse-dm-archiver/releases/latest/download/weverse-dm-archiver.zip) -
> older versions can lose your login.

![Weverse DM Archiver - your Weverse DMs, saved as a page that opens offline](assets/01-hero.svg)

Save your Weverse DMs to your own computer as a page you can open any time: offline, in any
browser, with every message, photo, video and voice note in the order they were sent.

- **Nothing to install.** Node.js and ffmpeg come inside the download.
- **Nothing is uploaded.** No account, no tracking. You end up with plain files on your own disk.
- **Free and open source** (MIT). Runs on Windows 10 and 11.

## Quick start

![Steps: double-click START.bat, pick rooms, press Start, log in, open the DM](assets/02-how-it-works.svg)

1. **Download** [the zip](https://github.com/Hauitsu/weverse-dm-archiver/releases/latest/download/weverse-dm-archiver.zip)
   and unzip it into a folder of your own, such as `D:\weverse-archive`. The archive is saved
   inside that folder, so avoid `Program Files` - Desktop, Documents or another drive are fine.
2. **Double-click `START.bat`.** The tool's page opens in your browser. A small console window
   opens too: leave it open, because closing it stops the tool.
3. **Choose your rooms and press Start**, then confirm the short popup.
4. **Log in to Weverse** in the new browser window that opens. If a cookie bar appears, click
   **Accept** first, or the login may not stick. Then go back to the tool's page and press
   **I'm logged in - continue**. You press it on every run, even if you are still logged in.
5. **Wait.** A full room takes a while. When it is done, press **Open DM** to read it.

You can press **Stop**, or close everything, at any time. Each page is saved as it arrives, so the
next run picks up where the last one stopped.

### Trouble logging in?

- **Keep the login window open.** If you close it, a new one opens and you have to log in again.
- **The tool says you are not logged in?** Log in again in that same window and press the button
  again.
- **Still stuck?** Press **Stop**, open **Advanced**, pick another browser and press **Start**
  again. You will log in again in the new browser; your Google account is not affected.

## What you get

![One run leaves a private page, a public page, the media files and a share zip](assets/03-what-you-get.svg)

- **The whole conversation as one page.** Both sides, with photos, videos and voice notes where
  they were sent, and times in your own time zone. Double-click it to open; no internet needed.
- **A copy that is safe to share.** Only the artist's messages, with your nickname replaced
  everywhere - even where the artist typed it.
- **A zip of that copy**, so you can send a room as one file.
- **A text version and a data version** (Markdown and JSONL), if you want them.

Everything is saved inside the tool's folder.

![The archive page in the light theme](assets/preview-light.png)

![The same archive page in the dark theme](assets/preview-dark.png)

![Features in every room page: date jump, translation, days together, message options, media, themes](assets/07-same-in-every-room.svg)

In the page you can jump to any month, switch between the original text and the English
translation, browse every photo and video in a gallery, bookmark messages, and choose a light or
dark theme.

## Is it safe?

![The private copy keeps both sides; the shareable copy keeps the artist side and hides your nickname](assets/05-private-public.svg)

- **It only reads.** It never posts, deletes, reacts or follows.
- **It is slow on purpose.** One room at a time, 1.5-3 seconds between pages. If Weverse says
  "too many requests", it stops instead of trying harder.
- **It uses its own browser window**, separate from the one you normally use. Your login is never
  saved to a file or a log.
- **Nothing leaves your computer.** What you do with the files is up to you.

No tool can promise zero risk. The [FAQ](docs/FAQ.md) gives the honest answer, and what to do if
you are nervous.

## Good to know

- **Disk space:** about 2.5 GB per room, almost all of it photos and video. A real 18-month room
  came to 9,574 messages and 1,478 media files. To make a smaller share zip, choose
  **Low quality** in the room's **Share** popup; your archive keeps the originals.
- **Only your own rooms.** It reads what your account can already see, and gets around no
  membership or payment.
- **Bookmarks live in your browser.** Use **Export JSON** in the page's bookmark tab to keep a
  copy.
- **Moving the archive:** copy the whole tool folder. The page needs the media files next to it.
- **Not affiliated** with Weverse or HYBE. This is an unofficial fan tool.

## More help

- [Quick start, in detail](docs/QUICK-START.md) - every step, option and error message
- [FAQ](docs/FAQ.md) - account safety, file sizes, sharing, time zones
- [Technical notes](docs/TECHNICAL.md) - how it works, the command line, the files it writes,
  macOS and Linux
- [Roadmap](docs/ROADMAP.md) - what is done and what is planned

## Contributing

Room ids for other groups, translations of the tool and bug reports are welcome. **Testers on macOS
and Linux are wanted most**: the tool has only ever run on Windows. See
[Technical notes](docs/TECHNICAL.md#macos-and-linux) for how to try it and what to report.

## License

MIT - see `LICENSE`.
