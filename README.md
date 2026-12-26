# ats boss fight

you are the resume. the scanner is the boss. billu is your coach.

a small playable browser game about a 2027 student's real off-campus job hunt: postings close, cgpa cutoffs bite, and "1+ years experience" walls drop on freshers. catch the keywords the job description actually wants, dodge rejection traps, and push your match score to **90%** to unlock an interview.

built as a single zero-dependency `index.html` file for larpathon. skills over filters.

## how it plays

every run generates a fresh job description with a role, location note, and 4 target skills:

| item | effect | notes |
| --- | --- | --- |
| green jd keyword | +8% first catch, +6% repeat | builds your combo streak |
| wrong keyword | +1% match | resets combo, generic resume energy |
| red rejection trap | -1 life, -5% match | posting closed, fake tata email, cgpa cutoff, ghosted |
| golden referral | +15% match | rare, clears every active trap on screen |

miss a green jd keyword and you lose 2% match. chain 3 or more jd hits in a row for a +1% combo bonus. waves speed up every 16 seconds.

## features

- **built-in jd generator**: randomized roles and skill sets with live checklist tracking
- **billu mascot**: paper-cut svg cat coach with reactive moods and telugu-english commentary
- **light & dark theme**: instant toggle with `localStorage` persistence and `prefers-color-scheme` support
- **ordered bayer dither wave**: animated 4x4 bayer hero banner with pointer ripple and reduced-motion support
- **sound effects**: lightweight WebAudio synth bleeps with no audio assets required
- **high score tracking**: saves your best match percentage locally in the browser
- **responsive controls**: keyboard, mouse, and mobile drag all work out of the box

## controls

| action | input |
| --- | --- |
| move resume | `ArrowLeft` / `ArrowRight`, `A` / `D`, mouse move, or touch drag |
| start or restart | `Enter` or `Space` |
| pause or resume | `P` or `Esc` |
| mute or unmute | `M` |
| toggle theme | `T` |

## run it locally

no build step, bundler, or packages needed. clone the repo and open `index.html` in any modern browser.

```bash
git clone https://github.com/NISHANTH-KONCHADA/ats-boss-fight.git
cd ats-boss-fight
```

or serve it locally if you prefer:

```bash
npx serve .
```

then open the printed localhost url and start applying.

## ui design notes

the redesigned interface takes visual inspiration from [AdityaKodez/adityaojha](https://github.com/AdityaKodez/adityaojha):

- centered hairline editorial frame with **one border per edge** and dashed section dividers
- wide-screen interactive dot-grid gutters that light up under the pointer
- 4x4 ordered bayer dither wave banner and pixel-dithered cv logo
- tactile layered pill controls in the sticky floating header
- **dm sans**, **instrument serif**, **geist mono**, and **caveat** margin notes
- blueprint crosshatch spacers and hover accents on the hud strip
- paper-cut svg billu mascot and frosted glass overlays synced to both light and dark themes

## structure

```text
ats-boss-fight/
  index.html    full game engine, audio, dither banner, and ui styles
  README.md     project overview, controls, and design notes
```

## license

open for learning, remixing, and playing.
