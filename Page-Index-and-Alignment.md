# Page Index and Alignment

How `chapters.py` records which file came from which page (the **index**), lines it up with the files
(**alignment**), and repairs skipped, lost, misnamed and unnumbered pages. Chapters depend on it.

A comic [scraped from page one](Installation-and-Quick-Start#the-page-index-a-scrape-keeps) has one; others need one built:

```sh
python chapters.py index "D:/Comics/Uncompressed/MyComic"   # walk the comic, then line it up
python chapters.py align "D:/Comics/Uncompressed/MyComic"   # line up a walk already done
python chapters.py show  "D:/Comics/Uncompressed/MyComic"   # what the last alignment says
```

## The walk

The walk follows the comic from page one recording each page's address, image and title, and **downloads
nothing**. It writes as it goes, so a stopped walk resumes. `--start URL` says where the comic begins;
`--first` follows the comic's first-page link when the metadata only knows a later page. If no
[first-page path](Element-Paths) matches, it stops without writing, since an index begun mid-comic numbers
every page wrong. It finds the image and presses next by the paths the comic's scrapes remember
(`state.image_xpath` and `state.next_xpath`, set right under **Advanced settings**), so it follows the
links an update follows. The index is kept under `config/index/` and can be deleted at any time; a walk
rebuilds it. `--cache FILE` uses an index kept somewhere else. `--restart` walks from the first page again, setting the index there is (and its alignment)
aside as `….replaced-<time>.jsonl` first: for an index begun part way through, or one an older scrape got
wrong by folding the several pictures of one address into one line, since a walk only ever adds to the end.
The web page's **Walk it again**, in a comic's **Pages**, does the same as a queued job.

### WordPress: no walk needed

```sh
python chapters.py index "D:/Comics/Uncompressed/MyComic" --wordpress --start "https://example.com/comic/some-page/"
```

WordPress's `/wp-json/` lists every post of the comic's type with address and featured image, a hundred at a
time: eight thousand pages in minutes instead of a day. `--start` names any page, and only its post type is
listed (`/comic/`, not `/blog/`). A post with no featured image is read for the first image in its body. An
existing index is kept unless `--restart` sets it aside. Two posts with the same image (`/comic/page-40/`,
`/comic/page-40-2/`) are one strip; the first is kept. The list follows post-date order, as a theme's next
link does, but a page linked from nowhere or an image with no post must be added by hand (below);
alignment's size check shows whether list and folder agree. On `429` or `503` requests wait for
`Retry-After` (or longer each time), and sizes are saved every thousand pages, so a stopped run keeps them.

## How alignment works

Files are matched to pages by:

1. **Filenames**, for pages never renamed.
2. **Image sizes**, from HEAD requests that download nothing. Bytes on disk are what the site sent, so a
   unique size identifies a long-renamed file; sizes that repeat across the comic are matched again within
   each stretch between pinned pages, where they are almost always unique.
3. **Counting**, for stretches between anchors with equal numbers of pages and files.

Then two checks:

- **Wrong image saved:** a file not named after the image the walk saw (a banner or icon caught instead),
  reported only when most files do match. `chapters.py refetch <folder> --page N --as-named` fetches the real
  image under the site's current name and removes the wrong file.
- **Sizes:** a different size alone proves nothing (a moved host re-encodes), but a size belonging to
  **another** file in the folder is a conflict.

Alignment must **settle** before chaptering or renumbering. Pages missing from the folder are listed but
block nothing; files that fit no page, and size conflicts, do block it. When names and sizes cannot settle
it, [say which file is which page](#saying-which-file-is-which-page) by hand. `chapters.py align <folder>
--dry-run` lines the comic up and says what it comes to without writing anything.

**Pages the folder lost** (deleted, or never saved because something else was saved in their place):
`chapters.py refetch <folder> --missing` fetches every page the walk has and the folder doesn't, named as a
scrape names them (`0191_lojban.png`), with the page as the referrer, and never writes over a file already
here. `--dry-run` first lists them. Line the comic up again afterwards.

## A page kept as a note

A page whose comic isn't one picture (a game, a grid of separate animations) can be kept as a link note of
its address instead, `0042_link.url`, which archives draw as a page saying where it is and the [[Reader]]
opens:

```sh
python chapters.py note "D:/Comics/Uncompressed/MyComic" --url "https://example.com/comic/42/"
```

It is recorded as `notes` in the comic's metadata, so every scrape and walk keeps that page as one note from
then on. If the walk counted it as several pages, its lines are folded into one and the pages after it
counted on from there (the record as it was is kept beside it as `.before-note`). Then line the comic up and
`refetch --missing` writes the note. `--forget` takes it back. A page whose comic area holds no picture at
all is kept as a note without asking (see [Notes and Limits](Notes-and-Limits#an-image-path-that-finds-the-wrong-picture)).

## A page the comic's own links skip

When the archive lists 501 pages and the next links visit 500, insert the missing one by hand:

```sh
python chapters.py insert "D:/Comics/Uncompressed/MyComic" --dry-run --url "https://example.com/comic/the-skipped-page" --after "https://example.com/comic/the-one-before"
```

`--after` takes an address or page number. The image is fetched **before** anything moves, so failure
changes nothing; then later files shift along one, the index learns the page, and alignment re-runs to prove
it. Later chapters start one page later and are flagged for repacking. It needs page-numbered files (run
`renumber` first otherwise), and in a 500-page comic renames about 400 files, hence `--dry-run`. Also in
the web page, on a comic's **Chapters** tab.

## Going back to an earlier page

When a run saved the wrong picture page after page, or followed the wrong next link, put the comic's path
right and take it back to before those pages:

```sh
python chapters.py rewind "D:/Comics/Uncompressed/MyComic" --from 2686 --dry-run   # say what would go
python chapters.py rewind "D:/Comics/Uncompressed/MyComic" --from 2686 --root "D:/Comics"
python chapters.py rewind "D:/Comics/Uncompressed/MyComic" --run 0f3a…   # to where a run in history.runs started
```

Page 2686 and every page after it move into the comic's `.set aside` folder. The index and alignment are
cut back to page 2685, with a copy of each kept beside it as `….rewound-<time>.jsonl` and
`….rewound-<time>.align.json`. An index read from a site's list of posts reaches past the files and is kept
whole, the alignment forgetting only which file was which. The next start page and page number become page
2686's, chapters past it are taken out and their archives set aside, and the archives left are packed again.
The alignment decides which file is which page where it places one, the number in its name otherwise, so a
comic never walked goes back by its numbered files. Where page 2686 is comes from the index, or the run that
started there; when neither knows, give it with `--url`. Also in the web page, under
[Going back to an earlier page](The-Web-Page#going-back-to-an-earlier-page).

## A page the site itself has lost

A page the site no longer has (the links jump past `issue-1-page-25`) can only come from elsewhere, such as
the artist's gallery. It matches no walked page, so it reads as a stray and blocks alignment and packing
until declared:

```sh
python chapters.py recovered "D:/Comics/Uncompressed/MyComic" --file "page_00026.png" --note "the site's page 25 leads elsewhere; found on the artist's own page"
python chapters.py recovered "D:/Comics/Uncompressed/MyComic"              # list what has been put back
python chapters.py recovered "D:/Comics/Uncompressed/MyComic" --file X --forget
```

Name the file so it **sorts where it reads**; that decides its place. It skips alignment, joins the chapter
of the page before it, and keeps its note so nobody has to work out its story again. To place it after a
particular page whatever its name, use `pagefix --file X --after N` (below) instead.

## Saying which file is which page

Some comics no rule can line up: a site showing the page before's picture in a page's slot (so the site's
size for that page belongs to another file), a site showing one page twice at two addresses, a page found
elsewhere. `chapters.py pagefix` says what the truth is, and the comic is lined up again at once:

```sh
python chapters.py pagefix "D:/Comics/Uncompressed/MyComic" --at 1428 --file "1428.jpg" --note "the site shows 1427 here"
python chapters.py pagefix "D:/Comics/Uncompressed/MyComic" --at "https://example.com/comic/40-2/" --drop
python chapters.py pagefix "D:/Comics/Uncompressed/MyComic" --file "found.png" --after 25
python chapters.py pagefix "D:/Comics/Uncompressed/MyComic" --at 1428 --picture "D:/Downloads/the-real-1428.png"
python chapters.py pagefix "D:/Comics/Uncompressed/MyComic"                      # list what has been said
python chapters.py pagefix "D:/Comics/Uncompressed/MyComic" --at 1428 --forget   # or --file X --forget, or --clear
```

- **Pin** (`--at` with `--file`): that page is that file, whatever names and sizes say. Pins are what the
  rest of the comic is lined up between, the site's size for a pinned page is not held against it, and a
  `refetch` leaves a pinned page alone (fetched again, it would become the very picture it was pinned
  against) unless `--page` names it.
- **Drop** (`--at` with `--drop`): that line of the walk is no page. It keeps its number, since position is
  meaning in the index, and holds no file; `refetch --missing` does not count it missing.
- **Place** (`--file` with `--after`): a file the walk never saw reads after that page, wherever its name
  sorts. Without `--after` it reads where its name sorts, as `recovered` does.
- **New picture** (`--at` with `--picture`, a file or an address): saves the right picture for the page in
  place of the one held for it, which goes into the comic's `.set aside` folder, keeping its name with the
  ending its bytes call for, and pins the page to it.

`--at` takes a page number or address; for an address holding several pictures, `--src` says which. Each fix
is kept in the comic's metadata as `page_fixes`, named by the page's address, so it outlives every scrape, a
fresh walk and a fresh alignment, and still means the same page after the comic grows. Renumbering, `insert`
and `refetch --as-named` carry a fix along with its file. A fix that cannot be used (a pin to a file no longer
here, two pins that read out of order) is said, and the comic does not settle until it is put right; one
whose page the index does not reach yet waits. Also in the web page, under
**Pages** in the [comic's editor](The-Web-Page#edit).

## Lining up by write time

When names say nothing (`jan.png`, then `99002.jpg`), a comic **this scraper fetched in one pass** was
written in reading order, so `chapters.py align <folder> --by-time` lines up by write time. It needs exactly one file per walked page, else refuses, and the size check afterwards is an independent
verdict. **Never use it** on files copied, restored from backup, or fetched by several out-of-order runs:
their timestamps mean nothing.

## Numbering the files

Page numbers can be written into the names of a comic scraped without `--prefix`. On the web page, press
**Number the files** on the comic's **Pages** tab: it shows the first few new names, then queues a job that
renames the files and writes the archive again. From the command line:

```sh
python chapters.py renumber "D:/Comics/Uncompressed/MyComic" --dry-run   # say what would change
python chapters.py renumber "D:/Comics/Uncompressed/MyComic"
```

`jan.png` becomes `0001_jan.png`. The numbers come from the alignment. Where it can't settle because the names
sort in no useful order, they come from the index, if it names every file in the folder exactly once. Otherwise
it refuses (a guess would be written into the names). It renumbers rather than double-numbers so it is safe to repeat, renames nothing unless every new name is free
and unique, and turns `prefix` on for new pages. `--site-names` uses the site's image name instead, as a
`--prefix` scrape would (`0042.png` becomes `0043_strip-0043-jan12.jpeg`), with the extension from the
file's own bytes. `--original` gives each file exactly the site's name for its image, the name that finds
the page again in a search, and numbers them too only when those names would not read in order or two
pages share one. Afterwards run `chapters.py repack`, or `pack` for a chaptered comic, since the archive
still holds the old names.
