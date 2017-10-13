Any techniques listed here is already implemented. Their explanation or documentation might be missing though, but it will be eventually completed. If you really want to know about certain technique missing here, refer to
[the thesis](https://bitbucket.org/contiver/thesis/raw/e5e3d23b2c4901faa085e47d7a824d2f2dd7c8ef/thesis.pdf).

Techniques
====

## Index
#### Minification Techniques
  1. [Erasing Unnecesary Whitespace](https://github.com/contivero/hasmin/wiki/Minification-Techniques#erasing-unnecesary-whitespace)
  2. [Removing Comments](https://github.com/contivero/hasmin/wiki/Minification-Techniques#removing-comments)
  3. [Removing Semicolons at the End of Blocks](https://github.com/contivero/hasmin/wiki/Minification-Techniques#removing-semicolons-at-the-end-of-blocks)
  4. [Normalizing Dimensions of Absolute Units](https://github.com/contivero/hasmin/wiki/Minification-Techniques#normalizing-dimensions-of-absolute-units)
  5. [Removing Units from Null Dimensions](https://github.com/contivero/hasmin/wiki/Minification-Techniques#removing-units-from-null-dimensions)
  6. [Normalizing Numbers](https://github.com/contivero/hasmin/wiki/Minification-Techniques#normalizing-numbers)
  7. [Removing Quotation Characters](https://github.com/contivero/hasmin/wiki/Minification-Techniques#removing-quotation-characters)
     1. [Font Families](https://github.com/contivero/hasmin/wiki/Minification-Techniques#font-families)
     2. [Attribute Selectors](https://github.com/contivero/hasmin/wiki/Minification-Techniques#attribute-selectors)
     3. [URL Values](https://github.com/contivero/hasmin/wiki/Minification-Techniques#using-the-older-pseudo-element)
  8. [Using the Older Pseudo-Element Syntax](https://github.com/contivero/hasmin/wiki/Minification-Techniques#using-the-older-pseudo-element-syntax)
  9. [Replacing 0% for 0](https://github.com/contivero/hasmin/wiki/Minification-Techniques#replacing-0-for-0)
  10. [Minifying \<color>](https://github.com/contivero/hasmin/wiki/Minification-Techniques#minifying-color)
  11. [Minifying \<gradient>](https://github.com/contivero/hasmin/wiki/Minification-Techniques#minifying-gradient)
  12. [Minifying \<position>](https://github.com/contivero/hasmin/wiki/Minification-Techniques#minifying-position)
  13. [Minifying \<repeat-style>](https://github.com/contivero/hasmin/wiki/Minification-Techniques#minifying-repeat-style)
  14. [Minifying \<timing-function>](https://github.com/contivero/hasmin/wiki/Minification-Techniques#minifying-timing-function)
  15. [Minifying the \<An+B> Microsyntax](https://github.com/contivero/hasmin/wiki/Minification-Techniques#minifying-the-anb-microsyntax)
  16. [Minifying \<shadow>](https://github.com/contivero/hasmin/wiki/Minification-Techniques#minifying-shadow)
  17. [Minifying \<transform-function>](https://github.com/contivero/hasmin/wiki/Minification-Techniques#minifying-transform-function)
  18. [Minifying the transform property](https://github.com/contivero/hasmin/wiki/Minification-Techniques#minifying-the-transform-property)
  19. [Minifying \<bg-size>](https://github.com/contivero/hasmin/wiki/Minification-Techniques#minifying-bg-size)
  20. [Using Property Traits](https://github.com/contivero/hasmin/wiki/Minification-Techniques#using-property-traits)
  21. [Simplifying Shorthands](https://github.com/contivero/hasmin/wiki/Minification-Techniques#simplifying-shorthands)
      1. [TRBL Shorthands](https://github.com/contivero/hasmin/wiki/Minification-Techniques#trbl-shorthands)
      2. [Normal Shorthands](https://github.com/contivero/hasmin/wiki/Minification-Techniques#normal-shorthands)
  22. [Replacing Property Specific Synonyms](https://github.com/contivero/hasmin/wiki/Minification-Techniques#replacing-property-specific-synonyms)
      1. [font-weight](https://github.com/contivero/hasmin/wiki/Minification-Techniques#font-weight)
      2. [word-spacing](https://github.com/contivero/hasmin/wiki/Minification-Techniques#word-spacing)
      3. [vertical-align](https://github.com/contivero/hasmin/wiki/Minification-Techniques#vertical-align)
      4. [text-shadow](https://github.com/contivero/hasmin/wiki/Minification-Techniques#text-shadow)
      5. [transform-origin](https://github.com/contivero/hasmin/wiki/Minification-Techniques#transform-origin)
  23. [Converting Escaped Characters to Unicode](https://github.com/contivero/hasmin/wiki/Minification-Techniques#converting-escaped-characters-to-unicode)
  24. [The @keyframes Rule](https://github.com/contivero/hasmin/wiki/Minification-Techniques#the-keyframes-rule)
  25. [Minifying Keyframe Selectors](https://github.com/contivero/hasmin/wiki/Minification-Techniques#minifying-keyframe-selectors)
#### Restructuring Techniques
  1. [Merging `@media` rules](#merging-adjacent-media-rules)
## Minification Techniques
### Erasing Unnecesary Whitespace
```css
@media screen and (min-width: 767px) {
  .icon-next {
    height: 20px;
    width: 20px
  }
} 
```
Can be reduced to:
```css
@media screen and (min-width:767px){.icon-next{height:20px;width:20px}} 
```
### Removing Comments
```css
/* headings */
h1 /*, h2, h3 */, h4, h5 {
color: cyan; /* TODO change */
/* margin: 0; */
}
```
becomes:
```css
h1, h4, h5 {
color: cyan;
}
```
### Removing Semicolons at the End of Blocks
As specified in [§4.1.8](https://www.w3.org/TR/CSS2/syndata.html#declaration)
of CSS2.1, and later also in
[§2](https://www.w3.org/TR/css-syntax/#syntax-description) of CSS Syntax Module
Level 3, semicolons are separators, not terminators.  Hence, semicolons at the
end of blocks may be removed.
E.g.:
```css
h1 {
  font-family: Helvetica;
  font-style: normal;
}
```
becomes:
```css
h1 {
  font-family: Helvetica;
  font-style: normal
}
```
### Normalizing Dimensions of Absolute Units
Whenever using absolute units, we may replace them for an equivalent shorter
dimension. This also works on media queries:
```css
@media (min-width: 768px) {
  .horizontal dt {
    width: 160px;
  }
```
Can be changed to:
```css
@media (min-width: 8in) {
  .horizontal dt {
    width: 10pc;
  }
```
This can be done with every dimension, i.e. \<length>, \<time>, \<angle>,
\<frequency>, and \<resolution>.

### Removing Units from Null Dimensions

Since the beginning of CSS (see
[§6.1](https://www.w3.org/TR/CSS1/#length-units)), zero \<length> values can be
written without units. Following a
[discussion](https://logs.csswg.org/irc.w3.org/css/2016-01-31/), the
specification was updated in 2016 to allow also zero \<angle> values to be
written without units.

Keep in mind these are the only two dimension types that accept `0` as a value.
In other words, zero values of type \<frequency>, \<resolution>, or \<time>
should not be stripped of their units.
```css
padding:   0px;
transform: skew(0deg);
```
becomes:
```css
padding:   0;
transform: skew(0);
```

### Normalizing Numbers
To normalize a number, what is done is
  1. Remove any leading zeros
  2. Remove any trailing zeros
  3. Remove the positive number sign (+)

```css
.weirdClass { /* examples of 1. */
  margin:       0250px;
  border:       0.8in;
  padding:      -0.5em;
  /* examples of 2. */
  border-right: 4.50pt;
  border-top:   2.0px;
  /* example of 3. */
  border-left:  +5px; }
```
becomes: 
```css
.weirdClass { /* examples of 1. */
  margin: 250px;
  border: .8in;
  padding: -.5em;
  /* examples of 2. */
  border-right: 4.5pt;
  border-top: 2px;
  /* example of 3. */
  border-left: 5px; }
```
### Removing Quotation Characters
In the following cases explained below, quotations characters may be removed.
#### Font Families
```css
font-family: "Courier New", "serif";
```
becomes:
```css
font-family: Courier New, "serif";
```
Note that the quotes from `"serif"` aren't removed because `serif` is a \<generic-family> font. Unquoting `"serif"` would make user-agents interpret the value as the `serif` keyword instead of the intended homonymous font family.
#### Attribute Selectors
Values in attribute selectors are either \<string>s or identifiers.
Thus, when a string can be represented as an identifier, the quotation marks may be removed. E.g.:
```css
a[href="foo"]
a[href~='-bar']
a[href^="http://"]
```
can be rewritten as:
```css
a[href=foo]
a[href~=-bar]
a[href^="http://"]
```
Note that quotation marks remain for the `"http://"` string, since `http://`
is not a valid identifier, hence quotes or the appropriate escape sequences must be used.
#### URL Values
```css
url("pagelogo.png")
url('//s.ytimg.com/img/vfljun.png')
url("fonts/BebasNeue Bold.eot")
```
becomes:
```css
url(pagelogo.png)
url(//s.ytimg.com/img/vfljun.png)
url("fonts/BebasNeue Bold.eot")
```
Quotes remain in the last `url()` because there is a space between `BebasNeue` and `Bold`.
To remove the quotes, the space could be replaced by `%20` following URI percentage
encodings (as specified in 2.1 of RFC 3986), or an equivalent escape sequence such as `\20`.

### Using the Older Pseudo-Element Syntax
CSS2 prefixed both pseudo-classes and pseudo-elements with a single colon. To
distinguish between the two, CSS2.1 changed the convention for pseudo-elements,
prefixing them with two colons. However, since most browsers still support the
old notation, the following pseudo-elements:
```css
::after
::before
::first-line
::first-letter
```
can be changed for their old counterparts:
```css
:after
:before
:first-line
:first-letter
```
### Replacing 0% for 0
In several places either a \<percentage>, or another data type inhabited by `0`
can be used (such as \<number>, or \<length>). In these cases, it is usually—though
not always, e.g. `height` and `max-height`—possible to drop the percentage sign,
and have it mean the same.
```css
@keyframes a {
  0% { margin: 0% }
  100% { margin: 20%}
}
```
May be rewritten as:
```css
@keyframes a {
  0% { margin: 0 }
  100% { margin: 20%}
}
Note that only the `0%` in margin gets turned into `0`, because keyframe selectors accept only \<percentage>s (aside from `to` and `from`, which are just synonyms for `100%` and `0%`), thus replacing it would be invalid.
```
### Minifying \<color>
There are many different equivalent ways to denote colors, so we look for the
shortest. For example, the following values:
```css
rgb(238, 130, 238)
rgba(238, 130, 238, 1)
hsl(200, 100%, 1%)
hsla(200, 100%, 1%, 0.5)
mediumSpringGreen
transparent
#ffccdd
```
May be written shorter as:
```
violet
violet
#000305
#00030580
#00fa9a
#0000
#fcd
```
### Minifying \<gradient>
#### Linear Gradient
#### Radial Gradient
### Minifying \<position>
### Minifying \<repeat-style>
### Minifying \<timing-function>
```css
cubic-bezier(0.25, 0.1, 0.25, 1)
cubic-bezier(0, 0, 1, 1)
cubic-bezier(0.42, 0, 1, 1)
cubic-bezier(0, 0, 0.58, 1)
cubic-bezier(0.42, 0, 0.58, 1)
steps(1, start)
steps(1, end)
steps(2, end)
```
into these:
```css
ease
linear
ease-in
ease-out
ease-in-out
step-start
step-end
steps(2)
```
The last one is valid because `end` is the default second value, so when it
isn't present (because it is optional), that's the value UAs should assume.

### Minifying the \<An+B> Microsyntax
The An+B microsyntax is used by some functional pseudo classes, such as
:nth-child(). Some examples of changes that may be done with the \<an+b\> data
type are:
```css
:nth-child(even)
:nth-last-child(2n+1)
:nth-last-of-type(+1n+0)
:nth-of-type(-1n-0)
:nth-child(0n+0)
```
becomes:
```css
:nth-child(2n)
:nth-last-child(odd)
:nth-last-of-type(n)
:nth-of-type(-n)
:nth-child(0)
```
### Minifying \<shadow>
This data type is used in the `box-shadow` property and defined in
[7.3](https://drafts.csswg.org/css-backgrounds-3/#shadow) of 
CSS Backgrounds and Borders Level 3. In it, the 3rd and 4th \<length> values
are optional and zero by default. Thus:
```css
box-shadow: 3px 3px 0 3px red;
box-shadow: red 3px 3px 3px 0;
box-shadow: inset 2px 2px 0 0;
box-shadow: 1px 1px 0 inset;
```
may be rewritten as:
```css
box-shadow: 3px 3px 0 3px red;
box-shadow: red 3px 3px 3px;
box-shadow: inset 2px 2px;
box-shadow: 1px 1px inset;
```
### Minifying \<transform-function>
Every transform function has associated a 4x4 matrix. Hasmin finds the
shortests equivalent function able to represent a given matrix. For example,
the following functions:
```css
translate(0)
matrix(1,0,0,0,0,0)
matrix(1,0,0,1,35,0)
scale3d(0,1,1)
```
are rewritten as:
```css
skew(0)
scaleY(1)
translate(35px)
scaleX(0)
```
### Minifying the transform property
A list of \<transform-function\> can be multiplied (that is, their
corresponding 4x4 matrices are multiplied), to look for a shorter equivalent
representation, e.g.:
```css
translate(10px) skew(45deg) scaleX(5)
skew(45deg) translate(100%) scaleX(5) scaleX(2)
```
becomes:
```css
matrix(5,0,1,1,10,0)
skew(45deg) translate(100%) scale(10)
```
Note that for it to work, absolute values must be used. If a percentage, or
some relative unit (e.g. `em`) is used with a value other than 0, then there is
no way to know the computed value by only reading the CSS file, so the
optimization can't be done. That's why in the second case, translate is left
untouched.

Also, since matrix multiplication isn't conmutative, skew(45deg) and scale(10)
can't be multiplied, since that would change the original transform.

### Minifying \<filter-function>
### Minifying \<bg-size>
### Using Property Traits
```css
.class { 
  line-height: inherit;
  box-sizing: border-box;
  border-collapse: separate;
}
```
becomes:
```css
.class { 
  line-height: unset;
  box-sizing: unset;
  border-collapse: initial;
}
```
In this particular case, these changes may be done because:

  1. The `line-height` property inherits, therefore `unset` equals `inherit`.
  2. For `box-sizing`, the value `border-box` is its initial value. It could
     be replaced for `initial`, but `box-sizing` doesn't inherit, so `unset` is
     synonymous to `initial` for this property, and shorter.
  3. Lastly, `separate` is the initial value of `border-collapse`, so it can
     just be replaced for `initial` which is shorter. Note that since this
     property inherits, `unset` can't be used because that would mean
     `inherit`, not `initial`.

### Simplifying Shorthands
#### TRBL Shorthands
#### Normal Shorthands
### Replacing Property Specific Synonyms
#### font-weight
#### word-spacing
#### vertical-align
#### text-shadow
#### transform-origin
### Converting Escaped Characters to Unicode
### The @keyframes rule
#### Minifying keyframe selectors
Keyframe selectors are percentages, the keyword `from` (equivalent to `0%`), or
the keyword `to` (equivalent to `100%`). Therefore, if we have something like
this:

```css
@keyframes slide-right {
  from {
    margin-left: 0px;
  }
  50% {
    margin-left: 110px;
  }
  100% {
    margin-left: 200px;
  }
```
becomes:
```css
@keyframes slide-right {
  0% {
    margin-left: 0px;
  }
  50% {
    margin-left: 110px;
  }
  to {
    margin-left: 200px;
  }
```
## Restructuring Techniques
### Merging adjacent `@media` rules
Adjacent `@media` rules with identical conditions, such as: 
```css
@media all and (min-width: 24rem) {
  .a { font-size: 1.2rem; }
}
@media all and (min-width: 24rem) {
  .b { padding-left: .25rem; padding-right: .25rem; }
}
```
get merged into one:
```css
@media all and (min-width: 24rem) {
  .a { font-size: 1.2rem; }
  .b { padding-left: .25rem; padding-right: .25rem; }
}
```