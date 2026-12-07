# HANDOFF: Open-SERDES Tutorial

State and next steps for whoever picks this up (human or agent). Update it at the end of every task.
This file is excluded from the Jekyll site (`_config.yml` → `exclude`).

## Local copy

The SerDes project folder moved to `/Users/kithminrw/BRICD/SerDes Project/`. The user deleted the old checkout on
24 Nov 2026 to save disk space, and it was cloned again on 7 Dec 2026 into
`/Users/kithminrw/BRICD/SerDes Project/serdes-tutorial`, the folder the `serdes` preview in
`/Users/kithminrw/BRICD/SerDes Project/.claude/launch.json` mounts. In a fresh clone run
`mkdir -p book/_build/tutorial/chapters` before the first LaTeX build.

## How the site is built (read first)

- The LaTeX book in `book/` is the source of truth. `tools/build_site.py` (needs TeX Live, pandoc ≥ 3,
  poppler) regenerates `chapters/`, `appendices/`, `parts/`, `preface.html`, `references.html`.
  **Never hand-edit those pages**: the next build overwrites them.
- On the site the labs are their own top-level section, like a part (`/labs/`, after Part V), not Chapter 16
  under Part V. `tools/split_labs.py`, run by `build_site.py` before `insert_demos.py`, splits the generated
  Chapter 16 page into `labs/index.html` (lead, objectives, Table 16.1 with links, "Where to go next") and one
  page per lab (`labs/lab-N.html`), relinks the rest of the site and leaves a forwarding stub at the old
  `/chapters/16-hands-on-labs-with-serdespy/` address. The PDF keeps Chapter 16 and its 16.x numbers.
- pandoc and poppler are not installed on the maintainer's Mac (the user said "not now" to Homebrew), so rebuild the
  site in Docker (first done 24 Nov, approved by the user). Compile the book locally first (TeX Live is installed;
  in a fresh checkout `mkdir -p book/_build/tutorial/chapters`, then from `book/`:
  `latexmk -pdf -interaction=nonstopmode -shell-escape -outdir=_build tutorial.tex`), then from the repo root:
  `docker run --rm -v "$PWD":/site -w /site --entrypoint sh pandoc/core:3.6 -c 'apk add --no-cache -q python3
  poppler-utils >/dev/null && python3 -u tools/build_site.py --no-latex'` (about 11 s). pandoc 3.6 writes table rows
  without the old `class="odd|even"`, which nothing styles; `build_site.py` and `split_labs.py` accept both forms.
- Every page Jekyll serves needs a layout: plain Jekyll gives none unless `_config.yml`'s `defaults` cover the path
  (they cover `chapters/`, `appendices/`, `parts/`, `labs/`, `preface.html`, `references.html`), so any other page
  must say `layout: default` in its front matter. `/demos/` was served bare for this reason until 19 Nov.
- Preview: Jekyll in Docker (`ruby:3.3`), e.g. `docker run --rm -p 4007:4007 -v "$PWD":/site -v serdes-gems:/usr/local/bundle -w /site ruby:3.3 sh -c 'bundle install && bundle exec jekyll serve --host 0.0.0.0 --port 4007'`
  → http://localhost:4007/serdes-tutorial/ . `preview_start serdes` runs that from `/Users/kithminrw/BRICD/SerDes Project/.claude/launch.json`.
  Revert `Gemfile.lock` after a Docker build.
- Work on a branch, merge into `main` with a merge commit (see `git log`); a push to `main` deploys the public site.
- Several Claude sessions may share this folder. For a task of its own use a worktree
  (`git worktree add -b NAME ../serdes-tutorial-NAME origin/main`) and its own preview port, `git fetch` right before
  merging (main once moved between a check and a merge), and remove the worktree afterwards (`rm -rf` the folder, then
  `git worktree prune`). git here is 2.15: no `git worktree remove`, no `git merge -F` (use `-m`), no
  `git branch --show-current`.

## Book and site: open items outside the demos (updated 24 Nov 2026)

Done since 19 Nov, for context (nothing to do):
- 7 Dec: the Intro Slides page (`/slides/`, `slides.md`, `assets/slides/`, the deck PDF, `tools/build_slides.py`
  and `tools/slides_notes.json`) is removed at the user's request; the deck lives in Google Slides only. Appendix E
  and the bibliography no longer cite Shekhar, Palermo and Hanumolu's *High-Speed Data Links*. `assets/figs/analog/`
  stays: the deck loads its schematics from there.
- Section 14.5.3's supply resonance ("Supply and ground pins" and Worked Example 14.3, `we:ch14-pdn`; energy per bit
  is now Worked Example 14.4) is on the site and in the PDF since the Docker rebuild (`9d8bfec`).
- Chapter 1 has Figure 1.4, per-lane rate against reach for real standards with lines of constant rate × reach, and
  Figure 1.5, a backplane link with the job it must do (`figsrc/ch01_figs.py`, reaches and sources in its comments and
  in the caption). They follow Figures 1 and 2 of the Open-SerDes proposal PDF the user shared; its
  Figure 3, a SerDes block diagram, is already Figures 1.2 and 1.3. The specnote box is now unbreakable.
- `tools/split_labs.py` passed its first real rebuild (24 Nov) after a fix for pandoc 3.6, which drops the table-row
  classes; it now asserts that all seven Table 16.1 rows got a title.
- On thebricd.org (repo `~/BRICD/bricd-org.github.io`, commits straight to `main`) the Open-SERDES card, Project 03,
  links "Read the design tutorial" to this site (`8400c2f`), like Project 01 does for Open-BioAFE.

Still open:

