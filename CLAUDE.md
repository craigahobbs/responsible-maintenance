# CLAUDE.md

Notes for coding agents working in this repository.

## Overview

The Responsible Maintenance website, published with GitHub Pages from the `main` branch. `index.html` is a
MarkdownUp stub that renders `README.md` - the Responsible Maintenance text. `SKILL.md` is the AI agent skill that the
README tells readers to install; it is served as a raw file (`.nojekyll`). Keep `README.md` and `SKILL.md` consistent
when changing either. `badge.svg` is the Responsible Maintenance badge that other projects' READMEs embed by its
published URL - don't rename or move it. `logo.svg` is the logo - the badge's "R" - and the site's icon; the two are one
design (the badge is a shields.io-style "maintenance | responsible" in the brand's teal, `#12807a`; the logo is a white
"R" on that teal), so change them together.

This project follows Responsible Maintenance itself - follow `SKILL.md`.

When writing or modifying `.bare` files or `markdown-script` code blocks, invoke the `bare-script` skill.

## python-build

This is a [python-build](https://github.com/craigahobbs/python-build#readme) `Makefile.tool` repo. Read the
python-build skill before running tests, lint, or changing the Makefile:
[`../python-build/SKILL.md`](../python-build/SKILL.md) if that file exists, otherwise
[https://raw.githubusercontent.com/craigahobbs/python-build/main/SKILL.md](https://raw.githubusercontent.com/craigahobbs/python-build/main/SKILL.md).

Local Makefile:

- `TESTS_REQUIRE` - `bare-script` (provides the `bare` CLI) - the only direct development dependency (it installs one
  more, `urllib3`)
- `test` - `bare -d -m test/runTests.bare` (`TEST=` is an exact BareScript test name)
- `lint` - `bare -x` on `*.bare` and `test/test*.bare`; `bare -s` on `test/runTests.bare`
- `run` - serves the site at http://127.0.0.1:8000/ with Python's `http.server`
- `commit` - `test` + `lint`

## Posters

`posters.bare` renders the printable posters (US Letter SVGs with a QR code to the site). `posters.md` is the poster
page (`#url=posters.md&var.vPoster='name'`); the README's Posters section renders the thumbnail index. To add a poster,
add an entry to `postersData` and update the name list in `testPostersData`.

## Testing notes

`unittestReport` enforces **100%** coverage. `test/testMarkdownScripts.bare` executes the `markdown-script` code blocks
of `README.md` and `posters.md`: a block may only `include 'posters.bare'` and call functions - anything else fails the
test. Test files must also be statically analyzed cleanly - run `make commit` before finishing.
