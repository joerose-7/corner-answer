# Corner Answer

A free check that shows a local shop what AI assistants can read on its website, and writes the files that fix what's missing.

The website is the `docs/` folder, served by GitHub Pages.

- `docs/engine.js` scores pages and writes the fixes. It makes no network calls.
- `docs/reader.js` opens public pages through the Jina reader.
- `build.js` writes the HTML pages. Run `node build.js` after changing it. When you change a script or the styles, raise the `?v=` number so browsers fetch the new copy.

## Opening for business

1. In `build.js`, set `EMAIL` to the address shops should write to and `OPEN` to `true`.
2. Run `node build.js` and commit. The pricing page then shows the email link, and search engines can list the site.

Never put a client's report or files in this repo. It's public.
