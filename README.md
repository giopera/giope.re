# giope.re

Homepage of <https://giope.re>: a static page in `web/` that lists the public sites, each with a
screenshot and a short description. A push to `main` publishes it on GitHub Pages.

To add a site, put a 1200×750 screenshot in `web/img/` and copy one of the `<li>` blocks in `web/index.html`.

When you replace an image, raise the `?v=` number after its name in `web/index.html`, so browsers fetch the new one.

The page follows the system theme. The sun/moon button saves another choice in the `giope_theme` cookie, which is
shared with the other `giope.re` sites.
