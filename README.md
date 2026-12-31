# Thurdsay-19-6-23

Open [index.html](index.html) to inspect the browser exercise.

## Check support for nested rules independently of the color functions

[main.css](main.css) places `nav`, `.logo` and `a:not([class])` selectors inside `header`, and includes `&:hover` and `&.secondary` in button styles. This is nested CSS syntax, not an HTML nesting instruction. If targeting a browser without compatible native CSS nesting, flatten these into equivalent selectors (for example `header nav` and `.button.secondary`) in a derivative. Inspect a header link and secondary button rule separately from their color-mix values.
