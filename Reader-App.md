# Reader App

The [[Reader]] in a window of its own, without a browser around it. It uses the web engine your system
already has (WebView2 on Windows, WebKitGTK on Linux), so nothing the size of a browser is installed with
it. It can read a library on the same computer, or open a reader running elsewhere, such as the one on
your NAS.

There is no installer yet: for now it runs from a copy of the repository.

## What you need

- Python 3.11 or newer
- Node.js, once, to build the reader's web page
- **Windows:** nothing else. WebView2 comes with Windows 11 (and with Edge on Windows 10)
- **Linux:** WebKitGTK and GStreamer from your distribution, which also plays the video pages:
  - Alpine: `apk add python3 py3-fastapi py3-uvicorn py3-pillow py3-gobject3 webkit2gtk-4.1 gst-plugins-good gst-plugins-bad gst-libav`
  - Debian / Ubuntu: `apt install python3-venv python3-gi gir1.2-webkit2-4.1 gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-libav`

## Setting it up

From the repository's `reader/` folder:

1. Build the web page: `cd web`, then `npm ci` and `npm run build`, then `cd ..`.
2. Make a virtual environment and install what the app needs:
   - Windows: `python -m venv .venv`, then `.venv\Scripts\pip install -r requirements-desktop.txt`
   - Linux: `python3 -m venv --system-site-packages .venv`, then `.venv/bin/pip install pywebview`
     (the rest comes from the distribution's packages above; on Debian, also
     `.venv/bin/pip install fastapi uvicorn pillow`, since its own are too old)
3. Start it: `.venv/bin/python -m comicreader.window` (`.venv\Scripts\python` on Windows).

The first time, it opens on its settings:

- **A library on this computer:** the folder holding `Uncompressed/` and your archive folders, or any folder
  of archives. The app runs the reader itself, reachable only from this computer, so it needs no password.
- **A reader running elsewhere:** its address, such as `http://my-nas:8082/`.

**Ctrl+,** opens the settings again from anywhere in the app. They're kept in `%APPDATA%\ZornCoMix Reader\`
on Windows and `~/.config/zcm-reader/` on Linux. Your places and covers for a library on this computer are
kept apart from the library, in `%LOCALAPPDATA%\ZornCoMix Reader\` or `~/.local/share/zcm-reader/`, one
folder for each library.

## Starting it other ways

| Option | |
| --- | --- |
| `--settings` | Open on the settings first |
| `--library <folder>` | Read this library, for this window only (not saved): a test library beside your usual one |
| `--address <address>` | Open the reader at this address, for this window only (not saved) |
| `--no-window` | Run only the reader, at `http://127.0.0.1:8082/`, for a browser on this computer to open |
| `--port <number>` | The port for `--no-window` |

A window opened with `--library` or `--address` names it in its title, so you can tell the two apart.

## Flash

The reader plays Flash with Ruffle inside the page, in the app as in a browser. A few older Linux machines
(32-bit ARM) have a web engine that can't run it; for those, the settings take a **Flash player**: a native
Ruffle program, which then opens every Flash page in its own window.

## Links and keys

**Open link** and **Open flash file** open in your usual browser. On Linux the app adds **Alt+←** and
**Alt+→** (and a keyboard's own back and forward keys) to go back and forward, as a browser would.

On a slow computer, a browser or flash player can take a while to appear. The settings file can name a
command to run as each is handed on, for example to show an "Opening …" notice. It's `announce` in
`settings.json`, one command for links and one for flash, each given what is opening as its last argument
(the link's site, or `Flash`):

```json
"announce": {
  "link": ["/home/me/.local/bin/opening", "--app-id", "firefox-esr"],
  "flash": ["/home/me/.local/bin/opening", "--app-id", "rs.ruffle.Ruffle"]
}
```

## Its output on Linux

On Linux every line the app writes starts with the date and time, the web engine's own messages
included, so a log of it can be read beside the system's. Once a minute it also writes how much memory it
and the web engine take, how much the computer has left, and which comic and page are open:

```text
2026-12-09 06:16:47 ZornCoMix Reader: memory: python 117 MB, WebKitNetworkPr 67 MB, WebKitWebProces 167 MB (351 MB in all); 1080 MB available, swap 0 MB of 3003 MB used; reading MyComic page 5 (#/read/e43a744f3f0b/5)
```

To keep it, start the app with its output sent to a file, for example
`python -m comicreader.window >>~/zcm-reader.log 2>&1`. If the window ever stops answering, the last
lines show what it was doing and whether the computer was running out of memory.

### The web engine's memory

On Linux the app keeps the web engine to a quarter of the computer's memory, so a long read on a small
laptop doesn't grow until the computer has to swap. From half of that it lets go of pictures of pages
already passed, and harder from 80%; it never closes the page. It says so as it starts:

```text
2026-12-10 18:53:17 ZornCoMix Reader: WebKit's memory limit 500 MB, freeing its caches from 250 MB, harder from 400 MB
```

A page turned back to after that may take a moment longer to show, while its picture is loaded again.

## Chromebooks

Use the reader in Chrome instead (see [installing it as an app](Setting-up-the-Reader#installing-it-as-an-app)):
on a Chromebook's Linux, this app's window is drawn without the graphics chip and is too slow. For a library
inside the Chromebook's Linux, run the app there with `--no-window` and open `http://localhost:8082/` in Chrome.