1. **Proposed corrections to Section 14.5.3, not made (waiting for the user).** A package study (the REF `channel()`
   with a die pad C, a bond-wire L and 0.25 pF of lead and board land at each end; best PDA eye over the book's
   3-tap FFE, 0–12 dB CTLE and 2-tap DFE ranges, 120 cursors) found:
   - In a 7 × 7 mm QFN-48 the lead tips are ≈ 3.1 mm from the centre and a 2 × 2 mm die's pads ≈ 0.95 mm, so the
     high-speed wires are ≈ 2.3–2.5 mm (≈ 2.5 nH) and corner pins ≈ 3 mm: the "≤ 1 mm" in Table 14.2 and Fig 14.7
     cannot be met with that die in that package. Options: a QFN-32 5 × 5 mm (≈ 1.3 mm; the pin list still fits), an
     off-centre die, two parallel wires, chip-on-board, or probing the bare die first.
   - REF has no package and uses 300 fF pads, where Chapter 9 estimates 0.63 pF, so the 5 Gb/s voltage budget
     (76 mV against 50 mV) leaves both out.
   - Worked Example 14.2 treats the wire alone (2.5 nH → RL 8.7 dB); with the pad and lead capacitance around it the
     section is close to 50 Ω and RL stays ≥ 12 dB (Chapter 3's artificial-line remark already says so).
   - PDA eye after EQ on REF: 124 mV as in the book, 117 mV with 0.63 pF pads, 122 / 119 / 118 mV with 1.2 / 2.5 /
     3.2 nH wires. Loss at 5 GHz: −30.1 / −31.5 / −30.3 / −32.4 / −34.9 dB. So the package costs ≈ 5 mV at 5 Gb/s and
     matters for the 10 Gb/s target.
   - The biggest unknown is TX → RX crosstalk inside the package: a rough coupled-pair estimate gives a few mV to
     ≈ 15 mV at the RX pad against 26 mV of slack. Simulate the bond wires in openEMS and separate the pairs.
   - The test board (QFN footprint and launch, via stubs, SMA) is part of the measured channel: de-embed it or
     design its traces to REF's loss.
   The study script lived in a session scratchpad and is gone; it is ≈ 150 lines (common.py's `channel()` written as
   numpy ABCD matrices, the package sections and a grid search) and quick to rebuild.
2. **`thebricd.org` without www does not resolve** (no DNS record; `www.thebricd.org` → `bricd-org.github.io`
   works). The PDF cover and page footers print "thebricd.org", and the Open-BioAFE flyer's footer address uses it.
   The fix is at the domain registrar (GitHub Pages' apex A records or a redirect to www), not in this repo.
3. **PLL chip area: use 0.347 mm².** The user confirmed it (24 Nov); Chapter 14 (`smacd2026pll`), thebricd.org and
   the PLL flyer use it. Other numbers exist: the arXiv text and Table I of the SMACD 2026 paper (2607.08852) say
   930 × 666 µm ≈ 0.619 mm²; the project README quotes 660 × 526.5 µm ≈ 0.347 mm² as the paper's floorplan and
   measures its current GDS, "a different floorplan", at 907 × 670 µm ≈ 0.608 mm².
4. **After every LaTeX change:** compile the book, run the Docker build and crawl the site for broken links and
   anchors (see "How the site is built"; on 24 Nov: 40 pages, 4582 links, none broken).
5. **Outside this repo** (not posted; posting is the user's): LinkedIn flyers and captions in `~/BRICD/LinkedIn`:
   `OpenSERDES_smear_flyer*` (the REF pulse response; `make_flyer.py` recomputes REF and stops unless it matches the
   book) and `BRICD_PLL_2G4_flyer*` (thebricd.org Project 05, the 2.4 GHz PLL; `flyer.html` + `render.sh`, facts from
   arXiv 2607.08852, the project README and the team's LinkedIn post).

## Interactive demos (started 15 Nov 2026)

The user asked for interactive demos in every chapter, "as many as possible", to break down the complex
concepts, in the style of the BRICD Open-BioAFE tutorial (https://www.thebricd.org/biomedical-ic-design/,
local repo `~/BRICD/biomedical-ic-design`, which has 14 of them).

### Framework (same pattern as Open-BioAFE)

- `assets/css/demos.css`: navy panel (`.bd`), sliders, segmented buttons, scopes, readouts, captions.
- `assets/js/demos.js`: `window.BD` plot helpers (canvas frame with lin/log axes, line, hline, vline, dot,
  eng formatting, radix-2 FFT, Gaussian RNG, seeded RNG, `bind` sliders, `seg` buttons, `toggle`, `observe`).
- `assets/js/serdes-link.js`: `window.SL`, the link engine shared by the channel/EQ demos. A JS port of
  `book/tutorial/code/common.py` (`channel()`, `ctle()`, impulse and 1-UI pulse response, cursors, PDA eye,
  PRBS, erfc/Q). **It must reproduce the book**: REF = −17.4 dB at 2.5 GHz, p0 = 0.340 V at 6.82 ns,
  p1/p0 = 53.5 %, p−1 = 0.049, cumulative ISI 0.501 V by k = 10 (+0.093 V tail), 2-tap ZF taps
  [0.652, −0.349]. Check these in the browser console before relying on it.
- `_includes/demos/assets.html` loads the CSS/JS **once per page**: `insert_demos.py` adds it just before the first
  demo in document order, so demo includes must NOT include it themselves (removed from all on 18 Nov). It also
  writes `demos.md` (the /demos/ index page, nav_order 1.5, generated from the registry and each include's
  aria-label and "// try it ·" head: do not edit by hand). Each demo is `_includes/demos/<name>.html`: one `.bd`
  block plus one IIFE, no external libraries, readouts with `aria-live`, works at 375 px and in dark mode.
  Captions are set from JS, so use HTML `<sub>/<sup>`, not `\( \)` maths (KaTeX renders only at load).
- **Every demo ends with "Three things to try" and "Check yourself"** (same pattern as the photonics tutorial): right
  after the caption line, a `<div class="bd-try">` with three numbered tries (bold title + what to do + the numbers the
  readouts then show) and a `<div class="bd-check">` with one question and 3 answers, exactly one with `data-correct`,
  each with a one-line plain-text explanation in `data-why` (shown via textContent, so no HTML there). Styles in
  `demos.css`, one page-wide click handler in `demos.js`; no per-demo script. Every number in a try must be read off the
  demo itself, not the book: drive the controls from the console (set `input.value` + dispatch `input`, click the
  `data-*` preset buttons) and read `.bd-read [data-o]`.
- **Placement survives rebuilds**: `tools/insert_demos.py` holds the registry (`DEMOS`: page slug, demo name,
  anchor) and inserts `{% endraw %}{% include demos/NAME.html %}{% raw %}` between `<!-- demo:NAME -->`
  markers after the anchor's figure (`after: "fig:..."`), at the end of a section (`end: "sec:..."`) or just
  before a heading of any level, e.g. a `\paragraph` `<h5>` (`before: "ID"`).
  It strips old markers first, so it is idempotent. `build_site.py` calls it at the end of `main()`;
  run it by hand after adding a demo: `python3 tools/insert_demos.py`.
- Every demo must reproduce the numbers its chapter quotes at its default settings (the numbers are listed
  below). The LaTeX/PDF stays unchanged; demos are web-only.

### Proposed demos (status: `todo`, `wip`, `done`)

Priority: ★ = build first (the hardest concepts, or reused by later demos).

**Ch 1 · Why serial links?**
1. `skew` · Parallel bus vs serial link (Worked Ex 1.1): bit rate, lane count, skew σ → valid window of a bus
   shrinks to zero while a serial lane keeps its eye. After fig:ch1-parser. **done** (10 mm → 67 ps: 2.1 % at
   312.5 Mb/s, 33.5 % at 5 Gb/s; 16 lanes)
2. `ratechain` · Follow the rates (Ex 1.2): pick serialization ratio and line rate → word clock, PLL, half-rate
   clock, UI, f_N (16 × 312.5 Mb/s → 5 Gb/s, 2.5 GHz, 200 ps). After fig:link-anatomy. **covered by `clockplan`**,
   also placed there
3. `fo4ui` · How many gate delays fit in a UI: bit rate slider; bars for CMOS FO4 (42/55 ps) vs HBT CML (~2 ps,
   loaded ×several); full/half/quarter rate (Fig 1.6, 9.2). After fig:ch1-speed. **covered by `fo4rule`**
4. `epb` · Energy per bit (Key eq 1.x): power and rate sliders, pJ/bit compared with published links. **done**
   after fig:ch1-glance (50 mW at 5 Gb/s = 10.0 pJ/b; iso-pJ/b lines; published-link points not added)

**Ch 2 · Signals and systems**
5. ★ `nrzpsd` · NRZ spectrum: sinc² PSD, cumulative power; drag a cursor frequency → % power below it
   (77 % below f_N, 90 % below f_b, −3.9 dB at f_N). After fig:ch2-psd. **done** (77.4 %, 90.3 %, −3.9 dB)
6. `lfsr` · Step an LFSR: 7-stage register animates bit by bit; choose PRBS7/9/15/31 taps; run-length histogram
   builds up (32, 16, 8 … runs); period 127. Placed after fig:ch2-prbs. **done** (period 127, 64/63, longest run 7)
7. `onepole` · Bandwidth ↔ rise time: f3dB slider; Bode and step response; 10–90 % = 0.35/f3dB (140 ps = 0.7 UI
   at 2.5 GHz). After fig:ch2-onepole. **done** (140 ps = 0.70 UI, −3.0 dB at f_N, 913 mV worst eye)
8. ★ `superpos` · Build the waveform from pulses: edit a bit pattern by clicking; each bit's shifted pulse drawn,
   sum shown with sample dots (334 mV vs 156 mV for the 10 dB line). After fig:ch2-superposition. **done** (14
   clickable bits, 10 dB line or REF; the book's 334/156 mV come from its own pattern, not reproduced exactly)
9. ★ `isieye` · One-pole ISI and the eye: τ slider (0.1–1.5 UI) → pulse, cursors, PRBS7 eye, measured opening vs
   2A(1 − 2e^(−Tb/τ)) (987/729/265 mV at τ = 0.2/0.5/1 UI). After fig:ch2-isi-tau. **done** (`isieye`)
10. `eyefold` · Fold the waveform: animate 2-UI windows dropping onto the eye; persistence slider. After
    fig:ch2-eye-fold. **done** (τ 0.45 UI, PRBS7, 1–126 windows, animate; eye 783 mV)
11. `berq` · BER cliff: EH and σn sliders → Gaussian tails, Q, BER (Q = 7.03 ↔ 1e−12, 16.9 dB, ~3 decades/dB).
    After fig:ch2-ber. **done** (Q 7.03, 16.9 dB, 1.0e−12, 3.28 min between errors at 5 Gb/s)
12. `bathtub2` · Bathtub from edge jitter: RJ slider → BER vs phase, opening at 1e−12 (0.72/0.45 UI at 0.02/0.04 UI).
    After fig:ch2-bathtub. **done** (transition density 0.5: 0.72 / 0.45 UI at 0.02 / 0.04 UI rms)

**Ch 3 · The channel**
13. `tline` · When is a wire a transmission line: rise time and length → t_d vs t_r/6 rule; FR-4 delay
    (Ex 3.1). End of sec3.2.1. **done** (6.67 ps/mm, 1.25 mm at 50 ps, 334 nH/m, 133 pF/m)
14. `skin` · Skin depth and R(f): frequency slider; δ vs thickness; R_DC 7.7 Ω/m → 46 Ω/m at 2.5 GHz. After
    fig:ch3-skin. **done** (7.7 → 45.8 Ω/m, onset 56.9 MHz; perimeter-skin model)
15. ★ `lossbuild` · Build the channel loss: sliders for k_R, tanδ, ε_r, length, pad C → conductor (√f) and
    dielectric (f) loss in dB/in and total |S21| (REF −17.4 dB; 0.44 dB/in). Uses SL. After fig:ch3-loss. **done**
    (REF 0.438 dB/in; presets smooth 5-mil stripline k_R 29 → 0.332, low-loss tanδ 0.0045 → 0.153, as Fig 3.4)
16. ★ `bounce` · Lattice diagram: R_S, Z0, R_L sliders → animated bounce diagram and load voltage (25/50/100 Ω:
    0.889, 0.790, 0.8 V). After fig:ch3-bounce. **done** (0.667 launched, 0.889 first step, 0.800 final)
17. `padrl` · Pad C and return loss: C_p and bondwire L → |S11| vs f, 10 dB line, echo in the pulse response
    (2t_d = 6.7 UI). After fig:ch3-pad. **done as `padbond`** (return loss of wire, pad and both; 0.63 pF → 12.4 dB;
    the pulse-echo part is not modelled)
18. `viastub` · Via stub notch: stub length → quarter-wave null f = c/(4L√ε_eff) (6 mm → 6.2 GHz) over the NRZ
    lobe. After fig:ch3-via. **done** (6.2 GHz at 6 mm, ε_eff 4; 5/10/25 Gb/s presets)
19. `tdr` · TDR explorer: place an L bump and a C dip, rise-time slider (Fig 3.9). After fig:ch3-tdr. todo
20. ★ `s21pulse` · From S21 to the pulse: loss slider over the LOSS_FAMILY (5–30 dB) → |S21|, pulse, cursors,
    p1/p0 (46 % at 15 dB; REF 53.5 %, p0 = 0.340 V). Uses SL. After fig:ref-pulse. **done** (REF −17.4 dB, 6.82 ns,
    0.049/0.340, 53.5 %, PDA −161 mV; 10 dB line 0.020/0.556; length and pad-C sliders)
21. `ifftpit` · IFFT pitfalls: df, f_max, window and missing DC → how the cursors change (Pitfall box). todo

**Ch 4 · Link budgets**
22. ★ `pda` · Peak distortion analysis: cursor bars with cumulative ISI; worst-case pattern built live;
    truncation slider (13 cursors hides 90 mV; −126 mV worst sample). After fig:ch4-pda. **done** (Σ 0.501 V,
    −161 mV, full tail −255 mV, 94 mV hidden; with 2-tap FFE main 209 mV, PDA 150 mV / 125 mV full)
23. ★ `isipdf` · ISI distribution by convolution: add cursors one at a time, watch each spike split; noise σ;
    log y (6 % of 1s below threshold unequalized). After fig:ch4-isipdf. **done** (6.1 % below, −126 mV worst;
    FFE: ends at 60 mV at 1e−12 vs PDA 63 mV; spikes drawn while ≤ 32 patterns and no noise)
24. `stateye` · Statistical eye: noise σ, RJ, DJ sliders → BER contours 1e−3…1e−12, eye height/width at 1e−12
    (119 mV, 0.59 UI). After fig:ch4-stateye. todo
25. `waterfall` · Margin budget waterfall: drag each impairment (residual ISI, noise, offset, jitter, crosstalk)
    → linear vs RSS margin (76 vs 89 mV). After fig:ch4-waterfall. **done as `margin`** (76.4 mV linear at the book
    values; 82.3 mV with Ex 10.3's 1.08 mV; statistical 89 mV quoted, not recomputed)
26. `pam4` · NRZ or PAM4: line length → loss at 2.5 and 1.25 GHz, Δ vs 9.54 dB, crossover 1.37 m (23.8 dB).
    After fig:ch4-pam4. **done** (REF Δ 7.0 dB, NRZ by 2.6 dB, crossover 1.37 m / 23.8 dB)

**Ch 5 · Equalization fundamentals**
27. `zfnoise` · Inverse channel and noise: equalize-to frequency slider → flat product and noise gain
    (12.1 dB to f_N, 22.5 dB to 2f_N). After fig:ch5-inverse. **done** (Eq 5.1 on REF: 12.1 / 22.4 dB)
28. `cable` · Cable model: loss slider → zero-phase pulse, main cursor, PDA half-eye; eye closes ~14 dB.
    After fig:ch5-cable. **done** (Eq 5.3/5.4 Lorentzian: 15 dB → k_d l 691 ps, 0.470, 0.153, 0.043, Σ 0.527)
29. ★ `whoowns` · Who removes which cursor: toggle TX pre-tap, CTLE, DFE taps on the REF pulse; colour-coded
    pre/post/tail ownership; PDA eye after each. After fig:ch5-anatomy. **done** (toggles c−1 −0.08, c1 −0.20,
    CTLE 8 dB, 2-tap DFE; PDA over 63 cursors: −242 → 31 (DFE) → 78 (CTLE+DFE) → 83 mV (+pre-tap))

**Ch 6 · TX FFE**
30. ★ `ffe` · FFE playground: c−1, c0, c1 sliders under Σ|c| = 1 → TX waveform, pulse after REF, cursors, PDA
    eye (2-tap ZF [0.652, −0.349] → 163 mV open; 3-tap [−0.085, 0.596, −0.319]). After fig:ch6-ref. **done**
    (163 / 145 mV PRBS7 eyes, −78 mV without FFE, presets −3.5/−6 dB; ZF taps solved live the Lab 3 way)
31. `deemph` · De-emphasis in volts: dB slider → transition/run levels, PCIe presets (−3.5/−6 dB). After
    fig:ch6-deemph. **done inside `ffefreq`** (−6 dB: 0.751/−0.249, ±500/±251 mV; −3.5 dB: ±334 mV)
32. `ffefreq` · FFE frequency response: peaks at f_N, periodic in f_b; cascade with REF stays −17.4 dB at f_N.
    After fig:ch6-ffefreq. **done** (cascade −17.4 dB at f_N for every setting)
33. `zfsolve` · Zero forcing step by step: pick which cursors to force → matrix, taps, new ISI at k = −2/+3.
    After fig:ch6-zf. **done** on REF (0–2 pre, 1–4 post taps; Lab 3 taps reproduced; matrix not displayed)

**Ch 7 · CTLE**
34. `rlc` · RLC peaking: ζ slider → impedance peak (16.6 dB at ζ = 0.2) and ringing step (2.7×). After fig:ch7-rlc.
    **done** (16.6 dB, 2.74×)
35. ★ `ctlebode` · Degenerated pair designer: g_m, R_S, C_S, R_D, C_L → zero/poles, ideal vs realized boost at f_N
    (14 dB ideal, 10.9 dB realized for the Lab 4 values). After fig:ch7-bode. **done** (Ex 7.1: 14/10.9 dB; Ex 7.2:
    DC 7.8, |H(f_N)| 14.8, realized 7.0 dB, peak 4.3 GHz; fixed: 17.1 ideal, 10.0 realized)
36. ★ `ctleref` · CTLE on REF: peaking slider 0–20 dB → pulse, cursors, PRBS eye; best 14 dB (113 mV),
    over-equalization > 16 dB; shaded 0–12 dB range. Uses SL. After fig:ch7-ref. **done** (14 dB: 113 mV,
    main cursor −7.6 dB vs 0 dB, p1 < 0 above 16 dB; eye-vs-peaking curve)
37. `ctlefix` · Ideal vs realized boost (Ex 7.2): 10 dB promised, 7.0 dB realized; move f_p1 to 2f_N. After fig:ch7-we6.
    **covered by `ctlebode`** (presets Ex 7.2 and Ex 7.2 fixed)

**Ch 8 · DFE and adaptation**
38. ★ `dfe` · DFE step-through: bit by bit, decisions fed back, summer waveform; tap count; error propagation
    toggle (a wrong decision doubles ISI). After fig:ch8-cancel. **done** as `dfe` (REF + 8 dB CTLE: data level
    91.6 mV, taps 27.6/11.8 mV, eye 60 → 129 mV with 2 taps; no step-through or error propagation yet)
39. `tap1` · Tap-1 timing budget: clk-Q, summer settling, setup sliders vs 1 UI and 0.5 UI; unroll toggle
    (140 ps direct). After fig:ch8-timing. **done** (Ex 8.2: 30+10+60+20+20 = 140 ps, 60 ps slack; unrolled 80 ps)
40. ★ `sslms` · Sign-sign LMS live: μ, noise, pre-cursor sliders → taps converge to 91.6/27.6/11.8 mV, wander
    when p−1 is uncancelled. After fig:ch8-sslms. **done** (Worked Ex 8.3 set-up: PRBS13, 4 mV, μ 0.25 mV, start
    d_lev 50 mV; w1 within 2 mV after 277 UI (book ~310), no decision errors; extra pre-cursor slider shows the wander)
41. `partition` · Equalizer partition vs loss: pick strategies → PDA eye vs loss (134 mV at REF). After fig:ch8-partition. todo

**Ch 9 · Transmitter**
42. `fo4rule` · 8-FO4 rule: FO4 and serialization ratio → max bit rate bars. After fig:ch9-fo4. **done**, also
    placed in Ch 1 after fig:ch1-speed in place of `fo4ui` (42 ps: 2.98 GHz clock, UI = 4.8 FO4, half-rate +19 %;
    55 ps: −9 %)
43. `muxtiming` · Half-rate 2:1 mux timing: clock duty cycle and data skew → output eye, DCD. After fig:ch9-mux. todo
44. ★ `term` · Termination choices: series/parallel/double, mismatch slider → launched level and echoes.
    After fig:ch9-term. todo
45. `cmlsst` · CML vs SST current: swing and de-emphasis → supply current and power (4×; 1.38× SST at 6 dB).
    After fig:ch9-current. **done** (Eq 9.3: 20 mA/50 mW vs 6 mW at 1 V_ppd, 16 mA/40 mW vs 4.8 mW at 0.8 V;
    the 1.38× SST de-emphasis penalty is not modelled yet)
46. `ffecurr` · Tap currents: preset → I−1, I0, I1 summing to 20 mA, output levels. After fig:ch9-ffe. **done** (Ex 9.4:
    −6 dB = 24 + 8 cells, 15/5 mA, 1.0/0.5 V_ppd; 32 cells of 0.625 mA, quantized)
47. `tcoil` · Pad C and T-coil: C_p → return loss (0.85 pF limit) and pole (10.1 → 14.3 GHz). After fig:ch9-pad. **done**
    (Eq 9.6 at 0.63 pF: L1 = L2 0.59 nH, M 0.20 nH, C_B 79 fF, 10.1 → 14.3 GHz; T-coil response idealized)

**Ch 10 · Receiver front-end and samplers**
48. ★ `regen` · Latch regeneration: input ΔV, τ, A_int → exponential output on log axis; decision time
    (t1 40 ps, A 3, τ 13 ps). **done inside `latch`** (109 ps at 1 mV, 169 ps at 10 µV)
49. `aperture` · Sampling aperture: StrongARM vs CML weighting functions, centroid shift (23 ps). After fig:ch10-aperture. todo
50. ★ `meta` · Metastability: regeneration time and stage count → P(error) (4.2e−5 at 140 ps; HBT 110 ps → 1e−12).
    After fig:ch10-meta. **done as `latch`** (4.2e−5; 8.7e−14 with two extra stages; HBT CML 4.2e−16)
51. `offsetcal` · Offset calibration: Monte Carlo σ = 4.9 mV, DAC bits/range → trimmed spread, yield of
    4-sampler receivers (24 % untrimmed). After fig:ch10-offset. **done** (spec ±5.1 mV: 70 % / 24 % raw, ~100 %
    trimmed; LSB 2·3σ/32 = 0.92 mV as in Fig 10.9)
52. `calloop` · Calibration loop animation: counter steps the DAC until toggling (LSB 0.91 mV). After fig:ch10-cal. todo
53. `sens` · Sampler sensitivity budget (Ex 10.3): noise, offset, hysteresis → minimum input. End of sec:ch10-noise.
    **done inside `margin`** (also placed there: V_sens = 14.1 + 5 + 0.9 = 20 mV)

**Ch 11 · Jitter**
54. `tie` · TIE, period and cycle-to-cycle jitter from edges (Ex 11.1): drag six edges. After fig:ch11-tie. **done**
    (Ex 11.1: 2.00 pp / 0.69 / 1.42 / 3.00 ps; plus locked and free-running random clocks; edges not draggable)
55. `slope` · Noise to jitter: σ_v and slew → σ_t (0.4 → 0.1 V_ppd = 4×). After fig:ch11-slope. **done**
    (3.14 mV/ps at 0.4 V_ppd; 300 noisy edges measured against σ_v/SR)
56. ★ `dualdirac` · RJ ⊗ DJ convolution and the dual-Dirac fit: DCD, ISI, RJ sliders → PDF on log axis, TJ(BER)
    (DJδδ 15.6 ps vs DJpp). After fig:ch11-hist. **done** (DCD/sinusoidal/uniform DJ ⊗ RJ, exact tail sums;
    fit b = 0.5Q((t−μ)/σ) over 1e−4…1e−12: DCD returns DJpp and σ exactly, sinusoidal 17.5 of 20 ps; does not
    reproduce the book's 15.6 ps case, whose DCD+ISI mix is not specified)
57. ★ `bathtub` · Bathtub builder: DJδδ, σ_RJ → eye width at 1e−12 (0.71/0.59/0.45 UI at 1.32/3/5 ps). After
    fig:ch11-bathtub. **done** (TJ 58.6 ps; 0.71/0.59/0.45 UI at σ 1.32/3/5 ps, DJδδ 40 ps)
58. ★ `pnjitter` · Phase noise to jitter: drag the PN profile and integration limits → rms jitter (1.01 ps from
    10 kHz, 0.61 ps above …). After fig:ch11-pn. **done by reusing `pllnoise`** (it has the integration-limit slider)
59. `jbudget` · Jitter budget: each DJ/RJ term → TJ 58.6 ps, 0.71 UI eye. After fig:ch11-budget. **done** (Table 11.1
    rows: DJ 8+6+6+20 = 40, RJ RSS 1.32, TJ 58.6 ps = 0.293 UI, eye 141 ps)

**Ch 12 · PLL**
60. `pfd` · PFD/CP waveforms: phase offset → UP/DN pulses, dead zone with T_rst. After fig:ch12-pfd. **done**
    (Ex 12.1 values: 1 ns → 200 fC, 3.8 mV on C1, 10 µA average)
61. ★ `pllloop` · Loop designer: I_CP, R, C1, C2, K_VCO, N → open-loop Bode, PM (60° at 1 MHz), closed-loop
    peaking, step response (ζ 0.5 → 30 % overshoot). After fig:ch12-loop. **done** (Ex 12.1 exactly: 1.00 MHz,
    60.0°, 1.56 MHz, 1.7 dB, f_n 537 kHz, ζ 1.00; Ex 12.2 preset 3.00 MHz, 4.69 MHz; time-domain step response)
62. ★ `pllnoise` · Optimum bandwidth: f_u slider → ref/CP (low-pass) and VCO (high-pass) contributions,
    integrated jitter (1.01 ps minimum near 3 MHz). After fig:ch12-noise. **done** (60° loops of Eq 12.2,
    VCO −100.8 dBc/Hz·(1 MHz/f)², floor −110: 1.73/1.27/1.03/1.00/1.13 ps at 0.5/1/2/3/6 MHz vs book
    1.91/1.34/1.06/1.01/1.14; 3 MHz split 0.69/0.72 ps (book 0.71/0.72); the 0.5 MHz gap suggests the book's
    VCO model has more close-in noise; integration-limit slider included, so `pnjitter` can reuse this)
63. `leeson` · Leeson's model: Q, amplitude, F → L(1 MHz) (−122 dBc/Hz vs quoted −100.8). After fig:ch12-leeson. **done**
    (R_p 1.06 kΩ, P_sig = V²/2R_p, −122.3 dBc/Hz, 21.5 dB excess)
64. `ppf` · Polyphase filter: RC spread and frequency → I/Q amplitude and phase error, 1 vs 2 stages. After fig:ch12-poly. todo
65. `lock` · PLL acquisition animation: phase/frequency step, V_ctrl settling. todo

**Ch 13 · CDR**
66. `alex` · Alexander PD: drag the clock phase across a transition → early/late votes. After fig:ch13-alex. **done**
    (S1/S2/S3 truth, no-transition abstain, jitter → 1000-edge vote counts)
67. ★ `bbgain` · Bang-bang gain linearized by jitter: σ_j slider → smoothed sign, slope √(2/π)/σ_j. After fig:ch13-bbchar.
    **done** (edge histogram split early/late, erf characteristic, tangent, linear range)
68. ★ `jtol` · Jitter tolerance vs mask: K_P, K_I, latency → JTOL curve over the mask (dips at 1–2 MHz). After fig:ch13-jtol.
    **done** (Eq 13.4 estimate TM + 2S/ω, S = 2.44e6 UI/s at K_P 1/8, mask, first-order linear CDR, and the book's
    simulated points 3.0/1.08/0.51/0.32 UI as gold dots; a real JTOL sweep by simulation is still todo)
69. ★ `pi` · Phase interpolator: linear vs sin/cos weights, bits → phasor, INL (±4.1° vs ±0.55°). After fig:ch13-pi.
    **done** (18.43° at α = 1/4, ±4.07° = 4.52 ps linear, ±0.55° with 6-bit sin/cos; phasor drawing not yet eyeballed)
70. ★ `cdrsim` · Live PI-CDR: ppm offset, K_P, K_P/K_I, step count → PI code wrap, phase error, lock time
    (+200 ppm locks in 0.2 s). After fig:ch13-sim. **done** (Section 13.6 model: 8-vote majority, P+I, D = 1, RJ
    1.32 ps, ±10 ps DDJ, start 74 ps off: lock 0.15 µs (book 0.19), 2.5 ps rms (book 2.5–2.6), integral 202 ppm;
    integer K_P 10.1 ps rms (book 10.7); no-integral preset slips above the 488 ppm slew limit). Note: in the
    extracted book text the µ of µs is lost in places ("0.2 s" means 0.2 µs).

**Ch 14 · Architecture**
71. `clockplan` · Clock plan explorer: line rate → every clock in Fig 14.2 (2.5 GHz, 1.25 GHz, 625 MHz, 312.5 MHz). After fig:ch14-clock.
    **done** (N = 50 at 5 Gb/s, 100 at 10 Gb/s; flags the CDR loop clock reaching 1.25 GHz and fractional N)
72. `budget10g` · Design for 10, guarantee 5: rate and length → PDA eye and timing budget (Fig 14.4). After fig:ch14-rate. todo
73. `bondwire` · Bond-wire length (Ex 14.2): L per mm and C_pad → resonance and return loss. End of sec14.5.3.
    **done as `padbond`** (1/2.5/3 mm → 16.2/8.7/7.4 dB; 1 mm at 5 GHz 10.5 dB; 2.5 nH + 1 pF artificial line)
74. `power` · Power budget: currents per block → total power and pJ/bit (Fig 14.8). After fig:ch14-power. **done**
    (Ex 14.3: 216 mW, 43.2 pJ/b; SST 172 mW, 34.4 pJ/b; Purdue 219 pJ/b; per-block table rows not itemized)

**Ch 15 · Flow**
75. `mcruns` · How many Monte Carlo runs (key eq): yield target and confidence → N. End of sec:testbenches. **done**
    (Δσ/σ ≈ 1/√(2N): 200 runs 4.9 ± 0.25 mV, 50 runs 10 %; 200 repeated sets confirm it)
76. `bercount` · Bits needed to claim a BER: target BER, confidence, errors seen → N bits and test time
    (3/N rule at 95 %). End of sec:labtest. **done** (Poisson bound: 3.00e12 bits, 10 min at 1e−12/95 %; k errors)
77. `lumped` · Sections for a lumped line model (Eq 15.2): ℓ, ε_r, f_max and N → lossless ladder of N π sections
    against the real line. Before the "Corners, Monte Carlo and CACE" paragraph (`before:corners-monte-carlo-and-cace`).
    **done** (c = 3e8 as in the book: N ≥ 667, Δℓ 1.50 mm = λ/10, λ_min 15.0 mm, t_d 6.67 ns, cutoff 31.8 GHz, 2668
    R/L/G/C elements; phase error 6.2° (6.9 ps) at f_N and 413° (115 ps) at f_max, +1.72 % per section; panels show
    the f_max wave at both ends of the line with the ladder nodes slipping)

**Ch 16 · Labs** (**done** as `labmap`, a try-it box at the end of Lab 0 linking all 11 demos; links checked): the labs run serdespy in Python, so instead of new demos each lab links back to the demo that
previews it (Lab 1 → `s21pulse`, Lab 2 → `isieye`, Lab 3 → `ffe`, Lab 4 → `ctleref`, Lab 5 → `dfe`,
Lab 6 → `bathtub`, Lab 7 → `cdrsim`). 78. `linkall` capstone: full link (REF length, FFE, CTLE, DFE taps,
noise, jitter) → stat eye and margin, the whole book on one panel. todo

**Appendix A (formula sheet)**: 79. `calc` · a small calculator for UI/f_N, Q↔BER, dB↔ratio, skin depth. todo

### Progress log

- 15 Nov 2026: proposals above; framework (`demos.css`, `demos.js`, `assets.html`, `tools/insert_demos.py`,
  build hook) and the first demo (`isieye`, Ch 2, after Fig 2.8). Verified in the browser: presets give
  987/729/265 mV (formula 987/729/264), renders in dark mode at desktop width; not yet checked at 375 px or
  in light mode. Weekly usage was at 97 %, so work stopped there.
- Preview: `preview_start serdes` (entry in `~/SkillSurf/.claude/launch.json`, Docker container
  `serdes-jekyll`, gems volume `serdes-gems`, port 4007) → http://localhost:4007/serdes-tutorial/
- 15 Nov (later): `nrzpsd`, `berq` (Ch 2) and `bounce` (Ch 3) done and checked in the browser; the user
  asked to merge into main, so the branch was merged and pushed (site deployed).
- 15 Nov (later): `bathtub` (Ch 11) done; fixed a start-up console error in `bounce` (a slider event fired
  before `pres` was set). Merged and pushed. Weekly usage reached 99 %.
- 15 Nov (later): `pi` (Ch 13) done, merged and pushed. 6 demos live: isieye, nrzpsd, berq, bounce, bathtub, pi.
- 15 Nov (later): `onepole` (Ch 2) and `slope` (Ch 11) done, merged and pushed: 8 demos live.
- 15 Nov (later): `lfsr` (Ch 2) and `viastub` (Ch 3) done, merged and pushed: 10 demos live.
- 17 Nov: `assets/js/serdes-link.js` (SL) written and verified against the book: REF −17.38 dB, peak 6.82 ns,
  cursors 0.0486/0.3396/0.1817/0.0909 … 0.0085, Σ13 = 0.501, tail 0.094 (book 0.093), full PDA −0.255;
  10 dB line 0.020/0.556/0.160/0.063; PRBS7 eyes −77.7 mV (Lab 2), 162.8 mV 2-tap (Lab 3), 113.3 mV at 14 dB
  CTLE (Lab 4); ZF taps the Lab 3 way (`zfTaps`, only the cursors h−npre…h+npost, like sdp.forcing_ffe).
  `eyeScan`/`eyeTraces` treat one PRBS period as periodic (circular convolution), 4 ms per scan.
  Demos on SL: `s21pulse` (Ch 3), `pda` (Ch 4), `ffe` (Ch 6), `ctleref` (Ch 7), `dfe` (Ch 8). 15 demos live.
- 17 Nov (later): `isipdf` (Ch 4), `sslms` (Ch 8), `dualdirac` (Ch 11), `bbgain` (Ch 13): 19 demos live.
  Fixed `ffe` logging a start-up error (slider set before its helper was defined). Lesson: in every demo, define
  helpers before any `dispatchEvent` at start-up, and keep bit-history offsets ≥ the longest cursor span.
- 17 Nov (later): `latch` (Ch 10), `pllloop` and `pllnoise` (Ch 12): 22 demos live.
- 17 Nov (later): `jtol` and `cdrsim` (Ch 13): 24 demos live.
- 17 Nov (later): `superpos` (Ch 2), `lossbuild` (Ch 3), `whoowns` (Ch 5), and `pllnoise` reused in Ch 11:
  27 demo placements (26 distinct demos) live.
- 17 Nov (later): `skew` (Ch 1), `cmlsst` (Ch 9), `clockplan` (Ch 14), `bercount` (Ch 15): every chapter 1–15 now
  has at least one demo; 31 placements (30 distinct demos). Checked all 15 demo pages at 375 px: no horizontal
  overflow; PDA panel readable at phone width. Light mode not checked separately (the panels have fixed navy colours).
- Lab 5 check: SL's ideal-DFE eye gives 60 → 108/129/~142/~152 mV for 1–4 taps vs the book's 60 → 110.7/129.7/
  143.2/153.6 (serdespy's DFE samples at a fixed phase; SL searches the phase in 2-sample steps).
- Visual check while the browser pane is hidden: screenshots fail, so a page snippet POSTs the canvases to a
  local receiver (`python3 -I shotsrv.py <dir>` on 127.0.0.1:4099, kept in the session scratchpad) and the PNG
  is read back. Recreate it if needed: it base64-decodes `name|dataURL` bodies.
- Open question: Ch 2 text says the 10 dB line's PDA eye is 230 mV; with 13 cursors SL gives 204 mV. Check
  which cursor count the book used before quoting either.

- 18 Nov: site audit (31 pages: 0 broken links/anchors, all images with alt, no raw Liquid). Done from it: shared
  demo assets loaded once per page; /demos/ index (57 demos, 62 placements, all links checked); home page section
  and README line. All 62 panels re-checked at 375 px: readouts filled, no overflow. Still open from the audit:
  lazy-start heavy demos when scrolled into view; version v0.1 → v0.2 (user's call); PDF pointers to the demos;
  91 Sass deprecation warnings in the build; the four small number mismatches; ~15 remaining proposals.
- 18 Nov (later): `lumped` (Ch 15) done: 63 placements, 58 distinct demos. The ladder is in closed form (cos θ =
  1 − ω²LC/2, termination ripple included; above the cutoff the wave decays as (−1)ⁿe^(−nα)), so nothing overflows; it
  matches a numpy prototype to 0.1° in every case checked (N 30/100/667/2000, 10 cm, f_max 5 GHz). New anchor kind
  `before:ID` in `insert_demos.py`. Checked in the browser at desktop and 375 px, dark and light: no overflow, no
  console errors. A step-response panel was tried and dropped: on a lossless ladder a 0.35/f_max edge rings 15–25 %
  even with 2000 sections (or 10 cm at λ/10), because the edge has energy above f_max, so it would have blamed
  Eq 15.2 for the edge. Preview: `/Users/kithminrw/SerDes Project/.claude/launch.json` now has `serdes` (port 4007,
  this repo) next to another session's `serdes-labs` (port 4008, `serdes-tutorial-labs`).
- 18–19 Nov (another session, outside the demos): the labs became a top-level Hands-on Labs section
  (`tools/split_labs.py`, merged in `5989ccb` together with `lumped`; the one conflict, the `insert_demos.py`
  docstring, kept both anchor kinds); `labmap` moved to `labs/lab-0.html`. `/demos/` had been served without the
  theme since 15 Nov because `demos.md` had no layout; `write_index()` now writes `layout: default` (`21618e6`). The
  temporary `serdes-labs` and `serdes-demos` launch entries and their worktrees are removed; `serdes` (port 4007)
  remains.
- 23–24 Nov (same session): "Three things to try" and a "Check yourself" question added to all 58 demos (63
  placements), every number read off the demo with a console probe. Checked on every chapter page: one correct answer
  each, right/wrong feedback works, no JS errors, no overflow at 375 px. Fixed on the way: `eyefold` showed
  "1000000000392 mV" with one window (no 0 and 1 seen yet), now "– (needs a 0 and a 1)".
- 24 Nov (same session): Chapter 1 Figures 1.4 and 1.5, and the first full site rebuild in Docker (pandoc 3.6), merged
  and pushed (`9d8bfec`); the demo tries and check questions merged and pushed (`baa165f`). Both deploys checked live.

### Next steps (written 18 Nov 2026, when the user said to stop here)

**State** (updated 24 Nov). 63 demo placements (58 distinct demos; `fo4rule`, `clockplan`, `padbond`, `margin`, `pllnoise`
appear in two chapters) on every chapter 1–15, plus `labmap` on the Lab 0 page (`/labs/lab-0/`). Every demo ends with
three things to try and a check-yourself question. All merged into `main` and pushed (main = `baa165f` plus this HANDOFF
commit). `/demos/` is generated by `tools/insert_demos.py` (`demos.md`, with the site layout). Branch
`interactive-demos` was fast-forwarded to `main` on 24 Nov; start the next demo from `main`.

**Remaining demos (13 after `lumped`, done 18 Nov), cheapest first; the book values each must reproduce are in the proposal list above:**
2. `calc` (Appendix A): UI/f_N, Q↔BER, dB↔ratio, skin depth, energy per bit.
3. `ppf` (Ch 12, after fig:ch12-poly): RC polyphase filter, 1 vs 2 staggered stages; book: two stages within
   0.07 dB over ±20 % RC at 2.5 GHz; 1 % R/C mismatch → ~0.6° rms (0.66 ps) phase error (Fig 12.10).
4. `aperture` (Ch 10, after fig:ch10-aperture): StrongARM vs CML sampling functions, w80 ≈ 25–30 ps, centroids 23 ps apart.
5. `calloop` (Ch 10, after fig:ch10-cal): counter stepping a 5-bit DAC (LSB 0.91 mV, 3.6 µA into 250 Ω) until it toggles.
6. `term` (Ch 9, after fig:ch9-term) ★: series / parallel / double termination with an imperfect RX; echoes a round
   trip later. Reuse the `bounce` lattice code.
7. `muxtiming` (Ch 9, after fig:ch9-mux): half-rate 2:1 mux, clock duty cycle and data skew → DCD in the output eye.
8. `tdr` (Ch 3, after fig:ch3-tdr): 50 Ω line, 1 nH series L at 15 mm and 0.5 pF shunt C at 68 mm, matched load;
   rise-time slider (Fig 3.9). Needs a small lattice or frequency-domain line model.
9. `ifftpit` (Ch 3, end of sec:ch3-f2t): how df, f_max, windowing and a missing DC point change the REF cursors
   (use SL.channel/impulse with altered grids).
10. `partition` (Ch 8, after fig:ch8-partition): PDA eye against loss for TX-only, CTLE-only, DFE-only and the
    Open-SERDES partition (134 mV at REF; Table 8.1 has the data: read it first).
11. `lock` (Ch 12): PLL acquisition animation (phase/frequency step, V_ctrl settling); can reuse the `pllloop` step code.
12. `budget10g` (Ch 14, after fig:ch14-rate): PDA eye vs REF length for 5/8/10 Gb/s NRZ and 10 Gb/s PAM4 with the
    Open-SERDES partition (Fig 14.4); needs SL with an SPS/rate parameter (SL is fixed at 5 Gb/s today).
13. `stateye` (Ch 4, after fig:ch4-stateye) ★: statistical eye with noise and jitter → BER contours 1e−3…1e−12;
    target 119 mV high and 0.59 UI wide for REF + 2-tap FFE, σ_n 1.5 mV, 2 ps RJ, 20 ps DJ dual-Dirac. Extend
    `isipdf` (it already convolves the cursors at one phase) across phases and add jitter.
14. `linkall` capstone: the whole link on one panel (length, FFE, CTLE, DFE taps, noise, jitter → statistical eye and
    margin). Build after `stateye`.

**Upgrades to existing demos**
- `dfe`: bit-by-bit step-through with error propagation (a wrong decision doubles the ISI).
- `jtol`: a real JTOL sweep by simulating `cdrsim` with sinusoidal jitter (book points 3.0/1.08/0.51/0.32 UI pp at
  0.5/1/2 MHz/HF) instead of the TM + 2S/ω estimate.
- `cmlsst`: add SST's de-emphasis penalty (1.38× average current at 6 dB, Fig 9.6).
- `epb`: add published-link points (Purdue OpenSerDes 219 pJ/b; Open-SERDES 43.2 pJ/b).

**Open number mismatches (check before quoting)**
- Ch 2 text: PDA eye of the 10 dB line is 230 mV; SL gives 204 mV with 13 cursors. Check the LaTeX/figsrc: the book
  may be wrong, or uses a different cursor count.
- `pllnoise`: 1.73 ps at f_u = 0.5 MHz vs the book's 1.91 (2–6 MHz match); the book's VCO model may add close-in noise.
- `dualdirac`: resolved 24 Nov: the *uniform* preset at 20 ps pp with 2 ps RJ fits DJδδ = 15.6 ps, Fig 11.4's value.
- `superpos`: the book's 334/156 mV come from its own bit pattern, not reproduced.

**Site and book**
- Start heavy demos only when they scroll into view (IntersectionObserver in `BD.observe`, or a lazy wrapper):
  `ctleref`, `dfe`, `pam4`, `isipdf` compute dozens of eye scans or channels at load.
- Version string v0.1 (October 2026) in README.md and index.md → v0.2 (user's decision; not done).
- PDF: an "interactive version online" note under the figures that have demos. LaTeX change; rebuild the site and
  the PDF with the Docker command in "How the site is built".
- The site build prints 91 Sass deprecation warnings from the theme; harmless, could be silenced (quiet_deps).
- Not checked: light mode (panels use fixed navy colours, low risk) and a visual look at the drawings of the newest
  demos (their numbers and 375 px layout are checked).

**How to work (lessons from this run)**
- Per demo: write `_includes/demos/<name>.html` (no assets include) → add it to `DEMOS` in `tools/insert_demos.py`
  → `python3 tools/insert_demos.py` (also regenerates `demos.md`) → check the readouts against the book in the browser
  (load the chapter in a hidden iframe and read `.bd-read [data-o]`) → write its three tries and check question from
  numbers the demo shows → mark it `done` above → commit on
  `interactive-demos`, merge `--no-ff` into `main`, push (the user approved merging verified demo batches).
- Two bugs met twice: a `dispatchEvent` at start-up before a helper `var` is defined (put defaults in the HTML
  `value=` instead), and bit-history offsets shorter than the longest cursor span (NaN decisions).
- Preview: `preview_start serdes` (Docker `serdes-jekyll`, port 4007; it stops between sessions); revert
  `Gemfile.lock` after any Docker build. When the browser pane is hidden, screenshots come back blank: snapshot the
  canvases by POSTing `canvas.toDataURL()` to a tiny local receiver and read the PNG.
- Start a fresh session for the next round: this conversation's context grew past 650k tokens, so each step cost
  about 1 % of the 5-hour window by the end.
- PDF pages: the Read tool cannot render them here (no poppler). Render a page with a few lines of Swift and PDFKit
  (`swift render.swift book.pdf PAGE out.png`), or open the PDF in the browser pane. The physical page of a printed
  page number is offset by the front matter (printed 129 was physical 138 on 11 Nov).
