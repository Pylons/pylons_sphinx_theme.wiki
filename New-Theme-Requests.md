* Larger fonts
* Fixed layout width
* Better readability
* Title navigation trick (what is this?  reference or example?)
* Use serif font-face for narrative or "body" text.
* Use monospace font-face for code sample.
* Code samples with code coloring/highlighting, a la pygments.
* Make code block easily selectable and copyable.
* Make headings use font-weight:bold, and a different font-face than body text.
* Contrast is not black/white, e.g., grey on white, or dark grey on light grey.

## For Sphinx doc authors
* th {font-weight: bold}  (It rarely makes sense for it not to be.)
* Gridded table class; e.g., table.grid, table.grid th, table.grid td {border: solid 1px}
* Smaller font option (e.g., a CSS class for small fonts)

## Docutils admonitions

Only a few admonition types have distinct styles in the Sphinx theme, which makes the other types useles and forces you to use an inappropriate type. All of them should have a left margin at minimum. Suggestions:

* note: least severe, so just a box outline.
* tip, hint: a subtle, friendly-looking style, not attention-grabbing. Perhaps a colored background and icon.
* attention, caution, important, warning: more attention-grabbing style. Definitely a colored background.
* danger, error: even more attention-grabbing, severe looking.
* admonition: this is not precisely defined, so maybe just indent left without a box

## References
1. http://baymard.com/blog/line-length-readability
2. http://blog.fawny.org/2005/09/21/measures/
3. A pretty good base for CSS3 is Normalize.  HTML5Boilerplate switched from Eric Meyer's reset.css to use Normalize.  http://necolas.github.com/normalize.css/
4. Docutils admonitions: http://docutils.sourceforge.net/docs/ref/rst/directives.html#admonitions