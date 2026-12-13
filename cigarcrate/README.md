# Cigar Crate landing page

One static page (`index.html`) plus seven photos in `img/`. No build step.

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
| `img/hero.jpg` | Hero, right half | Portrait 4:5 | 1400 px wide |
| `img/lineup.jpg` | What's in the crate | Portrait 4:5 | 1200 px wide |
| `img/troops.jpg` | Top of the troops section | Wide 21:8 | 2000 px wide |
| `img/step-1.jpg` | Step 01, pick your plan | 4:3 | 1000 px wide |
| `img/step-2.jpg` | Step 02, we pack your crate | 4:3 | 1000 px wide |
| `img/step-3.jpg` | Step 03, cut, light, enjoy | 4:3 | 1000 px wide |
| `img/close.jpg` | Behind the closing headline | Wide 21:9, dark, subject on the right | 2000 px wide |

For a product shot on a white background, add `class="cutout"` to that `<img>` in `index.html`.

## Hosting

Netlify, publishing this folder (see `netlify.toml` at the repo root). `_redirects` sends the
old Wix page addresses (`/subscribe`, `/faq`, `/about` and others) to the matching part of this
page, because the Cratejoy checkout header still links to them.
