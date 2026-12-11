# Talks

Published presentation slides by Kjartan Aanestad (Fivla), hosted on GitHub Pages at **https://fivla.github.io/talks/**.

## Talks

- **Kotlin Coroutines in Ktor** (2026)
  - [Interactive slides](https://fivla.github.io/talks/kotlin-coroutines-in-ktor/)
  - [PDF](https://fivla.github.io/talks/kotlin-coroutines-in-ktor/slidev-exported.pdf)

## Adding a talk

1. Build or export the talk into `<slug>/` at the repository root (see [Updating a Slidev talk](#updating-a-slidev-talk) below).
2. Add an entry for the talk to `talks.json` (and optionally to the list above). `index.html` builds its talk list from `talks.json` automatically, so you do not need to edit `index.html`.
   - Required fields: `title` (string), `year` (integer), and `slides` (path relative to `https://fivla.github.io/talks/`).
   - Optional fields: `topic`, `lang` (language of the talk, e.g. `"en"` or `"nb"`), `description` (shown on `index.html`), and `pdf` (path relative to `https://fivla.github.io/talks/`).
   - Links in `slides` and `pdf` must stay within `https://fivla.github.io/talks/`.
3. Push to `main` and wait for GitHub Pages to publish the change.
4. Rebuild **fivla.no** so the new talk appears there: in the `fivla/fivla-web` repository, go to **Actions → CI and deploy → Run workflow** on `main` (any push to `fivla-web`'s `main` also triggers a rebuild).

Note: a `talks.json` that does not match the expected format (or contains links outside `https://fivla.github.io/talks/`) stops the `fivla.no` build, and the live site stays as it is.

## Updating a Slidev talk

From the talk's `slides/` directory:

```bash
npx slidev build \
  --without-notes \
  --download \
  --base /talks/<slug>/ \
  --router-mode hash \
  --out <path-to-talks-repo>/<slug>
```
