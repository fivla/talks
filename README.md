# Talks

Published presentation slides by Kjartan Aanestad (Fivla), hosted on GitHub Pages at **https://fivla.github.io/talks/**.

## Talks

- **Kotlin Coroutines in Ktor** (2026)
  - [Interactive slides](https://fivla.github.io/talks/kotlin-coroutines-in-ktor/)
  - [PDF](https://fivla.github.io/talks/kotlin-coroutines-in-ktor/slidev-exported.pdf)
- **Notebooks er ikke bare Python - Hva med å kode de i Kotlin med Kotlin Notebook?** (2025)
  - [Interactive slides](https://fivla.github.io/talks/kotlin-notebook/)

## Adding a talk

1. Build or export the talk into `<slug>/` at the repository root (see [Updating a Slidev talk](#updating-a-slidev-talk) below).
2. Add an entry for the talk to `talks.json` (and optionally to the list above). `index.html` builds its talk list from `talks.json` automatically, so you do not need to edit `index.html`.
   - Required fields: `title` (string), `slides` (path relative to `https://fivla.github.io/talks/`), and either `events` (at least one entry) or `year` (integer).
   - `events` (optional): list of occasions where the talk was given. Each event has:
     - `name` (required): event name (if it does not include the year, the year from `date` is appended when displayed, e.g. `"Oslo Kotlin Meetup"` → `"Oslo Kotlin Meetup 2026"`).
     - `date` (required): `"YYYY"`, `"YYYY-MM"`, or `"YYYY-MM-DD"`.
     - `url` (optional): any `https://` link to the event's page for the talk.
     - Events are shown newest first, and talks are sorted by their latest event. When `events` is present, `year` can be omitted; a talk without `events` still needs `year`.
   - `speakers` (optional): list of speaker names (e.g. `["Kjartan Aanestad"]`), so a talk can have one or more speakers.
   - Other optional fields: `topic`, `lang` (language of the talk, e.g. `"en"` or `"nb"`), `description`, and `pdf` (path relative to `https://fivla.github.io/talks/`).
   - Links in `slides` and `pdf` must stay within `https://fivla.github.io/talks/`.
3. Push to `main` and wait for GitHub Pages to publish the change.
4. Rebuild **fivla.no** so the new talk appears there: in the `fivla/fivla-web` repository, go to **Actions → CI and deploy → Run workflow** on `main` (any push to `fivla-web`'s `main` also triggers a rebuild).

Note: a `talks.json` that does not match the expected format (or contains `slides`/`pdf` links outside `https://fivla.github.io/talks/`, or non-`https://` event URLs) stops the `fivla.no` build, and the live site stays as it is.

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
