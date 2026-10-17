# Element Paths

The XPaths that find a page's comic image, next link and first-page link, and how to add your own (for exit
code 3, a redesign, or several pages on one address).

## How they are used

Each list is tried in order until one matches; the winner is remembered per comic and tried first next
time. The `first` list is only used by a walk to get back to page 1. The scripts ship a short generic set in
`comiclib/elements.py`, mainly as examples; most libraries add a few of their own.

| List | Shipped paths |
| --- | --- |
| `image` | inside `id="comic"` (most WordPress comic themes); `img#cc-comic` (ComicControl); an image whose id is `comic-image`, `comicimage` or `comic_image`; inside an element with class `comic`; an image with alt `Comic` |
| `next` | `a[rel="next"]`; class `cc-next` (ComicControl); `comic-nav-next` (Comic Easel); `navi-next` (ComicPress); a link whose text starts "next"; a picture button with alt starting "next" |
| `first` | `rel="first"`; ComicPress and Comic Easel first-link classes; title or alt `First`; a link whose text says "first"; a picture button whose image name contains "first" |

## Adding a path for a new comic

1. **See what matches.** On [[The Web Page]], open **Element paths**, paste a mid-comic page address (not
   the newest) and press **Check this page**. If image and next both match, you are done. (The first-page
   match only matters for a comic walked from a later page.)

   ![A page check where the comic image and next link both match, the paths used marked](images/web-element-paths-match.png)

2. **Take a suggestion.** With no match it suggests paths from the page's images and links, each with
   **add it**; the first is usually right, and lands at the top of its list noted with the site's name.

   ![A page check where nothing matches, suggesting an image path and a next path from the page](images/web-element-paths-suggest.png)

3. **Or write one.** In your browser, *Inspect* the comic and look for an `id` or `class` that names it.
   Test in the console with `$x('//img[@id="strip"]')`.
4. **Save**, then run the comic or check again.

Without the web page, `python mirror_base.py --check "https://example.com/comic/some-page"` does the same,
saving nothing.

### Writing paths that last

- **Image paths end on the `<img>`**, whose `src` is saved: `//*[@id="comic"]//img`, not `//*[@id="comic"]`.
- **Use `id`s and `class`es, not positions:** `//div[@id="strip"]/img` survives a redesign;
  *Copy XPath*'s `/html/body/div[3]/div[1]/img` does not.
- **Keep next paths to `<a>`:** a `<link rel="next">` matches too but goes nowhere. Next links to another
  site are never followed.
- **Order matters:** the first match wins, so put comic-specific paths above general ones (drag the handle
  or use the arrows).
- **Note what it is for**, usually the comic's name; it is the only record of why it is there.

### When the check and a scrape disagree

`--check` runs JavaScript; a scrape does not (pages load faster). So `--check` compares what the browser
found with what the server sent, and says when JavaScript is the difference:

```text
image: 1 of the known paths match; a scrape would use //*[@id="content"]/img
  that image is not in the page the server sends, only in the one javascript builds, so this comic
  needs javascript as well as the path: -ej, or "javascript": true in its settings.
```

A run that finds no image says the same from its side.

## Sharing paths with someone else

The **Element paths** dialog's **Export** and **Import…** pass paths between two libraries without
touching anyone's config folder by hand.

- **Export** saves `element-paths-<date>.json` with the paths you added, all three lists. Shipped paths
  are left out, since the other copy has them already. To pick what goes, tick rows' **export** boxes
  (shipped ones too), and the button becomes **Export ticked**, saving only those. Each path keeps its
  note and whether it is on.
- **Import…** reads an exported file, or anyone's `element_paths.json`. Its paths go to the **top** of their
  lists, in the file's order, so they are tried before the general ones, and are marked until saved.
  A path you already have is skipped and stays exactly as yours is. One that is not an xpath is skipped
  too, and the dialog says how many of each.
- Nothing is written until **Save**, so you can reorder, turn off or remove what came in first.

## element_paths.json

The web page writes `config/element_paths.json`; editing by hand works too:

```json
{
  "image": [{ "xpath": "//img[@class=\"strip-art\"]", "note": "Odd Comic", "enabled": true }],
  "next":  [{ "xpath": "//*[@class=\"onwards\"]", "note": "Odd Comic", "enabled": true }],
  "first": [{ "xpath": "//a[@class=\"to-start\"]", "note": "Odd Comic", "enabled": true }]
}
```

- The file sets order and what is off. Shipped paths it omits are tried after it, so new shipped paths
  still arrive; they can be turned off but not deleted, so an update cannot quietly bring one back.
- An unreadable file is reported and ignored.
- It is looked for in the config folder, then the starting folder, then beside the script;
  `MIRROR_ELEMENTS` names it outright.
- Site-specific paths belong here, not in the code.

## Several pages on one address

Some comics switch to serving a scroll of pages, or six, per address; saving only *the* image would
silently lose most of them. So every image the path matches is saved in order, numbered on from the last:

Unnumbered matches (back/next buttons, an RSS icon) are dropped, and the run says so; if none are numbered,
all are kept. `--check` reports it up front (*that path finds 14 images here, 14 of them pages*), and a run
logs the first time it happens:

```text
https://example.com/comic/270 holds 6 pages of the comic where every address so far held one, so this
comic has started putting several pages on one address. Each is saved in turn, numbered on from the last.
```

`state` records `pages_per_url` and `multi_page_from`, and the index gets a line per page, so chapters still
align. `--no-multi-page` takes one page per address and is remembered in the comic's settings. Use a path
scoped to the container (`//*[@id="pages"]/img`); `--check` suggests one for images with no id, class or alt.
