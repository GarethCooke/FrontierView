# The shell and the reading measure from site-kit 1.0.0 (frontierview.garethcooke.com)

For Claude Code, Opus 5.5, effort medium, ultracode off, one session, opened in
`C:/Development/Projects/FrontierView`. Written 2026-12-16 by the orchestrating session
(Opus 5.5) against `FrontierView` `master` at `687b773`.

## Why

The owner put the estate's tokens and reading layout in one private repo,
`GarethCooke/site-kit` (`C:/Development/Projects/site-kit`). Each site commits a copy of a
tagged release. On 2026-12-16 he asked that the sites be consistent in width with Touchstone and
garethcooke.com, and that every page works on a phone.

For this site he ruled, on 2026-12-16: **"Width and measure; keep its colours."** FrontierView
takes two values from the kit: the shell (`--shell`, 1120 px, which it already uses, written as a
literal) and the reading measure (`--measure`, 68ch) for running text. Its Material palette
(`design-tokens.css`, the `--md-*` variables) does not change. Use no kit colour variable and no
kit class other than `kit-flow`.

No word a reader sees changes. **This session does not merge.** It pushes its branch and opens a
pull request.

## Git

1. Run `git fetch origin` and `git status`. Branch `site-kit-v1` from `origin/master`, which must
   be `687b773` ("Fix the footer rail on mobile and align the three page bands"). If it is not, or
   there is uncommitted or untracked work other than this brief and `.claude/`, stop and report.
2. This brief is `site-kit-v1-brief.md` at the repo root, untracked. Commit it unedited with the
   change. Not under `docs/`: `docs/` is served publicly.
3. Run `make test` before changing anything, and keep the output.

## The changes

1. From `C:/Development/Projects/site-kit`, run
   `npm run vendor -- C:/Development/Projects/FrontierView/docs/vendor/site-kit v1.0.0`, then
   `npm run vendor -- --check C:/Development/Projects/FrontierView/docs/vendor/site-kit`, which
   must print `CURRENT`. Never edit the files in `docs/vendor/site-kit/`. The `/docs` mount in
   `api/main.py` serves them at `/docs/vendor/site-kit/`.
2. On each of the four pages (`index.html`, `about.html`, `ask.html`, `calibration.html`), link
   `/docs/vendor/site-kit/kit.css` before `/nav.css`. The kit's variables have other names than
   the `--md-*` set, so the palette is untouched.
3. Replace every literal `1120px` in `docs/nav.css` and in the four pages' `<style>` blocks with
   `var(--shell)`. In `nav.css`'s band-alignment block, the footer's `1200px` is the shell plus
   the 80 px rail: write it as `calc(var(--shell) + 80px)`. Rewrite the comment so it names the
   kit as the source of the width.
4. Measure: running text keeps to the kit's measure. Add `kit-flow` to the element that holds a
   page's running text, or write the same rule against it if the markup needs it, on
   `about.html` and on the explanatory text of `calibration.html`, `index.html` and `ask.html`.
   Paragraphs, lists, headings and display maths take the measure. Charts, tables, the agent
   transcript and controls do not. List every place you changed in the report.
5. Commit with this message:

```
Take the shell and the reading measure from site-kit 1.0.0

The 1120px shell and the 68ch reading measure now come from a release
of the private site-kit repo, copied into docs/vendor/site-kit/ and
never edited here, so the width is written once across the estate.
FrontierView's own Material palette is unchanged, by the owner's ruling
of 2026-12-16.

Running text on the four pages keeps to the measure; charts, tables,
the agent transcript and controls stay at the full shell.

site-kit-v1-brief.md is the brief.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## Checks

1. `make test` passes.
2. With the app running locally, every page loads `/docs/vendor/site-kit/kit.css` with status
   200.
3. Colours: every `--md-*` variable on `<html>` is unchanged from `origin/master` on each page.
4. Width: at 1440 px, the left edges of the nav, the content and the footer line up as they do
   on `origin/master`. Put the three x positions in the report.
5. Measure: at 1440 px, on `about.html`, a paragraph is no wider than about 730 px, and the
   widest chart or table is unchanged.
6. Phones: at 320, 390 and 768 px, nothing is wider than the window on any of the four pages.
   Below 700 px the layout was deliberately left as it was: fix only overflow, and report
   anything else.
7. Push `site-kit-v1` and open a pull request against `master`. Do not merge.
