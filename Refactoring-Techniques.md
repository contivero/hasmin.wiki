Restructuring Techniques
========================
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