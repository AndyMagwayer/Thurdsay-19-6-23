# Thurdsay-19-6-23

Open [index.html](index.html) to inspect this browser exercise.

## Make the intended font available in a standalone preview

[main.css](main.css) names Figtree as the preferred body font, but [index.html](index.html) loads only the local stylesheet and the CSS has no font import or `@font-face` rule. A device without Figtree installed will use its generic sans-serif fallback. For a consistent derivative, load a suitably licensed font asset explicitly and compare the computed rendered font before tuning the hero heading or button widths.
