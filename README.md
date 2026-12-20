# Thurdsay-19-6-23

## Check the centered width rule before tuning spacing

The width declaration in [main.css](main.css) includes `min(100%-3rem, 90ch)`. CSS requires whitespace around binary subtraction in math functions. If the intended outer gutter is missing, check whether the browser dropped that declaration; in a reuse, write the first argument as `100% - 3rem`.
