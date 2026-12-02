# Talks

Published presentation slides by Kjartan Aanestad (Fivla), hosted on GitHub Pages at **https://fivla.github.io/talks/**.

## Talks

- **Kotlin Coroutines in Ktor** (2026)
  - [Interactive slides](https://fivla.github.io/talks/kotlin-coroutines-in-ktor/)
  - [PDF](https://fivla.github.io/talks/kotlin-coroutines-in-ktor/slidev-exported.pdf)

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
