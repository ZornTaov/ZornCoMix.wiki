# Reader

ZornCoMix Reader is a web reader for your comic library. It runs in its own container beside the updater,
shows the library as shelves of covers, and remembers where you are in every comic on every device.

![The library: a comic with 6 new pages, three comics part way through, and a folder](images/reader-library.png)

## Where to go next

| Page | What it covers |
| --- | --- |
| [[Using the Reader]] | The shelves, opening and reading a comic, views, bookmarks and reading settings |
| [[Reader Keys and Gestures]] | Every key, tap and swipe (`?` in the reader shows them too) |
| [[Comic Info and Covers]] | A comic's info page, editing its ComicInfo, one comic or a whole series, and choosing covers |
| [[Setting up the Reader]] | Running it with Docker, its settings, installing it as an app on a phone or computer |

## In short

- **A comic is one stream of pages**, however it's stored: one archive, one archive per chapter, or a
  folder of pages the updater keeps.
- **Your place is kept by page, not by number**, so it survives a comic being renumbered, cut into
  chapters, or moved with the updater's web page.
- **New pages come to you.** A comic you'd caught up on that gains pages goes on the *New pages* shelf,
  and opens on its first new page.
- **It reads the library and changes almost nothing.** The only things it writes there are the ComicInfo
  you edit and the covers you choose.
