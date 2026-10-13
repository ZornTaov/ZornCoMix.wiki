# Docker

Running the updater in a container, its environment variables, and running edited scripts without rebuilding.

The image pins Chromium and a matching ChromeDriver together and carries the scripts, so it needs only your
library and a settings folder mounted.

```sh
docker build -t comics-updater:1.0 .
docker compose up -d
docker compose logs -f
```

The build is separate, and `docker-compose.yml` has no `build:` key, because QNAP Container Station tries
to build from a context it lacks and leaves a useless second image.

## Before the first run: edit `docker-compose.yml`

| Setting | What to set |
| --- | --- |
| `volumes` | Your library as `/library`, and a settings folder as `/app/config` (holds `ComicScraper.json`, element paths, `index/`; without it they are lost when the container is recreated). |
| `TZ` | **Required**, or the schedule runs on UTC. |
| `user` | The library folder's owner (`ls -n`), so pages are not owned by root. |
| `command` | Schedule and jobs; see [[Running Unattended]]. Keep `restart: unless-stopped` for [restart files](Running-Unattended#restarting-without-reaching-the-container). |

On QNAP, set memory limits in Container Station's Advanced Settings (it rejects `mem_limit`). A build failing
on a home-directory permission error: `HOME=/tmp DOCKER_CONFIG=/tmp/.docker docker build ...`. Rebuilding an
existing tag leaves `<none>` images; `docker image prune` clears them.

## Environment variables

Not flags on purpose, so they never get baked into a comic's saved command.

| Variable | Effect |
| --- | --- |
| `MIRROR_BROWSER_BINARY`, `MIRROR_DRIVER_BINARY`, `MIRROR_BROWSER_ARGS` | Browser, driver and arguments; how the container points Selenium at its Chromium. |
| `MIRROR_PAGE_TIMEOUT` | Seconds a page may load; default 60. Selenium has no limit, so without it one page can stall the queue. |
| `MIRROR_BROWSER_IMAGES` | `1` lets the browser load images. Off, since images are fetched with `requests`; for debugging only. |
| `MIRROR_WEB_PASSWORD` | Password for [[The Web Page]]. |
| `MIRROR_CONFIG`, `MIRROR_ELEMENTS` | The settings folder and element-path file; see [[Settings and Metadata]]. |
| `MIRROR_LOGS` | Where each comic's output from an update is kept; default `logs/` beside the settings folder. In an image without the scripts mounted, point it at a mounted folder to keep the logs across a recreate. |

## Changing the scripts without rebuilding

Uncomment the compose file's last volume to run the scripts from the share instead of the image:

```yaml
      - /share/Container/ComicScraper:/app
```

The mount replaces `/app`, so the folder must hold the five `.py` scripts, `web_page/`, `comiclib/` and a
writable `config/` (drop the separate settings volume). **An empty or missing folder mounts an empty `/app`
and nothing starts**; check before switching. To go back, comment it out and restore the settings volume.

| Changed | Needs |
| --- | --- |
| `mirror_base.py`, `chapters.py`, `adopt_comic.py` | Nothing; each run starts them afresh, so even a run in progress picks up the change for comics not reached yet. |
| `web_page/`, settings, element paths, a newly adopted comic | Nothing; read on each page load or each run. |
| `update_comics.py`, `web_ui.py`, `comiclib/` | A container restart (Container Station's button, or a `restart.txt` in the library root). |

The image then only carries Python, Chromium and ChromeDriver, and needs rebuilding only when those or
`requirements.txt` change.
