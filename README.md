# Thurdsay-19-6-23

Open [index.html](index.html) for the standalone CSS demo.

## Connect color radio state to the actual theme

[index.html](index.html) defines four radio options in the Change Brand Color fieldset; [main.css](main.css) declares a fixed `--_brand-color: rebeccapurple` on the root. There is no script in the page or checked-value selector in the stylesheet to update that token. Before treating the picker as functional, connect each checked option to the token and compare computed values on the root after selecting a different color.
