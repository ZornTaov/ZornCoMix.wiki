# Settings and Metadata

The setup-wide `config/ComicScraper.json`, and each comic's `mirror_metadata.json`, its single source of truth.

## The config folder

`config/` beside the scripts (not in the library, so it survives the library moving) holds
`ComicScraper.json`, `element_paths.json` ([[Element Paths]]), `index/` ([[Page Index and Alignment]]) and
`recent.json` (the web page's Recent list). `--config FOLDER` moves it for `update_comics.py`, and
`MIRROR_CONFIG` for `mirror_base.py` alone.

## ComicScraper.json

A JSON object; every key optional. The command line wins, and the web page's **Updater settings** edits it.
Re-read before every run, except `schedule`, read once when the waiting loop starts.

| Key | Default | Meaning |
| --- | --- | --- |
| `pages_folder`, `cbz_folder` | `Uncompressed`, the library's | Where **Add comics** puts pages and archives, so a row just says `MyComic`. `cbz_folder` is the default shelf; left blank it is whichever of `CBZs` and `Webcomics` the library has, or `Webcomics` for a new one ([Library Layout](Library-Layout)). |
| `shelves` | none | Other shelves beside the default, as a folder under `Uncompressed` to the shelf its comics' archives go on: `{"Manga": "Manga", "Comic": "Shelves/Comic"}`. See [below](#shelves). |
| `jobs` | 1 | Comics updated at once. |
| `timeout` | 1800 | Seconds before a comic is killed. A comic being added, or updated by itself from the web page, has no limit. |
| `progress` | 60 | Seconds between progress reports; 0 is off. |
| `max_depth` | 5 | How deep to look for comics. |
| `schedule` | none | Daily update time, `HH:MM`. |
| `user_agent` | a current Chrome's | The User-Agent images and chapter pages are fetched under. A site that drops the connection on every image (`Remote end closed connection without response`) is often refusing the name. A comic's own `user_agent` beats it. The scrape's browser keeps its own name either way. |
| `pack_chapters` | true | Rewrite chapter archives after an update ([details](Chapters#keeping-chapters-current)). |
| `refresh_chapters` | true | Re-read a chaptered comic's chapter list after an update. |
| `add_defaults` | `prime` false, `prefix` false, `increment` 1, `javascript` false, `waittime` 0, `cbz` true, `direction_check` true, `multi_page` true | What the add form starts with. |

### Shelves

A shelf is a folder of archives that another reader can take as a library of its own: webcomics on one,
manga on another. Every shelf sits inside the one library, so the containers still mount only the library
folder, and a reader that mounts the library's folder once can be pointed at each shelf inside it.

```text
Library/
  Uncompressed/
    MyComic/              → Webcomics/MyComic/MyComic.cbz
    Manga/SomeSeries/     → Manga/SomeSeries/SomeSeries.cbz
  Webcomics/              the default shelf, cbz_folder (CBZs/ in a library made before)
  Manga/                  a shelf named in shelves
```

A comic is on a shelf when its pages are in that shelf's folder under `Uncompressed`. A comic straight
under `Uncompressed` that happens to be called `Manga` is still a comic on the default shelf.

- Name shelves in **Updater settings** (its Library tab), one per line. `Manga` means pages in `Uncompressed/Manga/` and archives in
  `Manga/`. To use a different archive folder, write both: `Comic = Shelves/Comic` sends
  `Uncompressed/Comic/` to `Shelves/Comic/`. A shelf is refused when its folder under `Uncompressed` already holds comics whose
  archives are somewhere else, since their next archive would be written a second time on the new shelf.
  Move those first.
- **Add comics** has a **Shelf** picker once one is named, and a plugin can have its own shelf to start on
  ([Scraper Plugins](Scraper-Plugins#a-plugins-shelf)).
- **Move to another folder** offers every shelf's folders, so a comic already in the library is moved onto
  one whole, its archives renamed rather than packed again.
- A comic on a shelf other than the default always has its archive, or its chapter folder, written in its
  settings. The reader has none of the updater's settings and would look on the default shelf otherwise.

## mirror_metadata.json

In each comic's folder and packed into its archive; plain JSON, made for hand editing:

```json
{
  "schema": 2,
  "settings": {
    "url": "https://example.com/comic/412", "output": "Uncompressed/MyComic",
    "cbz_path": "Webcomics/MyComic.cbz", "increment": 412, "prefix": true, "javascript": false,
    "firefox": false, "waittime": 0, "cbz": true, "direction_check": true, "multi_page": true,
    "ended": false
  },
  "state":   { "page_count": 412, "image_xpath": "...", "completed": false },
  "history": { "first_page_url": "...", "runs": [ ... ] }
}
```

- **`settings` is the only part you edit, and the only part that decides anything.** Each run builds its
  command from it, so setting `prefix` to `true` is all it takes. Every key is written, defaults included,
  except `cookies`, which only a comic behind an age gate has: `"cookies": {"AGE_CONFIRMED": "yes"}`, sent
  with everything that reads its site. See [Sites with an age gate](Element-Paths#sites-with-an-age-gate).
  Likewise `user_agent`, which only a comic whose site refuses the library's `user_agent` has: the name its
  images and chapter pages are fetched under instead. And `placeholders`, a list of the pictures a site shows
  where a page will be once it is out, never saved ([Pages not out yet](Element-Paths#pages-not-out-yet)).
- **`state` and `history`** are what the scraper learned and did, rewritten each run. Web page edits are
  logged in `history.edits`; chapter corrections live in `chapters.fixes`. `state.image_xpath` and
  `state.next_xpath` are the paths it found the comic by, tried first next time; edit them in the web page's
  **Advanced settings** rather than here. Each time the comic was taken back to an earlier page is in
  `history.rewinds`, with the files that were set aside.
- **`info`** (optional) is what you say the comic is, for its `ComicInfo.xml`: `title`, `series`, `summary`,
  `year`, `writer`, `penciller`, `genre`, `tags` and `web`, and any other schema tag by its ComicInfo name
  (`"Publisher": "SomePublisher"`, `"Manga": "YesAndRightToLeft"`, `"Volume": 2`). Anything said here wins
  over what a plugin's downloader said and what the scraper works out (the folder name as title and series,
  the site's front page as `web`), and every run and pack carries it into the archives. Leave a key out to
  keep the worked-out value. A value the schema would refuse - a year or volume that isn't a whole number, a
  reading direction not on its list - is dropped. The **ComicInfo** tab of a comic's editor on the web page edits this block.
- **`page_fixes`** (optional) is which file is which page, said by hand where lining the comic up cannot
  settle it: `{"what": "pin", "url": "...", "file": "1428.jpg"}`, `{"what": "drop", "url": "..."}` or
  `{"what": "stray", "file": "found.png", "after": "..."}`, each with when it was `made` and an optional
  `note`. Every scrape carries it and every alignment uses it. **Pages** on the web page, or
  `chapters.py pagefix`, edit it ([details](Page-Index-and-Alignment#saying-which-file-is-which-page)).
- **`ended`** is yours; a scrape never sets it. `state.completed` only means that run reached the latest
  page. See [[Notes and Limits]].
- `output` and `cbz_path` are relative to the library root, and `output` self-corrects when a comic is moved.

See a comic's actual command: `python update_comics.py "D:/Comics" --only MyComic --dry-run`.
