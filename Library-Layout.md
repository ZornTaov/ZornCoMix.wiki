# Library Layout

How a library is arranged, and where a comic's archive goes when you do not say.

`update_comics.py` finds comics by their `mirror_metadata.json`, so any arrangement works. The default is:

```text
Comics/
  Webcomics/                what your reader points at
    MyComic.cbz
    SomeAuthor/
      TheirComic.cbz
  Uncompressed/             the loose pages the scraper works against
    MyComic/
      0001_page.jpg
      mirror_metadata.json
    SomeAuthor/
      TheirComic/
```

Keep archives in their own tree if you read over SMB, or Perfect Viewer and similar readers index every
folder of loose pages as a comic. It also lets `rsync` pull `Webcomics/` alone to a phone or Chromebook.
More archive folders can sit beside it, one per kind of comic: see [Shelves](Settings-and-Metadata#shelves).

**A library made before is called `CBZs/`, and keeps working.** Unless **Updater settings** names an archive
folder, the updater and the reader both use whichever of `CBZs/` and `Webcomics/` the library has
(`CBZs/` if both are there), and a new library gets `Webcomics/`. To rename an old one, see
[Renaming the archive folder](#renaming-the-archive-folder).

- **Archive location** without `--cbz-path`: (1) an archive already beside the output folder, so nothing is
  orphaned; (2) the mirror path on the archive folder beside `Uncompressed/`, so `Uncompressed/A/B` becomes
  `Webcomics/A/B.cbz`; (3) beside the folder. Chaptered comics get a folder of archives; see
  [Packing](Chapters#packing).
- **Nesting:** comics can be grouped by author or site; `--max-depth` (default 5) sets how deep the updater
  looks. Dot-folders such as `.replaced` and `.uploads` are skipped.
- **Moving:** `output` and `cbz_path` are stored relative to the library root, so the library can move.
  To move one comic inside it, under its author for instance, or give it another name, use
  [**Move or rename**](The-Web-Page#moving-or-renaming-a-comic) in the web page's
  [Edit](The-Web-Page#edit) dialog, under **Advanced settings**. Moving only the pages folder by hand leaves the archive or chapter
  archives where they were, so the next packing writes a second set. The updater does notice the folder no
  longer matches `output` and corrects it rather than scraping a fresh copy.

## Renaming the archive folder

There is no button for it yet. Renaming `CBZs/` to `Webcomics/` by hand moves every archive, so every
comic's `cbz_path` and chapter folder starting `CBZs/` has to be changed to match, and a comic that names
none should be given one. The reader keeps reading places, bookmarks and chosen covers by each archive's
path, so they stay under the old names unless carried across. Do it with nothing running, then set
**Archive folder** in Settings to `Webcomics`, or leave it blank once `CBZs/` is gone. Any other reader
pointed at the old folder has to be pointed at the new one.
