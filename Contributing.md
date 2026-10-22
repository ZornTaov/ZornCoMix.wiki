# Contributing

Running the tests, and the credits and licence.

## Running the tests

```sh
pip install -r requirements-dev.txt
python -m pytest                     # everything, side by side
python -m pytest -m "not browser"    # only what needs no browser, in seconds
python -m pytest -n 0                # one test at a time, for reading output
```

The tests are kept in a folder per area of the code - `scrape`, `chapters`, `archives`, `library`,
`plugins` and `web` - so you can run just the part you are working on:

```sh
python -m pytest tests/web                       # one area
python -m pytest -m "chapters and not browser"   # an area's offline tests
python -m pytest --affected                      # the areas your branch has changed since origin/main
python -m pytest --affected=main                 # ... since another starting point
```

`--affected` lists at the top of the run which changed files picked which areas. A change to something
every area depends on, or to a file it does not know, runs everything.

The tests serve made-up comics on a local port and run the real scripts against them, each in its own
library and settings folder, touching nothing of yours and nothing online. Tests needing Chrome skip
themselves without it. The container needs none of this. The reader's tests are separate: run
`python -m pytest` in `reader/`, and `npm test` in `reader/web`.

Every pull request runs all of them on GitHub - the updater's tests with and without a browser, and both
of the reader's - and shows the result on the pull request. Developer notes are in
[CLAUDE.md](https://github.com/ZornTaov/ZornCoMix/blob/main/CLAUDE.md).

## Credits

This project began as a webcomic-downloading script by **AChillVamp**
(<https://archive.org/details/@achillvamp>), and its core loop is theirs: find the comic's image by trying
a list of element paths, save it, press next, repeat. Everything built around that loop came later.
[NOTICE](https://github.com/ZornTaov/ZornCoMix/blob/main/NOTICE) has the details. If you are
AChillVamp, or know how to reach them, please get in touch.

## Licence

[PolyForm Noncommercial License 1.0.0](https://github.com/ZornTaov/ZornCoMix/blob/main/LICENSE);
see also [NOTICE](https://github.com/ZornTaov/ZornCoMix/blob/main/NOTICE).
