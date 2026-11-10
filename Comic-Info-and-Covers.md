# Comic Info and Covers

What the [[Reader]] says about a comic, how to change it, and how to choose the picture on its cover.

## The info page

![MyComic's info page: its cover, series, writer, artist, year, genre, summary, web address and where it is kept](images/reader-info.png)

Open it from **About this comic** on a cover's ⋯, or **Info** in the reader's menu. It shows:

- what the comic's `ComicInfo.xml` says: series, writer, artist, year, genre, tags, summary
- its addresses on the web (where it starts, where updates carry on from, each chapter's first page), to
  open or copy
- where it's kept in the library, and how its last update went

**Read**, **From the start**, **Edit** and **Edit cover…** are under the details.

## Editing one comic

![The edit form: title, series, writer, artist, year, genre, tags, web address and summary](images/reader-info-edit.png)

**Edit** on the info page, or **Edit ComicInfo…** on a cover's ⋯, opens the form. It has the main
fields, any other tag the comic's ComicInfo already has, and **Add a field** for any other tag of the
ComicInfo schema.

Where it's saved depends on the comic:

| Comic | Saved into | An empty box |
| --- | --- | --- |
| One the updater keeps | Its [`mirror_metadata.json`](Settings-and-Metadata#mirror_metadatajson) `info`, and every archive's ComicInfo | Goes back to what the updater works out (shown greyed) |
| An archive from elsewhere | Its own `ComicInfo.xml` | Takes that tag out |

## Editing a whole folder or series

![ComicInfo of TheirComic: four archives, the fields they share filled in](images/reader-comicinfo-many.png)

**Edit ComicInfo for all…** on a folder's or series' ⋯ (or **Edit ComicInfo for the whole series…** on
one chapter of several) edits every comic in it at once.

- Each box shows what every comic says, or *mixed* where they differ.
- **Only the boxes you change are written.** A *mixed* box left alone leaves each comic as it is; × takes
  that tag out of every one.
- Each comic keeps its own title.
- The top folders (`Webcomics`, `Uncompressed`, and any beside them) don't offer it, since each is a whole tree
  of the library. Any folder inside them does.

A comic of many chapters takes a while: every chapter's archive is written again, a few seconds each on
a NAS. A bar along the foot of the screen shows how far it has got, even if you close the dialog or reload
the page, and you can keep reading meanwhile.

## Covers

![The cover dialog: preview, rotate, fit in the card, upload, fetch from an address, use a page](images/reader-cover.png)

**Edit cover…** on any ⋯ menu or the info page, or **Cover…** in the reader's menu to use the page on
screen.

| | |
| --- | --- |
| Upload a picture… | One from your device |
| Fetch | One from a web address |
| Use page | A page of the comic, by number |
| Rotate left / right | A quarter turn at a time, so a wide logo stands up to fill the card |
| Fill / Whole width / Whole height | How it fits the card: cut to fill it, or shown whole with space around |
| Reset | Back to what it had before: a picture already beside it on the shelf, or else its first page |

The preview is the card's own shape. A comic, folder, series or author can each have its own cover.

## Good to know

- **Nothing is written while the library is being updated**, or within five minutes of the updater last
  touching that comic. In a folder, one such comic holds back the whole change, so it never half applies.
  A change made over one you never saw is refused.
- **One change is written at a time**; another is refused until it finishes. The reader's log
  (`docker logs zcm-reader`) notes when a change of more than one archive starts and ends.
- **Covers are saved where other readers look.** A comic's cover goes beside its archive as
  `<archive name>.png` (or `.jpg`, `.gif`, `.webp`, byte for byte as chosen), and a folder's as `cover.png`
  in it. A comic kept as loose pages, a series and an author keep theirs in the reader only, since a
  picture among loose pages would be packed as a page.
- **A picture already there is used** when no cover is chosen; **Reset** takes the reader's own picture
  away again unless it's been changed since.
- **Rotating keeps the original**, so turning it back gives exactly the picture you started with.
- **Fit is the reader's alone.** It can be set for a cover you never chose, such as a comic's first page.
