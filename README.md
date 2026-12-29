# Thurdsay-19-6-23

Open [index.html](index.html) to inspect this browser exercise.

## Keep theme controls outside the hero's hit area

[main.css](main.css) places both `.toggles` and `.link-container` absolutely at the bottom of the viewport, rather than after the main call-to-action in layout flow. On a short viewport or with zoomed text, those controls can overlap the hero's links. In a derivative, try normal-flow positioning for the controls before changing hero padding; compare the controls and links at high zoom and ensure every interactive target remains reachable.
