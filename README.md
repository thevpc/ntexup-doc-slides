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

## Render the same content with two themes

The [question and answer](examples/role-themes/content.ntx) declare three roles.
The [handout](examples/role-themes/handout.ntx) puts them side by side.
The [projection](examples/role-themes/projection.ntx) stacks them and reveals
the answer after one second. The [presenter version](examples/role-themes/presenter.ntx)
waits for a click before revealing the answer. From this directory, run

```sh
nuts ntexup -i examples/role-themes/handout.ntx pdf -o target/handout.pdf
nuts ntexup -i examples/role-themes/projection.ntx show
nuts ntexup -i examples/role-themes/presenter.ntx ntxp -o target/presenter.ntxp
```

Open the [build review](examples/role-themes/build-review.ntx) in the viewer to
try two click groups. Space reveals the build number and status together.
A second press reveals the explanation. Left Arrow hides the last group.

```sh
nuts ntexup -i examples/role-themes/build-review.ntx html-standalone -o target/build-review.html
```

Change the question once in `content.ntx` and render both again. The showcase
slide [One question, two themes](02-pages/0040-elements/0020-base/0171-theme-switch.ntx)
compares both layouts on a single page.

## Check the showcase layout

```sh
nuts ntexup -i . check --check-layout --strict --diagnostics=target/layout.json
```

The [layout warning example](02-pages/0040-elements/0020-base/0170-layout-check.ntx)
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

