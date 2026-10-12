# Scraper Plugins

Some sites are better served by a downloader that already exists than by `mirror_base.py`. A **plugin**
runs that other program for a comic, then takes in what it fetched, so the comic is kept like any other:
loose pages in `Uncompressed/<Comic>`, archives on the `CBZs` shelf, chapters, ComicInfo, the [[Reader]],
the schedule, and [[The Web Page]].

## Where plugins live

Each plugin is a folder in the config folder's `plugins/` (`config/plugins/<name>/`), and usually a git
repository of its own. The folder's name is how a comic names its plugin.

```text
config/plugins/<name>/
  plugin.json     required: how to run the program and what it leaves behind
  plugin.py       optional: functions that replace the defaults
  dialog.js       optional: its own form on the web page (else one is built from its fields)
  dialog.css      optional: the look of that form
  tool/           optional: the program itself, usually a git submodule of its own repository
```

The container needs no git: clone a plugin with `git clone --recurse-submodules` on the machine that holds
the config folder, and the container sees it checked out. A newly added plugin shows up on the web page
without a restart.

`examples/plugins/example/` in this repository is a complete plugin to copy from. Its program draws a
made-up series rather than fetching one, so it can be tried with nothing downloaded: copy the folder into
`config/plugins/`.

## plugin.json

```json
{
  "name": "Example",
  "version": 1,
  "about": "One line shown beside the Scraper picker.",
  "command": ["{python}", "{tool}/scraper.py", "{url}", ["--start", "{last_chapter}"], "{reverse}"],
  "output": "chapter-cbz",
  "fields": [
    {"key": "url", "type": "url", "label": "Series address"},
    {"key": "reverse", "type": "flag", "label": "Oldest first", "option": "--reverse"}
  ]
}
```

- **`output`** says what the program leaves in the folder it is run in:
  - `pages`: pictures, possibly in subfolders.
  - `chapter-folders`: a folder of pictures per chapter, named for the chapter.
  - `chapter-cbz`: an archive (`.cbz` or `.zip`) per chapter, named for the chapter.
- **`fields`** are the comic's settings for this plugin. Each has a `key`, a `type` (`url`, `text`, `count`
  or `flag`), and optionally a `label`, a `default`, a `placeholder`, a `help` and `required`. A `url`
  field is required unless it says otherwise. Its value is the comic's address (`settings.url`), the one
  the library shows.
- **`command`** is the program and its arguments, run in the comic's staging folder. Placeholders:
  - `{python}` is the updater's own Python.
  - `{plugin}` is the plugin's folder, and `{tool}` is its `tool/` folder.
  - `{staging}` is where the program is run.
  - Any field's `{key}`.
  - `{last_chapter}` and `{last_page}`: where the last run got to, as the default `remember` keeps it.

  A word that is only a placeholder is left out when that placeholder is empty. So is a group of words
  given as a list, `["--start", "{last_chapter}"]`, which leaves nothing on a comic's first run. A flag
  field puts in its `option` when ticked and nothing otherwise. A placeholder that names nothing is an
  error, so a typo is caught.
- **`remembers`**: names that a `plugin.py` `remember` keeps, so the command may use them.

## plugin.py

Each of these is optional and replaces the default of the same name:

| Function | Default |
| --- | --- |
| `build_command(settings, state, staging)` | Fill in `plugin.json`'s `command`. |
| `chapter_order(labels)` | Chapter names sorted with numbers as numbers, so Chapter 9 comes before Chapter 10. |
| `remember(state, taken)` | Keep the last chapter and the last page taken in, as `last_chapter` and `last_page`. `taken` is `{"pages", "chapters", "skipped"}`. |

`plugin.py` is run only by the process that runs one of the plugin's comics. The web page reads only
`plugin.json`.

## dialog.js

The web page builds a form from `fields`. A plugin that wants its own puts itself in `pluginForms` under
its folder's name:

```js
pluginForms["example"] = {
  render(container, values, fields) { /* fill container with inputs showing values */ },
  read(container) { return { chapters: "3" }; },  // the settings as typed, by key; the updater checks them
};
```

The page loads it the first time the plugin is chosen. If it fails to load, the page falls back to the form
built from `fields`. Only `.js` and `.css` files at the top of the plugin's folder are served, at
`/plugins/<name>/`, and nothing in `tool/`.

## Adding a comic

On [[The Web Page]], **Add comics** shows a **Scraper** picker once a plugin is installed. Choosing a plugin
puts away the built-in scraper's options and shows the plugin's settings, which are shared by every row.
Each row still has its own folder, archive and address. From a shell:

```sh
python run_plugin.py --list
python run_plugin.py --add example Uncompressed/MyComic url=https://example.com/comics/MyComic chapters=5
```

Run `--add` from the library's root, as `update_comics.py` runs comics. `--no-cbz` keeps no archives.

The comic's metadata holds `settings.scraper` (the plugin's name) and `settings.plugin` (its settings). Its
Edit dialog shows those settings, and hides what only the built-in scraper has: the start page, numbering,
wait time, the chapter list, and working out chapters.

## What a run does

1. The plugin's program runs in `<comic>/.plugin-staging/`, and its output appears under Running now.
2. What it wrote is taken in:
   - Pages are numbered on from the comic's last.
   - A chapter's name goes into each of its pages' names, since every chapter has its own `001.jpg`.
   - A chapter the comic already has is not taken again, so a program that resumes by fetching its last
     chapter again is fine.
   - The very file the comic already has is not taken twice.
   - A different picture under a name the comic already uses is taken in as `(2)`; nothing is ever written
     over.
3. New chapters are added to the comic's chapter list, and each gets one archive the same way any chaptered
   comic does. A comic with no chapters keeps a single archive.
4. A `ComicInfo.xml` the program wrote is kept with its chapter (or with the comic, for `pages`) and written
   into the archives ([details](Archives-and-ComicInfo#comicinfoxml)).
5. Where it got to is remembered for the next command.

A scheduled run stops the program a little before the comic's timeout, so whatever it fetched is still
taken in and the next run carries on (exit 13). A run that was killed outright leaves its staging folder
behind. The next run takes in whatever of it is whole, and drops an archive that will not open.

Plugin comics are never walked or aligned: their page numbers say which file is which. The safety checks
`mirror_base` makes (exits 8 to 11) do not apply, because the plugin's program decides the order.

## What a plugin's program has to do

A plugin works best with a program that does three things:

- **It writes where it is run, or where it is told.** The program is run in the comic's staging folder, and
  only what lands there is taken in. A program that writes beside itself needs an option naming the
  folder, passed as `{staging}`.
- **It uses the container's browser if it drives one.** It should take the browser and driver from
  `MIRROR_BROWSER_BINARY` and `MIRROR_DRIVER_BINARY` when those are set. Otherwise Selenium goes looking
  for a Chrome of its own.
- **It exits non-zero when it fails.** A program that always exits 0 makes a broken run look like one with
  nothing new.

If you wrote the program, change it. If you can't, the plugin's `plugin.py` can make up the difference:

- Its `build_command` can run a small script of the plugin's own in place of the program.
- That script imports the program, points its output folder at the working folder, and swaps in a browser
  setup that uses the variables above.
- It then calls the program's `main()` and exits with a code that reflects what happened.

This depends on the program's internals, so recheck it whenever the program's submodule is updated.

## Installing a plugin's program

Not settled yet. For now, a plugin's program has to run with what the image already has: Python 3.12, with
selenium, requests, and Chromium and its chromedriver (named by `MIRROR_BROWSER_BINARY` and
`MIRROR_DRIVER_BINARY`).
