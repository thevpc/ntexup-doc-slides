# ntexup Documentation Slides

This repository contains presentation slides that showcase and document the capabilities of ntexup — a text-based, developer-friendly presentation tool for academics, researchers, and technical communicators.

**ntexup** is an open-source, text-based document and presentation generator designed to make the creation of professional, math-heavy, and reusable teaching materials effortless.

It is built on **Java**, **Nuts**, and **TSON**, combining the simplicity of Markdown with the power of LaTeX and the flexibility of template-driven document generation — all while being version-control friendly.

---

## Purpose of This Repository
- This project serves as a living gallery of slides:
- Feature demonstrations
- How-to examples
- Best practices
- Thematic showcases
- All slides here are written in .ntx format, ready to be compiled with ntexup.

## Map of the showcase

Every feature has a slide with a live result next to its source. `02-pages` holds one folder per chapter, in reading order;
each chapter starts with a divider slide and every slide names its chapter. A feature appears in one chapter only.

| Folder | Chapter | What it shows |
|---|---|---|
| `0100-start` | 01 Get started | rationale, **the syntax in three slides** (nodes, values and classes, files and reuse), hello world, a live example |
| `0200-text` | 02 Text & rich content | text, NTF, equations, source code, wrapping, text on a path, bullets |
| `0300-layout` | 03 Layout | sizes, positions, rotation, margins, grids and spans, gaps and wrapping rows, shared tracks against independent cells |
| `0400-styling` | 04 Styling & themes | colours, strokes, classes (`@name`), grid selectors, the cascade, theme switching, theme values, one rule and one override for every component family |
| `0500-graphics` | 05 Graphics & diagrams | shapes, lines, connectors and routing, **graphs with automatic layout**, 3D, images, plots, charts, architecture diagrams, circuits, UML, Gantt, wireframes |
| `0600-tables` | 06 Tables & data | tables, sizing and footers, components in cells, long tables, stripes, scoreboards |
| `0700-motion` | 07 Animation & motion | **how animation works**, click groups, effects, timing and easing, sequences, reduced motion, page transitions, connector flow, the motion gallery |
| `0800-data-logic` | 08 Data, logic & files | variables, loops, functions, includes, themes and templates |
| `0850-components` | 09 Components & reuse | custom and built-in components |
| `0900-checks-export` | 10 Checking & exporting | layout warnings, text overflow policies, deliberate overlays, export options (`--steps`, `--motion`) |
| `0950-rf` | 11 RF & microwave | Smith chart grids, layers and matching, standing waves, line structures and transients, Touchstone/CSV data, amplifier circles, filters and link budgets (`ntexup-extension-rf`) |
| `0960-antennas` | 12 Antennas | wire antennas, array factor and patterns, wave fields, 3D far field, patches, efficiency and polarization (`ntexup-extension-antennas`) |
| `0970-languages` | 13 Languages & directions | right-to-left text (`dir`), Arabic digits, font fallback, `text-align:start`/`end` |

`TestShowcaseDeck` in the ntexup repository loads the whole deck and fails on any warning, so a slide that stops working is noticed.
New slides go in the chapter of their feature, with a number that puts them in reading order.

## Render the same content with two themes

The [question and answer](examples/class-themes/content.ntx) name three classes with `@`.
The [handout](examples/class-themes/handout.ntx) puts them side by side.
The [projection](examples/class-themes/projection.ntx) stacks them and reveals
the answer after one second. The [presenter version](examples/class-themes/presenter.ntx)
waits for a click before revealing the answer. From this directory, run

```sh
nuts ntexup -i examples/class-themes/handout.ntx pdf -o target/handout.pdf
nuts ntexup -i examples/class-themes/projection.ntx show
nuts ntexup -i examples/class-themes/presenter.ntx ntxp -o target/presenter.ntxp
```

Open the [build review](examples/class-themes/build-review.ntx) in the viewer to
try two click groups. Space reveals the build number and status together.
A second press reveals the explanation. Left Arrow hides the last group.

```sh
nuts ntexup -i examples/class-themes/build-review.ntx html-standalone -o target/build-review.html
```

Change the question once in `content.ntx` and render both again. The showcase
slide [One question, two themes](02-pages/0400-styling/0171-theme-switch.ntx)
compares both layouts on a single page.

## Check the showcase layout

```sh
nuts ntexup -i . check --check-layout --strict --diagnostics=target/layout.json
```

The [layout warning example](02-pages/0900-checks-export/0100-layout-check.ntx)
shows how to trace a wrapped label back to its inherited font size and fixed
height. Use the page number and component name to locate the matching style.

## **Viewing the Slides**

Install ntexup from the [main repository](https://github.com/thevpc/ntexup.git).

Clone this repo:

```bash
git clone https://github.com/thevpc/ntexup-doc-slides.git
cd ntexup-doc-slides
```

Compile and open this folder

```bash
nuts ntexup show .
```

Note that you don’t need to clone or download this repository to render it; you can run:


```bash
nuts ntexup show-doc
```

## Related Repositories

- [ntexup](https://github.com/thevpc/ntexup):  
  The core ntexup tool and runtime environment for building text-based presentations and documents.

- [ntexup-templates](https://github.com/thevpc/ntexup-templates):  
  Reusable templates and themes to style and structure your ntexup slides and documents.


## Contributing
Pull requests with new example slides, improvements, or corrections are welcome!
Please follow the style and formatting conventions used in existing slides.

## License
Unless otherwise stated in individual files, all content in this repository is released under the same license as ntexup.

