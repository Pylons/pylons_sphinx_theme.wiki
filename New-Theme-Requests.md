## Design, Layout, Appearance
* Larger fonts
* Fixed layout width [Although a fixed layout width would address too-long lines of text making it hard to visually track, instead I suggest a max-width for the main content area so that content may still be read on mobile devices without horizontally scrolling. @stevepiercy]
* Better readability
* Title navigation trick (what is this?  reference or example?)
* Use serif font-face for narrative or "body" text.
* Use monospace font-face for code sample block and inline code.
* Inline code should have more distinctive style, a la GitHub, in order to visually pick out technical terms, e.g. ``None``.
* Code samples with code coloring/highlighting, a la pygments.
* Make code block easily selectable and copyable.  Do not prepend shell commands with a prompt, e.g. "$" and ">", because it makes it harder to select the line without the prompt.
* Make headings use font-weight:bold, and a different font-face than body text.
* Lesser headings `h2`, `h3`, etc., should have both a smaller font size and some other visual indication of their lesser-ness, e.g., slightly lighter tone.
* Contrast is not black/white, e.g., grey on white, or dark grey on light grey.
* Add CSS markup to make Next/Previous links more noticeable.  See [Issue #2](https://github.com/Pylons/pylons_sphinx_theme/issues/2).
* Provide better navigation context.  Often it is difficult to determine where one is located within the documentation (am I in Introductory, Narrative, Tutorials?).  Navigation provides links only to the Next and Previous topics instead of all topics.  Implementations include (see LassoGuide in References below):
  * full breadcrumb
  * collapsable site navigation that goes deep and wide
* Add CSS markup to distinguish external vs. internal links by setting `externalrefs = True` and adding CSS http://sphinx-doc.org/theming.html?highlight=externalrefs
* No curly/typographer quotes.  Straight quotes only.
* Prettier tables that are flexible width.
* Large images scale automatically.
* Definition list style, term should bold (`<dl><dt><dd>`)
* Pay close attention to line-height when inserting code blocks into `<li>`.  Example of bad line-height: [Windows Using Python 2](http://pyramid.readthedocs.org/en/latest/narr/install.html#windows-using-python-2)
* Edit Me on GitHub banner enlarges at browser width <800px. Hide at smaller resolutions. See https://github.com/Pylons/pyramid/issues/2365

## For Sphinx doc authors (Pyramid Documentation Author Style Guide)
* Add metadata admonition directives, such as `description`.
* Enhance the style guide with [conventions](http://pyramid.readthedocs.org/en/latest/conventions.html)
* th {font-weight: bold}  (It rarely makes sense for it not to be.)
* Gridded table class; e.g., table.grid, table.grid th, table.grid td {border: solid 1px}
* Smaller font option (e.g., a CSS class for small fonts)
* Blocks of programming code must include the language, e.g.:

    .. code-block:: python
        :linenos:

* Shell commands must use `.. code-block:: text` and not have any extraneous markup.  No prompts.
* In code blocks line numbers are optional, although they should be included for 5 or more lines of programming code.
* Screenshots and images should be no larger than NxM pixels.  If a larger image is necessary, then markup should be added for a lightbox.

## Docutils admonitions/Sphinx paragraph-level markup

Only a few admonition types have distinct styles in the Sphinx theme, which makes the other types useless and forces you to use an inappropriate type. All of them should have a left margin at minimum. The following suggestions come from [Sphinx documentation](http://sphinx-doc.org/markup/para.html).

* note: least severe, so just a box outline.  pencil or notepad icon?
* tip, hint, info: a subtle, friendly-looking style, not attention-grabbing. Perhaps a colored background and icon.  white on blue is an appropriate color.  lower case "i".
* attention, caution, important, warning: more attention-grabbing style. Definitely a colored background.  black on yellow is an appropriate color.
* danger, error: even more attention-grabbing, severe looking.  white on red is an appropriate color.
* deprecated, versionadded, versionchanged: syntax for these admonitions is a little peculiar.  The admonition should be on the first line followed by a version number.  The second and subsequent lines should be indented, but there should be no vertical space between the first and second lines.  Examples of .rst markup and rendered HTML content follow.
```
    # rst
    .. deprecated:: 1.5
        Use :meth:`pyramid.request.Request.has_permission` instead.

    # HTML
    <div class="deprecated">
        <p><span class="versionmodified">Deprecated since version 1.5: </span>
        Use <a class="reference internal" href="request.html#pyramid.request.Request.has_permission"
            title="pyramid.request.Request.has_permission">
        <tt class="xref py py-meth docutils literal">
        <span class="pre">pyramid.request.Request.has_permission()
        </span></tt></a> instead.</p>
    </div>
```
* admonition: this is not precisely defined, so maybe just indent left without a box
* where do sidebars fit into this?  Sidebars in HTML markup often do not align with the content they reference, so the intended context is lost. Additionally code samples get squished and require horizontal scrolling. Example of both scenarios: http://docs.pylonsproject.org/projects/pyramid/en/master/narr/templates.html#debugging-templates To resolve this issue, I'd suggest using HTML styles that keep the sidebar within the flow of the page.

## Example Themes

* https://github.com/snide/sphinx_rtd_theme
* https://github.com/bitprophet/alabaster
* https://github.com/ryan-roemer/sphinx-bootstrap-theme
* http://pythonhosted.org/cloud_sptheme/  (used by passlib, with modified color schemes)

## References
1. http://baymard.com/blog/line-length-readability
1. http://blog.fawny.org/2005/09/21/measures/
1. A pretty good base for CSS3 is Normalize.  HTML5Boilerplate switched from Eric Meyer's reset.css to use Normalize.  http://necolas.github.com/normalize.css/  [BIG +1 on Normalize over reset.css, as it makes troubleshooting CSS vastly easier.  @stevepiercy]
1. Sphinx paragraph-level markup: http://sphinx-doc.org/markup/para.html
1. Docutils admonitions: http://docutils.sourceforge.net/docs/ref/rst/directives.html#admonitions
1. [Tango desktop icons](http://tango.freedesktop.org/Tango_Icon_Library#Download)
1. Pocoo's Style Guide (really good example): http://flask.pocoo.org/docs/styleguide/
1. Example of a heavily customized Sphinx theme which may have some of the features enumerated above [LassoGuide](http://lassoguide.com/)