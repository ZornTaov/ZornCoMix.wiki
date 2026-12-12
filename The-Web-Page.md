# The Web Page

An optional page for watching runs and adding, uploading and editing comics without touching a file.

![The web page: a comic being scraped with two updates queued behind it, the library, the add form and an upload waiting to go in](images/web-overview.png)

Start it with `python update_comics.py "D:/Comics" --web 8080` (add `--schedule 03:30` as usual) and open
`http://localhost:8080/` or the NAS's address. Without `--schedule` the updater stays running and does only
what the page or an `update-now` file asks.

**Security:** no login unless `MIRROR_WEB_PASSWORD` is set (any username). Otherwise anyone reaching the
port can start scrapes, so keep it off the internet. Actions accept only JSON, so other sites cannot
trigger them. Installing a plugin runs its code, so the **Plugins** tab of **Updater settings** installs only behind a password,
unless `MIRROR_ALLOW_PLUGIN_INSTALLS=yes` is set (see [[Scraper Plugins]]).

## Watching

- **Running now:** each comic in the current job, pages gained, time taken, its scraper's last line.
  After a chaptered comic's scrape - an update's, or a new comic's added with a chapter list or a size to
  cut it at - its chapter steps show there too as they go: the pages lined up, the chapter list read
  again, the archives written. The log says when each starts and how long it took.
  A [plugin](Scraper-Plugins)'s program fetches into a folder of its own, taken into the comic once it ends:
  until then its loose pages are counted as they arrive, and whole chapters show as *3 chapters waiting*.
  **Stop** kills the job; saved pages are kept and the metadata resumes from there.
- **Queued:** waiting jobs, each removable. The page, the schedule and `update-now` all share this one
  queue, so runs never collide.

  ![Running now: one comic being scraped, thirteen pages in, with two updates queued](images/web-running.png)

- **Log:** live output; lost on restart. **Recent:** the last week's jobs, restarts included, kept in
  `config/recent.json`.
- **A comic's own log:** the log above is the updater's summary, one line per comic. Everything the comic
  itself said - the scraper's or a plugin's program's every line, then its chapter steps - is kept a file
  per run in `logs/` beside the config folder (`/app/logs` in the container), for a week. The **log** link
  beside a comic in Running now and Recent opens that run as text, and a run still going shows what it has
  said so far. A progress bar is kept once, as it was last drawn.

  ![The log, following a page check and a scrape](images/web-log.png)
  ![Recent: a batch of new comics with one failure, a prime, two checks, a stopped scrape](images/web-recent.png)

- **Library:** every comic, its page count and how its last run ended. Filter by name or wildcard
  (`Uncompressed/SomeAuthor/*`), then update the checked comics, all shown, or one from its row. **Up to
  date** means the last run reached the comic's end; a primed comic reads *primed, waiting for its first
  update*, with a count of those beside the totals. A comic updated by itself has no time limit, so one with
  a lot to catch up on gets there in one run, with the other jobs waiting behind it; **Stop** still ends it.
  Several at once, and the daily update, keep the limit for each comic.

  ![The library with ended comics shown: up to date, primed, incomplete, a failed download, and one ended](images/web-library.png)

## Add comics

One panel per comic: its two folders, then its first page and chapter list. Both folders are inside the
ones named in Settings:

| Pages folder | Archive | First page |
| --- | --- | --- |
| `SomeAuthor/TheirComic` | `SomeAuthor/TheirComic.cbz` | `https://example.com/theircomic/issue-1-cover` |
| `MyComic` | `MyComic/MyComic.cbz` | `https://example.com/comic/first-page` |

![Add comics with four comics filled in, one with a chapter list, and number pages ticked](images/web-add-comics.png)

