# Upstream update: Bnyro/GermanProviders

> This file is generated automatically. The Nuvio JavaScript providers are NOT overwritten automatically.

## Commits

- e37a51e kinoking: extract more stream links for series
- fb03fa5 fix: xcine crashes when stream URLs are malformed (closes #36)
- baa6a09 kinoking: fix movie playback
- 94036dd xcine: re-add provider (side up again)
- 234e402 aniworld: switch to new website layout
- 2589f45 feat(zdf): add new plugin
- bf02f1f hdfilme: fix crashes when series has no stream sources available
- 3811024 moflix: set user agent to something that is not cloudflared
- b98e22b filmfrei: rewrite provider from scratch (new website layout)

## Changed Kotlin files

### aniworld

- D Aniworld/src/main/kotlin/com/bnyro/Aniworld.kt

### filmfrei24

- M FilmFrei24/src/main/kotlin/com/bnyro/FilmFrei.kt

### hdfilme

- M HDFilme/src/main/kotlin/com/bnyro/HDFilme.kt

### kinoking

- M KinoKing/src/main/kotlin/com/bnyro/KinoKing.kt

### moflix

- M Moflix/src/main/kotlin/com/bnyro/Moflix.kt

### serienstream

- M Serienstream/src/main/kotlin/com/bnyro/Serienstream.kt
- M Serienstream/src/main/kotlin/com/bnyro/SerienstreamPlugin.kt

### Unmapped / needs review

- A Xcine/src/main/kotlin/com/bnyro/KinoKisteClub.kt
- A Xcine/src/main/kotlin/com/bnyro/Movie4k.kt
- A Xcine/src/main/kotlin/com/bnyro/Streamcloud.kt
- A Xcine/src/main/kotlin/com/bnyro/XCineBase.kt
- A Xcine/src/main/kotlin/com/bnyro/XCineExtractors.kt
- A Xcine/src/main/kotlin/com/bnyro/XCinePlugin.kt
- A Xcine/src/main/kotlin/com/bnyro/XcineRU.kt
- A ZDF/src/main/kotlin/com/bnyro/ZDF.kt
- R ZDF/src/main/kotlin/com/bnyro/ZDFPlugin.kt (from Aniworld/src/main/kotlin/com/bnyro/AniworldPlugin.kt)

## Possible new upstream providers

- Xcine/src/main/kotlin/com/bnyro/KinoKisteClub.kt
- Xcine/src/main/kotlin/com/bnyro/Movie4k.kt
- Xcine/src/main/kotlin/com/bnyro/Streamcloud.kt
- Xcine/src/main/kotlin/com/bnyro/XCineBase.kt
- Xcine/src/main/kotlin/com/bnyro/XCineExtractors.kt
- Xcine/src/main/kotlin/com/bnyro/XCinePlugin.kt
- Xcine/src/main/kotlin/com/bnyro/XcineRU.kt
- ZDF/src/main/kotlin/com/bnyro/ZDF.kt

## Other changed files

- M FilmFrei24/build.gradle.kts
- M HDFilme/build.gradle.kts
- M KinoKing/build.gradle.kts
- M Moflix/build.gradle.kts
- M Serienstream/build.gradle.kts
- A Xcine/build.gradle.kts
- R Xcine/src/main/AndroidManifest.xml
- R ZDF/build.gradle.kts
- A ZDF/src/main/AndroidManifest.xml

## Nuvio files to review

- src/aniworld/index.js → likely review target
- src/filmfrei24/index.js → likely review target
- src/hdfilme/index.js → likely review target
- src/kinoking/index.js → likely review target
- src/moflix/index.js → likely review target
- src/serienstream/index.js → likely review target

## Upstream comparison

- Previous: 3fe86ddf4dc789392cf53f4c66716c17c4fb0f36
- Current: e37a51ea3b3167aff57b9032f08e5c5010d9e6eb
- Compare: https://github.com/Bnyro/GermanProviders/compare/3fe86ddf4dc789392cf53f4c66716c17c4fb0f36...e37a51ea3b3167aff57b9032f08e5c5010d9e6eb

## Porting procedure

1. Review the upstream Kotlin diff.
2. Check the corresponding src/<provider>/index.js.
3. Port only the functional changes that apply to Nuvio.
4. Run `npm ci && npm run build && npm test`.
5. Test the affected provider in Nuvio before merging.
