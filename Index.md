Any techniques listed here is already implemented. Their explanation or documentation might be missing though, but it will be eventually completed. If you really want to know about certain technique missing here, refer to
[the thesis](https://bitbucket.org/contiver/thesis/raw/e5e3d23b2c4901faa085e47d7a824d2f2dd7c8ef/thesis.pdf).

Index
====
### Minification Techniques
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
## Restructuring Techniques
  1. [Merging `@media` rules](#merging-adjacent-media-rules)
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