# Endo Nageeb - static site

Bilingual site for Dr. Mohammed Nageeb Zeyada. English (LTR) is the default at the root; Arabic (RTL) lives under `ar/`. No build step, no framework, no external requests: everything is local files.

## Preview

Open `index.html` in a browser, or serve the folder so the relative paths and the video behave exactly as they will online:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Pages

| English (default) | Arabic |
| --- | --- |
| `index.html` (Home) | `ar/index.html` |
| `about/index.html` | `ar/about/index.html` |
| `cases/index.html` | `ar/cases/index.html` |
| `cases/<slug>/index.html` | `ar/cases/<slug>/index.html` |
| `training/index.html` | `ar/training/index.html` |
| `contact/index.html` | `ar/contact/index.html` |

Each page links to the same page in the other language via the switch in the header.

## Layout

- `styles.css` - one stylesheet for both languages. Direction comes from `lang`/`dir` on `<html>`; the few physical offsets are handled with logical properties.
- `img/` - all images. Case radiographs are `case-0N-M.png` (case N, step M).
- `fonts/` - Noto Sans Arabic and Noto Kufi Arabic, self-hosted woff, so the site renders offline and does not call a font CDN. Licence in `fonts/LICENSE.txt`.

## Content rules this build follows

- Clinical findings and treatment text are the dentist's own wording from the case slides, kept in the same step order. Nothing was reworded, shortened or added.
- No case counts, no testimonials, no success rates, no prices.
- Training is described as in preparation: the Cairo group course is in person with a tentative venue, the one-to-one training is in Benha. No dates are claimed.
- The contact page carries structure only. There is no phone number, email address or booking link on the site because none has been supplied yet. Replace the "in preparation" box on `contact/index.html` and `ar/contact/index.html` when the real details are ready.
- No logo strips or co-branding marks from the case slides appear anywhere: each case frame is cropped to the radiograph (or the file photo) and the strip below is left out.

## Teaching media

- `img/idc-hall.mp4` - 960x540, 9.6 s, 647 KB, no audio, faststart, muted autoplay loop with `img/idc-video-poster.webp` as the poster. Used on the home page teaching block.
- `img/idc-stage.webp` - stage still, used on the Training page. The sponsor boards are deliberately kept: they show the real venue.

## Adding another case

1. Put the new frames in `img/` as `case-0N-1.png`, `case-0N-2.png`, ...
2. Add an `<article class="case-entry">` block on `cases/index.html` and `ar/cases/index.html`: an `<h2>` title, then one `<li>` per step inside `<ol class="case-flow">`, each with the step heading, the caption and the `<img>`.
3. Keep the steps in the order the case was documented. The `case-more` line at the bottom of the page stays last.
