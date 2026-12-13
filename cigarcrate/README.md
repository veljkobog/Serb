# Cigar Crate landing page

One static page (`index.html`) plus six photos and the logo in `img/`. No build step.

## Checkout

Plan buttons go straight to the Cratejoy store:

- Month to month: https://thecigarcrate.cratejoy.com/subscribe/273019298_month-to-month-membership
- 6 months prepaid: https://thecigarcrate.cratejoy.com/subscribe/290801267_6-month-prepaid-membership
- 12 months prepaid: https://thecigarcrate.cratejoy.com/subscribe/786434590_12-month-prepaid-membership

Every other order button scrolls to the plans section.

## Photos

These are the owner's real photos. `step-1.jpg` is as supplied and is the reference look; the
other five have a matching warm grade baked in (warmer white balance, warm shadows, highlights
rolled off; `troops.jpg` also has its grass desaturated toward amber). Cropping and the dark
hero overlay are CSS only (`object-position` in `index.html`). To swap one, save the new photo over the file
of the same name and keep the subject near the centre.

| File | Slot | Photo | Size |
| --- | --- | --- | --- |
| `img/hero.jpg` | Right side of the hero, behind the headline | Camacho and Jack Daniel's with the Cigar Crate sticker | 1320 x 1320 |
| `img/lineup.jpg` | Four-cigar section | Four cigars on stone | 1320 x 1320 |
| `img/troops.jpg` | Top of the troops section (largest photo) | Hand holding four cigars over grass | 1320 x 1760 |
| `img/step-1.jpg` | Beside the three steps | Open August crate with info card | 1320 x 1760 |
| `img/guarantee.jpg` | Beside the Discovery Guarantee | Alec Bradley flat lay with leather cases | 1000 x 1000 |
| `img/close.jpg` | Beside the closing headline | Camacho Ecuador on a café table with a red leather case and coffee | 1000 x 1000 |

For a product shot on a white background, add `class="cutout"` to that `<img>` in `index.html`.

## Hosting

Netlify, publishing this folder (see `netlify.toml` at the repo root). `_redirects` sends the
old Wix page addresses (`/subscribe`, `/faq`, `/about` and others) to the matching part of this
page, because the Cratejoy checkout header still links to them.

## Logo

`img/logo.png`, `favicon.png` and `apple-touch-icon.png` are the original Cigar Crate badge from the Wix site media, cropped and resized only.
