# ats boss fight

**play live:** [https://ats-boss-fight.web.app](https://ats-boss-fight.web.app)

you are the resume. the scanner is the boss. billu is your coach.

a fast playable browser game about a 2027 student's off-campus job hunt: postings close, fake referrals bait you, red ats audit lasers lock on, and "1+ yr exp for intern" walls drop from the sky. catch the keywords the job description actually wants, dash past traps, and beat the scanner.

built as a single zero-dependency `index.html` file. skills over filters.

## layout

full-viewport 3-column desktop arcade layout:
- **left panel**: title, difficulty & mode selectors, live job description checklist, field guide
- **center**: big full-height playable canvas with billu mascot & boss wave banners
- **right panel**: ats match gauge & grade, lives/wave/combo/best grid, dash cooldown & active buffs, controls, and live ats activity log

on smaller screens it stacks automatically with the game canvas first.

## modes & difficulties

- **classic**: reach your target match percentage before running out of lives
- **60s blitz**: race the clock for the highest score; hitting 100% triggers an overqualified bonus jd
- **survival**: endless waves that keep speeding up until the scanner wins

difficulties:
- **intern**: 4 lives, 85% goal, chill pace
- **sde**: 3 lives, 90% goal, balanced & tough with audit lasers
- **faang**: 2 lives, 95% goal, faster waves, swaying traps, frequent fake referrals & brutal lasers

## items & hazards

| item | effect | notes |
| --- | --- | --- |
| jd keyword | +8% first, +6% repeat | builds combo streak (+bonus % & sunglasses at x5!) |
| noise skill | +1% match | resets combo |
| rejection trap | -1 life, -5% / -7% | posting closed, fake tata email, 60m oa for 4 lpa, unpaid exposure |
| fake referral | flips red mid-fall | flickers before revealing it is a scam trap |
| real referral | +15% match | wipes every active trap on screen |
| coffee shield | blocks 1 hit | absorbs a trap or audit laser |
| hr lunch (slow-mo) | slows drops 5s | cool blue vignette |
| ai tailor magnet | pulls jd keywords 5s | auto-attracts matching green skills |
| ats audit laser | -1 life if hit | telegraphed vertical red beam, dodge or dash through |

## controls

| action | input |
| --- | --- |
| move resume | `ArrowLeft` / `ArrowRight`, `A` / `D`, mouse move, or touch drag |
| dash (invincible + ghost trail) | `Shift`, double-tap, or right-click |
| start / resume | `Enter` or `Space` |
| pause / resume | `P` or `Esc` |
| restart run | `R` |
| mute / unmute sfx | `M` |
| toggle background music | `B` |
| toggle theme | `T` |

## run it locally

no build step, bundler, or packages needed. open `index.html` in any modern browser:

```bash
git clone https://github.com/NISHANTH-KONCHADA/ats-boss-fight.git
cd ats-boss-fight
```

or serve it locally:

```bash
npx serve .
```

## license

open for learning, remixing, and playing.
