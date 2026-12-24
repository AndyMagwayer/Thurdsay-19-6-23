# Thurdsay-19-6-23

Open [index.html](index.html) for the standalone CSS demo.

## Keep accent and neutral color tokens distinct

[`main.css`](main.css) defines `--_brand-color`, `--_brand-white`, and `--_brand-black` on `:root`. The primary button blends the accent toward black, while the secondary button derives a lighter background from white and uses dark text. When tuning the accent, compare both button variants at rest and hover before adjusting neutral colors; a single color change propagates to several different blends.
