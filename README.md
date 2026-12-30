# Thurdsay-19-6-23

Source: [index.html](index.html).

## Provide a usable palette fallback for color mixing

[main.css](main.css) relies on `color-mix(in oklab, ...)` for the header border, logo, buttons and hero background. Where that value is unsupported, the affected declaration is discarded; defining the root color tokens alone does not supply a fallback. In a compatibility-oriented derivative, define a plain token-based background or border ahead of the mixed declaration and compare the hero and buttons when the mixed values are disabled.
