# Zensical migration TODOs

Created during the MkDocs -> Zensical migration (see `AGENTS.md`-style
conversion plan in `dmccreary/zensical-test`). This file is matched by
`exclude_docs:` and is excluded from the built site, search, and the
sitemap.

## `glightbox` lightbox is silently dropped under Zensical (not a blocker)

`plugins: - glightbox` is still active in `mkdocs.yml`. Under `mkdocs
build`, the plugin wraps lightbox-eligible images in
`<a class="glightbox" ...>` **and** injects `assets/stylesheets/glightbox.min.css`,
`assets/javascripts/glightbox.min.js`, and a `GLightbox({...})` init
script, so clicking one of those images opens a nice in-page zoom overlay.

Under `zensical build`, the same `<a class="glightbox" ...>` markup is
still emitted (confirmed on `docs/about.md`'s author headshot and 3 other
pages), but the CSS/JS bundle and the init script are not — Zensical does
not run third-party plugins beyond its own built-in set. The build is
clean (no error, no warning) and the link still works; it just opens the
raw image file in the browser instead of a styled lightbox popup. Same
class of regression already seen fleet-wide with `mkdocs-network-graph-plugin`
in `fft-benchmarking` — flagged per the author's standing call ("not a
blocker, don't chase a fix"), not fixed here.

## `docs/sims/index-screen-image.png` does not exist

`docs/sims/index.md`'s `image:`/`og:image:` frontmatter points at
`sims/index-screen-image.png`, but no such file exists in the repo. This
is a genuine pre-existing content gap (not introduced by the migration,
and not fabricated to close it) — the social-preview card for the
MicroSims list page will 404 until a real screenshot is added at that
path.
