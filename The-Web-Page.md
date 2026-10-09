# The Web Page

An optional page for watching runs and adding, uploading and editing comics without touching a file.

Start it with `python update_comics.py "D:/Comics" --web 8080` (add `--schedule 03:30` as usual) and open
`http://localhost:8080/` or the NAS's address. Without `--schedule` the updater stays running and does only
what the page or an `update-now` file asks.

**Security:** no login unless `MIRROR_WEB_PASSWORD` is set (any username). Otherwise anyone reaching the
port can start scrapes, so keep it off the internet. Actions accept only JSON, so other sites cannot
trigger them.

## Watching

- **Running now:** each comic in the current job, pages gained, time taken, its scraper's last line.
  **Stop** kills the job; saved pages are kept and the metadata resumes from there.
- **Queued:** waiting jobs, each removable. The page, the schedule and `update-now` all share this one
  queue, so runs never collide.
- **Log:** live output; lost on restart. **Recent:** the last week's jobs, restarts included, kept in
  `config/recent.json`.
- **Library:** every comic, its page count and how its last run ended. Filter by name or wildcard
  (`Uncompressed/SomeAuthor/*`), then update the checked comics, all shown, or one from its row. **Up to
  date** means the last run reached the comic's end; a primed comic reads *primed, waiting for its first
  update*, with a count of those beside the totals.

## Add comics

One row per comic. Both folders are inside the ones named in Settings:

| Pages folder | Archive | First page |
| --- | --- | --- |
| `SomeAuthor/TheirComic` | `SomeAuthor/TheirComic.cbz` | `https://example.com/theircomic/issue-1-cover` |
| `MyComic` | `MyComic/MyComic.cbz` | `https://example.com/comic/first-page` |

- **Archive blank:** beside its siblings in a group folder, else in a folder of its own (some readers
  dislike loose archives in a root folder). **Paste a list** to fill rows, split on `|`, tabs or spaces.
- **Make cbz:** whether the comic keeps archives at all (one per chapter if it has chapters, else one).
  Off, pages and chapters are still kept and nothing is written until it is turned back on.
- **Chapter list** (optional): the comic's archive page. The comic is chaptered as soon as it is scraped,
  from the index the scrape keeps, and the single archive is given up once every page is in a chapter.
- **Cut every** N pages: parts of that size from the first scrape, no walk (see
  [Every so many pages](Chapters#every-so-many-pages)). A primed comic remembers it and the update that
  fetches the rest writes the parts. A row's own chapter list wins.
- **Prime only:** save just the first page. A full scrape has no time limit; a stalled page still ends by
  itself and anything can be stopped.

Options apply to every row, so add comics needing different options in separate batches. A folder that is
already a comic is refused.

## Upload a comic

Upload a `.zip` or `.cbz` of a comic's pages (zip a folder first). It streams to disk with progress, so
gigabytes are fine, then is inspected without unpacking: page count, numbering, and any
`mirror_metadata.json`. A card then says where it goes:

- **Adopted before** (it carries metadata): goes in as it came, `output` changed to where you put it. Its
  page index never comes along: copy it into the config folder's `index` by hand, or it is walked when its
  chapters are next worked out.
- **Not adopted yet:** the card asks what [`adopt_comic.py`](Adopting-Comics) would: last page held (or
  first not held) or *ended*, whether and from where to number new pages (prefilled), and *cut every*.
- A `.cbz` can go in as **loose pages** to keep scraping, or stay **this archive, as it is** on the shelf.

It goes in by a queued job, never into a folder being scraped. An existing comic of that name is replaced
only if you tick *replace*, and is moved into a `.replaced` folder, not deleted. Pages in several folders
inside the zip, or paths escaping it, are refused; files that are neither pages nor metadata are left out,
and the card says so. Uploads wait in `.uploads` at the library root until put in or discarded.

## Edit

**Edit** shows a comic's settings (next start page, page number, archive path, scrape options, ended)
beside pages held, last file saved, where and why the last run stopped, and recent runs. Point a comic
stuck on a broken page at the next one and press **Save and update now**. A comic being scraped cannot be
edited; a save is refused if the file changed since opening; every change is logged in `history.edits`.

**Chaptering a library comic:** set its **chapter list** to the archive page (walked once if there is no
index; the single archive goes once every page is placed), or leave it blank to read chapters from the page
addresses (`/comic/issue-4-page-7`), or blank with **Or cut every** N
([details](Chapters#every-so-many-pages)); then press **Work out chapters**.

**Chapter boundaries** lists chapters by the title of their first page. Rename one, move its start, mark it
*not a chapter*, add one by page number and name, or insert a skipped page
([details](Page-Index-and-Alignment#a-page-the-comics-own-links-skip)). A walked comic offers its own pages
to pick from; an unwalked one takes a number or address. Each change is a lasting
[correction](Chapters#putting-a-boundary-right-by-hand).

**Settings** edits `config/ComicScraper.json` ([[Settings and Metadata]]), marking values fixed on the
command line, which win. **Element paths** edits and checks the XPaths ([[Element Paths]]). The page is plain files in `web_page/` (`index.html`, `css/`, `js/`), no build step, read on every load.
