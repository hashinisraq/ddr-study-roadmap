# DDR4 & DDR5 - Learning

**Basic to Advanced.** A complete, beginner-friendly course on DDR memory, built from the
ground up: start at a single memory bit and scale all the way to DDR4 internals, the DDR5
upgrades, reading the JEDEC specs, hands-on practice, and picking a specialization.
**49 short, illustrated lessons** across 6 phases.

## Read it as a website

The lessons are a static HTML site (hosted with GitHub Pages):

**→ https://hashinisraq.github.io/ddr-study-roadmap/**

Open that link, start at Phase 0 / Lesson 1, and click **Next** through the whole course. Every
lesson has Previous / Next links, a navigation bar to jump between phases, and inline diagrams,
circuits, and waveforms.

> If the link 404s, GitHub Pages isn't enabled yet: in the repo go to
> **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `root`**,
> then wait a minute for the first build.

## The phases

| Phase | Lessons | What it covers |
|-------|:-------:|----------------|
| [0 - Foundations](https://hashinisraq.github.io/ddr-study-roadmap/#phase-0) | 11 | From a single bit upward: the 1T1C DRAM cell, refresh and sense amplifiers, then banks, ranks, the whole stick, DDR clocking, and signaling |
| [1 - DDR4 Core](https://hashinisraq.github.io/ddr-study-roadmap/#phase-1) | 12 | Organization, commands, the bank state machine, timings, refresh, training, electrical, reliability, and module types (UDIMM, SO-DIMM, RDIMM, LRDIMM, plus the DDR5-era CUDIMM, CSODIMM, MRDIMM, CAMM2, LPCAMM2) |
| [2 - DDR5 Delta](https://hashinisraq.github.io/ddr-study-roadmap/#phase-2) | 13 | What DDR5 changed over DDR4 and why: sub-channels, BL16, on-die ECC, DFE, PMIC, new module parts, speed roadmap |
| [3 - Specs & Datasheets](https://hashinisraq.github.io/ddr-study-roadmap/#phase-3) | 3 | How to read the JEDEC specs and real datasheets without drowning |
| [4 - Hands-on](https://hashinisraq.github.io/ddr-study-roadmap/#phase-4) | 5 | Exercises: trace a transaction, redraw the state machine, run a simulator, change timings and predict, read a controller datasheet |
| [5 - Specialization](https://hashinisraq.github.io/ddr-study-roadmap/#phase-5) | 5 | Pick a track: controller / validation / signal integrity / firmware / architecture |

## Repository layout

```
index.html                              course home page (links every lesson)
assets/lesson.css                       shared styling for the home page and lessons
phase-0-foundations/lessons/            lesson pages (.html), one folder per phase
phase-1-ddr4-core/lessons/
phase-2-ddr5-delta/lessons/
phase-3-specs-and-datasheets/lessons/
phase-4-hands-on/lessons/
phase-5-specialization/lessons/
.nojekyll                               makes GitHub Pages serve the files as they are
```

Each lesson is a plain HTML page with inline SVG diagrams and the one shared stylesheet - no
build step, no dependencies. To read offline, just open `index.html` in any browser.

## A note on the JEDEC specs

The official DDR4/DDR5 standards (JESD79-4, JESD79-5) are **copyrighted** and are **not**
included in this public repository (see [`.gitignore`](.gitignore)). Download them for free,
with an account, from [jedec.org](https://www.jedec.org). Phase 3 explains how to read them.

## License / use

Educational material written for self-study. The explanations and diagrams here are original;
the JEDEC standards they describe belong to JEDEC and are not distributed here.

---

&copy; 2026 [Hashin Israq](https://hashinisraq.com). All rights reserved.
