# CLASS

The move from applying styling in `STYLE` blocks rather than directly in a `CLASS` was started in [2002](https://github.com/mapserver/mapserver/commit/cb263c07c2462762baced4f9d6c0a69b5a428922), and marked as deprecated in version 6. 

For new users being able to set styles at both `CLASS` and `STYLE` is probably confusing, and would be better to follow the Zen of Python:

> There should be one-- and preferably only one --obvious way to do it.

For v8 I propose removing these styling related keywords from the `CLASS` codebase and docs. 

Currently the following `CLASS` keywords are mapped to `STYLE 0` in a `CLASS` for backwards compatibility (see mapfile.c):

- MINSIZE
- MAXSIZE
- BACKGROUNDCOLOR
- COLOR
- OUTLINECOLOR
- SIZE
- SYMBOL

The following are mapped to `STYLE 1`:

- OVERLAYBACKGROUNDCOLOR
- OVERLAYCOLOR
- OVERLAYMAXSIZE
- OVERLAYMINSIZE
- OVERLAYOUTLINECOLOR
- OVERLAYSIZE
- OVERLAYSYMBOL

# Other Possible Changes

Decide upon when to use new keywords and when to use processing directives e.g. 

- See #5839 for discussions on rendering options for a `LAYER`
- SVG styling syntax discussions - see https://lists.osgeo.org/pipermail/mapserver-dev/2019-September/015823.html