- **Shelf**, shown once Settings name another shelf: the rows go in that shelf's folder under
  `Uncompressed` and their archives on that shelf ([Shelves](Settings-and-Metadata#shelves)). A plugin
  picked as the scraper starts on its own shelf.
- **Archive blank:** beside its siblings in a group folder, else in a folder of its own (some readers
  dislike loose archives in a root folder). **Paste a list** to fill rows, split on `|`, tabs or spaces.
- **Make cbz:** whether the comic keeps archives at all (one per chapter if it has chapters, else one).
  Off, pages and chapters are still kept and nothing is written until it is turned back on.
- **Chapter list** (optional): the comic's archive page. The comic is chaptered as soon as it is scraped,
  from the index the scrape keeps, and the single archive is given up once every page is in a chapter.
- **Cut every** N pages: parts of that size from the first scrape, no walk (see
  [Every so many pages](Chapters#every-so-many-pages)). A primed comic remembers it and the update that
  fetches the rest writes the parts. A row's own chapter list wins.
- **A chapter each address:** for a comic that puts a whole episode on one page as a scroll of images, each
  episode its own archive, named from its page's title (see
  [A chapter at each address](Chapters#a-chapter-at-each-address)). Not with *cut every*; a row's own
  chapter list wins.
- **Prime only:** save just the first page. A full scrape has no time limit; a stalled page still ends by
  itself and anything can be stopped.
- **Scraper** (shown once a [plugin](Scraper-Plugins) is installed): another downloader to scrape these
  comics with. The built-in options give way to the plugin's own settings, shared by every row; there is no
  chapter list, since its chapters come from it. A plugin comic's Edit shows its plugin's settings in place
  of the built-in scraper's, and the Library names its plugin beside it.

Options apply to every row, so add comics needing different options in separate batches. A folder that is
already a comic is refused.

**Check chapter list** (at the top of Add comics, and as **Check it** on a comic's **Chapters** tab) reads an archive page and says what it would be
read as: how many chapters, what each is called and where it starts. It downloads, walks and saves
nothing, so it is the cheap way to find out whether a page is usable before giving it to a comic.

![Check chapter list reading an archive page as three chapters of eight pages](images/web-check-chapter-list.png)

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

![An uploaded zip of sixty unnumbered pages, not adopted yet, asking where the comic is up to](images/web-upload.png)

It goes in by a queued job, never into a folder being scraped. An existing comic of that name is replaced
only if you tick *replace*, and is moved into a `.replaced` folder, not deleted. Pages in several folders
inside the zip, or paths escaping it, are refused; files that are neither pages nor metadata are left out,
and the card says so. Uploads wait in `.uploads` at the library root until put in or discarded.

## Edit

**Edit** opens a comic's editor, in five tabs; each reads what it needs the first time it is shown, and the
buttons at the foot are the tab's own:

- **Settings**: pages held, last file saved, where and why the last run stopped, and the everyday settings -
  next start page, page number, the wait before next, javascript, firefox, make cbz, and ended. Point a comic
  stuck on a broken page at the next one and press **Save and update now**.
- **Chapters**: the chapter list, **Or cut every** or **Or a chapter at each address**, **Work out
  chapters**, and where each chapter starts
  ([below](#chaptering)).
- **Pages**: which file is which page, **Walk it again**, **Number the files**, and **Go back to an earlier
  page** ([below](#pages)).
- **ComicInfo**: what the comic's archives say it is ([below](#comicinfo)).
- **History**: its recent runs, a link to each of the week's updates of it in full (those that found nothing
  new included), and its edits. **Undo** beside a run takes the comic back to where that run started
  ([below](#going-back-to-an-earlier-page)).

![The History tab with one run and its log](images/web-edit-history.png)

A plugin's comic has no Chapters or Pages tab, since its plugin's runs number its pages.

![The Settings tab of a comic chaptered from its archive page](images/web-edit.png)

Folded away under **Advanced settings** is everything that, set wrongly, can save the wrong pages, number them
wrongly or put the comic somewhere else: the archive path; **number pages**, **direction check** and
**several pages an address**; the cookies a site with an age gate wants ([Sites with an age gate](Element-Paths#sites-with-an-age-gate));
the **Image path** and **Next path** it remembers having found its pages by ([below](#putting-a-comics-paths-right));
a User-Agent of its own for a site that refuses the library's; the pictures it shows for a page not out yet
([Pages not out yet](Element-Paths#pages-not-out-yet)); and [**Move or rename**](#moving-or-renaming-a-comic). It opens by itself for
a comic with cookies, a User-Agent or pictures not out yet of its own.

A comic being scraped cannot be edited; a save is refused if the file changed since opening; every change is
logged in `history.edits`.

### Putting a comic's paths right

An update tries the image and next paths it remembers before any list, and keeps them for as long as they
match anything. One that matches the wrong thing is never corrected by itself: an image path that finds the
site's logo or a user icon saves it as page after page, and a next path that stays on the page makes every
update stop there as caught up. **Advanced settings** shows both, with the library's element paths offered
under each box. Pick or type the right one (the page check under **Element paths** says which match a page),
or empty the box to have the next update search the lists again and keep the first that matches. Only the
shape is checked: one XPath, starting with `/`.

### Going back to an earlier page

**Go back to an earlier page** (on the **Pages** tab) takes a comic back so the next update
fetches its newest pages again. It is for pages saved as the wrong picture, or saved past a next link that
went wrong. Put the path right first, then:

- Type the first page to take off in **From page**, or press **Undo** beside a run under **History** to go
  back to the page that run started on.
- Press **See what would go**. It lists the pages and archives that would be set aside, where the next
  update would start, and which chapters change. **Go back** only becomes available after that.
- That page and every page after it go into the comic's `.set aside` folder; nothing is deleted. The record
  of which page is which and its alignment are cut back, with a copy of each kept beside it in
  `config/index` (`….rewound-<time>.jsonl`). A record read from a site's own list of posts is kept whole,
  since it is the site's. A chapter that started among the pages taken off is taken out and its archive set
  aside; the chapter they joined is cut short and its archive written again. A single archive is written
  afresh from the pages left.
- The next start page and page number are set to the first page taken off, and the change shows under the
  comic's edits, with each go-back recorded in `history.rewinds`.

Going back is a queued job, so it never runs during a scrape. The comic can't be edited while it waits.
Then reopen the comic and press **Save and update now**. Only **Its address** needs filling in, and only
when the comic was never walked and no run started at that page. A plugin's comic can't go back, since its
plugin's program keeps where it is up to itself. The same from the command line is
[`chapters.py rewind`](Page-Index-and-Alignment#going-back-to-an-earlier-page).

### Moving or renaming a comic

**Move or rename** (under **Advanced settings**) puts a comic in another folder, under its author for instance,
gives it another name, or both at once.

To move it, type or pick the folder in **Move into**, such as `Uncompressed/SomeAuthor`. Every folder under Uncompressed is offered, and so
is every folder on the archive shelf (`Webcomics`, or `CBZs` in a library made before), as its matching
Uncompressed folder: an author whose archives are filed
on the shelf is offered before any of their comics' pages are there. Every other
[shelf](Settings-and-Metadata#shelves) is offered the same way, as `Uncompressed/Manga` and the folders
under it, so moving a comic there files its archives on that shelf.

To rename it, change **Called** and leave the folder as it is. This makes room for a second copy of a comic:
rename the first to `MyComic (Webtoon)`, say, and add the other as `MyComic`.

Then press **See what would move**. **Move it** only becomes available after that. What happens:

- The single archive or the folder of chapter archives moves to the matching place on its shelf
  (`Webcomics/SomeAuthor/…`), and `cbz_path`, `output` and the recorded chapter folder are rewritten to match. A
  cover the [[Reader]] wrote beside an archive goes with it.
- An archive filed somewhere that doesn't match the pages is listed as staying where it is.
- If there is no archive where the comic's settings say, such as one sorted into an author's folder by hand, you
  are warned. Put the **archive path** right and save first, or the archive is left behind.
- With a new name, the archive, every chapter archive and the covers beside them are renamed to match, wherever
  they are filed. A shelf folder that holds other comics too keeps its name. A second job then writes the new
  name into each archive's ComicInfo, on the end of the archive, so no page is written again. A title or series
  you typed under **ComicInfo** stays as you typed it.
- The comic's record of which page is which (in `config/index`) is renamed for the new place.
- The reader's next scan carries over where you were up to, the comic's reader settings and its chosen cover.
- Folders left empty, such as an old author's, are removed, and the move shows under the comic's edits.

It is a queued job, so it never runs during a scrape. It only renames: one that fails part way puts back
everything it had done. It is refused if anything is already at the new place or under the new name, or if the
folder is inside another comic. A name can't have any of `< > : " / \ | ? *` in it, or start or end with a dot.

If a comic's chapter archives ended up in a folder of its name inside another of its name
(`Webcomics/My_Comic/My_Comic`), leave both boxes as they are and press **See what would
move**. The archives come up into the outer folder and the pages stay where they are. It is refused if the outer
folder holds other comics too.

### Chaptering

On the **Chapters** tab, set the **chapter list** to the archive page (walked once if there is no index; the
single archive goes once every page is placed), or leave it blank to read chapters from the page addresses
(`/comic/issue-4-page-7`), or blank with **Or cut every** N ([details](Chapters#every-so-many-pages)), or
blank with **Or a chapter at each address** ticked, an episode a chapter
([details](Chapters#a-chapter-at-each-address)); then press
**Work out chapters**. **Check it** reads the chapter list page and says what it would be read as, changing
nothing.

Below, **Where each chapter starts** lists chapters by the title of their first page. Rename one, move its start, mark it
*not a chapter*, add one by page number and name, or insert a skipped page
([details](Page-Index-and-Alignment#a-page-the-comics-own-links-skip)). A walked comic offers its own pages
to pick from, by number and name; an unwalked one takes a number or address. Each change is a lasting
[correction](Chapters#putting-a-boundary-right-by-hand).

![The Chapters tab of a comic of three chapters, each starting at its cover](images/web-chapter-boundaries.png)

### Pages

The **Pages** tab shows which file is which page, as the comic was last lined up against its walk, and says whether
it settled and what stood in the way: a page whose size by the site is another file's, a file that is not
the picture the site shows, a stretch that does not count out, a file no page claims. It opens on *what needs
looking at*, each with a page either side; it can show *what was said by hand* or *every page*, a hundred
rows at a time (**Earlier** and **Later** move between them), or go to a page by number, which opens the
hundred holding it. On each page, **Pin** says the page is the file in its box (pick or type another), **Not a
page** says the line is no page at all, and **New picture** saves the right picture for it, chosen from this
computer or given by its address, setting the old file aside and pinning the page to the new one. A file
no page claims can be placed after a page. **Undo** takes one back, **Undo every page fix** all of them.
**Line it up again** reads the folder afresh; **Walk it again** queues a walk from the comic's first page, its
old record set aside, for a record nothing else can put right (the tab follows the walk while the editor is
open). **Number the files** puts each page's number in front of its file's name, for a comic added without
**number pages** that reads out of order, and writes the archive again
([details](Page-Index-and-Alignment#numbering-the-files)).
Every change is kept in the comic's metadata and the comic is lined up again at once
([details](Page-Index-and-Alignment#saying-which-file-is-which-page)).

![The Pages tab showing every page of a settled comic](images/web-edit-pages.png)

### ComicInfo

The **ComicInfo** tab says what the comic is, for the `ComicInfo.xml` in every archive it has: title, series,
writer, artist, year, genre, tags, web address and summary, and any other tag of the schema added from *Add a
field* at the end (publisher, language, reading direction, age rating and so on; a tag with a fixed list of
values offers that list). A box left empty keeps what is worked out, shown greyed. It is kept in the comic's
`info` block ([[Settings and Metadata]]), so every update after says the same, and saving queues a job that
writes it into the archives already there - the single archive, every chapter archive, or every part of a
comic cut every N pages - each chapter keeping its own title and address. Saved with nothing changed it still
queues the job, which brings old archives up to what the comic says now. Only the ComicInfo at the end of each
archive is rewritten; the pages are never touched ([[Archives and ComicInfo]]).

![The ComicInfo tab of a comic kept as three chapter archives](images/web-edit-comicinfo.png)

## Updater settings

**Updater settings**, at the right of the header, holds what applies to the whole updater, in tabs:

- **Library** and **Running** edit `config/ComicScraper.json` ([[Settings and Metadata]]): Library the pages
  and archive folders, the other shelves and how deep to look for comics; Running how many comics at once,
  the time limit, progress, the daily update, and under **Advanced settings** the User-Agent images and
  chapter pages are fetched under. **Use this browser's** fills in the one of the browser the page is open
  in, a real and current name; the comic's own, in Edit, has the same button. Values fixed on the command
  line are marked, and win. One **Save** covers both tabs.
- **Plugins** lists, installs, updates and removes plugins ([[Scraper Plugins]]).
- **Theme** picks light, dark, or the same as the device, kept in that browser only, so each machine you
  open the page on keeps its own. It changes at once.

What **Add comics** starts with (prime only, number pages, make cbz and the rest) is set on Add comics itself:
tick them as you want them and press **keep these as the defaults**.

**Element paths**, on Add comics, edits and checks the XPaths, and exports and imports them to share with
someone else ([[Element Paths]]).

![Settings, with the progress interval marked as set on the command line](images/web-settings.png)

The page is plain files in `web_page/` (`index.html`, `css/`, `js/`), no build step, read on every load.
