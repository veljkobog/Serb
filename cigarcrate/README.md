# Cigar Crate landing page

One static page (`index.html`) plus six photos and the logo in `img/`. No build step.

## Checkout

Plan buttons go straight to the Cratejoy store:

- Month to month: https://thecigarcrate.cratejoy.com/subscribe/273019298_month-to-month-membership
- 6 months prepaid: https://thecigarcrate.cratejoy.com/subscribe/290801267_6-month-prepaid-membership
- 12 months prepaid: https://thecigarcrate.cratejoy.com/subscribe/786434590_12-month-prepaid-membership

Every other order button scrolls to the plans section.

## Photos

The current photos are AI-generated fillers. Replace each before launch by saving the real
photo over the file of the same name. Images are cropped to fill their slot, so keep the
subject near the centre.

| File | Slot | Shape | Suggested size |
| --- | --- | --- | --- |
| `img/hero.jpg` | Full-bleed behind the hero headline | Wide 16:9, dark, subject on the right | 2000 px wide |
| `img/lineup.jpg` | Four-cigar flight | 3:2 | 1600 px wide |
| `img/troops.jpg` | Top of the troops section (largest photo) | Wide 16:9 | 2000 px wide |
| `img/step-1.jpg` | Beside the three steps | Portrait 4:5 | 1200 px wide |
| `img/guarantee.jpg` | Beside the Discovery Guarantee | Portrait 4:5 | 1200 px wide |
| `img/close.jpg` | Beside the closing headline | 3:2, bright | 1600 px wide |

For a product shot on a white background, add `class="cutout"` to that `<img>` in `index.html`.

## Hosting

Netlify, publishing this folder (see `netlify.toml` at the repo root). `_redirects` sends the
old Wix page addresses (`/subscribe`, `/faq`, `/about` and others) to the matching part of this
page, because the Cratejoy checkout header still links to them.

## Logo

`img/logo.png`, `favicon.png` and `apple-touch-icon.png` are the original Cigar Crate badge from the Wix site media, cropped and resized only.
