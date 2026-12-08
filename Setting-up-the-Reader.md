# Setting up the Reader

Running the [[Reader]] with Docker, its settings, and installing it as an app on a phone or computer.

## Running it

The image is `ghcr.io/zorntaov/zcm-reader`, published with the updater's (see [[Docker]] for tags and
updating; it was `comic-reader` before, which stopped at v1.2.0, and moves the same way as described under
[moving from comics-updater](Docker#moving-from-comics-updater)).

1. Download [`reader/docker-compose.yml`](https://github.com/ZornTaov/ZornCoMix/blob/main/reader/docker-compose.yml).
2. Beside it, make a `.env` file with at least `LIBRARY` and `READER_DATA_DIR` (below).
3. Run `docker compose up -d`, and open `http://<host>:8082/`.

| Variable | |
| --- | --- |
| `LIBRARY` | The library root, holding `Uncompressed/` and the archive folders (`Webcomics/`, or `CBZs/` in a library made before, and any other shelves). Mounted read-write so ComicInfo edits and covers can be saved; add `:ro` to the mount to keep it read-only |
| `READER_DATA_DIR` | An empty folder for the reader's progress, settings and covers |
| `READER_PASSWORD` | Optional. The browser asks for it, with any user name |
| `READER_PORT` | Default `8082` |
| `READER_SCAN_MINUTES` | How often the library is looked over, default `15`. A comic found moved or renamed brings the next scan forward |
| `READER_USER` | Default `1001:100`, the library's owner |
| `READER_LOG_LEVEL` | Default `warning`. `info` adds every request, for chasing a fault |

**Check it started:** `docker compose logs -f` shows the port, library, data folder, whether there's a
password, and how many comics the first scan found. A first scan that finds none usually means the
library is mounted at the wrong path, or `READER_USER` can't read it.

**Building it yourself:** from the repo root run `docker build -f reader/Dockerfile -t zcm-reader:local .`
(only Docker is needed; the web page is built inside), then put that tag in the compose file's `image:`.

## Installing it as an app

The reader can be installed like an app, with its own icon and no browser address bar. It's still your
reader server underneath: nothing is downloaded for offline reading. On Windows and Linux there is also the
[[Reader App]], a window of its own that can read a library on the computer itself.

**First, serve it over HTTPS.** Put a TLS reverse proxy in front of the reader's port, with a certificate
the device trusts, at the root of its own address (not under a path like `/reader/`). A plain `http://`
address works for reading in a browser, but phones won't install it.

| Device | How |
| --- | --- |
| **Android** (Chrome or Edge) | Open the reader in a normal tab and sign in. **⋮ → Install app** (choose **Install**, not *Create shortcut*). Open it from the new icon |
| **iPhone / iPad** (Safari) | **Share → Add to Home Screen**, with **Open as Web App** on. Open it from the new icon |
| **Windows, Linux, macOS** (Chrome or Edge) | The install icon in the address bar, or the browser's **Install** menu item |
| **macOS** (Safari, Sonoma or newer) | **File → Add to Dock** |

Opened from its icon, it runs full screen. Opened in a browser tab, it doesn't; the reader's **Full
screen** button is a lighter alternative there.

### If it won't install

- **Only a shortcut, or no install option on Android:** the browser couldn't fetch the reader's
  `manifest.webmanifest` and icons. Check they come back as themselves, not a login page (Chrome DevTools,
  **Application → Manifest**).
- **Behind Cloudflare Access:** Chrome on Android may not send your Access login with that request and get
  a login page instead, even while reading works. Safari on iOS does send it. Don't turn protection off to
  get around it.
- **`READER_PASSWORD` is fine:** the manifest and icons are the only things it leaves open, so the system
  can fetch them. A proxy in front still asks for its own login.
- **A shortcut from an earlier try** that opens a browser tab: remove it and install again.
- **After an update to the reader's icons or name:** recreate the container, reload the reader, then
  install again. A home-screen icon may not change until the app is removed and added again.

## Developing

```sh
cd reader
pip install -r requirements-dev.txt
python -m pytest            # the server, offline, a few seconds
cd web && npm install
npm test                    # spreads, taps, keys, shelves, the help
npm run dev                 # the page, against: READER_LIBRARY=... python -m comicreader
```

The reader's tests run apart from the updater's. `reader/tests/test_contract.py` checks what the reader
relies on `comiclib` for, so run it after changing `comiclib`.
