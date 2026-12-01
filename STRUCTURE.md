# Mapped: file structure

Every tracked file in the private source repository, 369 in all, as of the current main branch. Directories deeper than three levels, and long lists of files, are summarized.

```
├── .github/
│   └── workflows/
│       └── ci.yml
├── e2e/
│   ├── accounts.spec.ts
│   ├── game.spec.ts
│   ├── helpers.ts
│   ├── learn.spec.ts
│   ├── phone.spec.ts
│   ├── seas.spec.ts
│   └── topics.spec.ts
├── migrations/
│   ├── 0001_init.sql
│   ├── 0002_abandoned_index.sql
│   ├── 0003_imported_boards.sql
│   ├── 0004_rank_by_found.sql
│   └── 0005_retire_old_capitals.sql
├── public/
│   ├── flags/
│   │   ├── AFG.svg
│   │   ├── AGO.svg
│   │   ├── ALB.svg
│   │   ├── AND.svg
│   │   ├── ARE.svg
│   │   ├── ARG.svg
│   │   ├── ARM.svg
│   │   ├── ATG.svg
│   │   ├── AUS.svg
│   │   ├── AUT.svg
│   │   ├── AZE.svg
│   │   ├── BDI.svg
│   │   └── … and 185 more files
│   ├── _headers
│   ├── favicon.svg
│   ├── privacy.css
│   ├── privacy.html
│   └── theme.js
├── scripts/
│   ├── data/
│   │   └── ne_50m_geography_marine_polys.geojson
│   ├── build-flags.ts
│   ├── build-geo.ts
│   ├── build-seas.ts
│   ├── check-size.ts
│   └── recompute-bests.sql
├── src/
│   ├── api/
│   │   ├── client.ts
│   │   ├── names.ts
│   │   ├── resume.ts
│   │   ├── session.ts
│   │   └── types.ts
│   ├── data/
│   │   ├── capitals.ts
│   │   ├── countries.ts
│   │   ├── facts.ts
│   │   ├── flagLookalikes.ts
│   │   ├── flags.ts
│   │   ├── geo-meta.json
│   │   ├── geoMeta.ts
│   │   ├── lookup.ts
│   │   ├── seaMeta.ts
│   │   ├── seas-meta.json
│   │   ├── seas.topo.json
│   │   ├── seas.ts
│   │   └── … and 3 more files
│   ├── game/
│   │   ├── capitalChoices.ts
│   │   ├── choices.ts
│   │   ├── flagChoices.ts
│   │   ├── format.ts
│   │   ├── hints.ts
│   │   ├── learn.ts
│   │   ├── log.ts
│   │   ├── progress.ts
│   │   ├── ranking.ts
│   │   ├── reducer.ts
│   │   ├── rng.ts
│   │   ├── scope.ts
│   │   ├── topics.ts
│   │   └── types.ts
│   ├── map/
│   │   ├── WorldMap.tsx
│   │   ├── geometry.ts
│   │   ├── useSeaShapes.ts
│   │   └── useShapes.ts
│   ├── match/
│   │   ├── capitalIndex.ts
│   │   ├── distance.ts
│   │   ├── match.ts
│   │   ├── nameIndex.ts
│   │   ├── normalize.ts
│   │   └── seaIndex.ts
│   ├── store/
│   │   ├── bests.ts
│   │   ├── imported.ts
│   │   ├── learned.ts
│   │   ├── storage.ts
│   │   └── theme.ts
│   ├── styles/
│   │   ├── account.css
│   │   ├── chrome.css
│   │   ├── global.css
│   │   ├── map.css
│   │   ├── screens.css
│   │   └── tokens.css
│   ├── ui/
│   │   ├── CenterCard.tsx
│   │   ├── Choices.tsx
│   │   ├── CountryPrompt.tsx
│   │   ├── DeleteAccount.tsx
│   │   ├── FlagCard.tsx
│   │   ├── GiveUpDialog.tsx
│   │   ├── GuessInput.tsx
│   │   ├── HintCard.tsx
│   │   ├── Icon.tsx
│   │   ├── Leaderboard.tsx
│   │   ├── LearnCard.tsx
│   │   ├── LearnSummary.tsx
│   │   └── … and 20 more files
│   ├── App.tsx
│   ├── d3-geo-projection.d.ts
│   ├── headers.ts
│   └── main.tsx
├── tests/
│   ├── api/
│   │   ├── client.test.ts
│   │   └── resume.test.ts
│   ├── data/
│   │   ├── data.test.ts
│   │   ├── geo.test.ts
│   │   ├── lookup.test.ts
│   │   └── seas.test.ts
│   ├── deploy/
│   │   └── headers.test.ts
│   ├── game/
│   │   ├── capitalChoices.test.ts
│   │   ├── choices.test.ts
│   │   ├── flagChoices.test.ts
│   │   ├── format.test.ts
│   │   ├── hints.test.ts
│   │   ├── learn.test.ts
│   │   ├── log.test.ts
│   │   ├── progress.test.ts
│   │   ├── ranking.test.ts
│   │   ├── reducer.test.ts
│   │   ├── scope.test.ts
│   │   └── topics.test.ts
│   ├── map/
│   │   └── geometry.test.ts
│   ├── match/
│   │   ├── distance.test.ts
│   │   ├── match.test.ts
│   │   ├── normalize.test.ts
│   │   └── seaIndex.test.ts
│   ├── store/
│   │   ├── bests.test.ts
│   │   ├── imported.test.ts
│   │   └── learned.test.ts
│   ├── ui/
│   │   ├── accountText.test.ts
│   │   ├── router.test.ts
│   │   └── shapeStates.test.ts
│   └── worker/
│       ├── auth.test.ts
│       ├── games.test.ts
│       ├── harness.ts
│       ├── imports.test.ts
│       ├── play.ts
│       ├── replay.test.ts
│       └── wrangler.test.jsonc
├── worker/
│   ├── auth.ts
│   ├── boards.ts
│   ├── crypto.ts
│   ├── env.ts
│   ├── games.ts
│   ├── http.ts
│   ├── imports.ts
│   ├── index.ts
│   └── replay.ts
├── .dev.vars.example
├── .gitignore
├── LICENSE
├── README.md
├── index.html
├── package-lock.json
├── package.json
├── playwright.config.ts
├── tsconfig.json
├── vite.config.ts
└── wrangler.jsonc
```
