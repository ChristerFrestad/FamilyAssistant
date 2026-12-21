# ANALYSE: Node 22 LTS + Vite 8 og utsatte Dependabot-majorer (2026-12-21)

**Bakgrunn:** Runtime og frontend-toolchain står på Node 20 og Vite 6.
Tre åpne Dependabot-PR-er er utsatt fordi de krever nyere Node/Vite:

- #210 better-sqlite3 12.11.1 → 13.x (krever Node >= 22)
- #209 jsdom 29.1.1 → 30.x (krever Node ^22.22.2)
- #208 @vitejs/plugin-react 4.7.0 → 6.x (krever Vite 8)

Oppgaven er å løfte Node til 22 LTS og Vite til 8, og absorbere de tre
majorene i én fokusert PR. Ingen skjema- eller migrasjonsendring.

## 2.1 Reisen

Utvikler eller CI bygger og tester:
1.1. `package.json` `engines.node` krever Node 22.22.2+ (jsdom 30-gulv)
1.2. GitHub Actions setter `node-version: 22.x` på test, coverage, audit,
     SBOM, backup-restore, performance, release
1.3. `npm ci` installerer better-sqlite3 13 (N-API, Node >= 22)
1.4. Backend-tester kjører mot WAL + FK + eksisterende migrasjoner
1.5. Klient-tester kjører i jsdom 30 via Vitest 4 (peer støtter Vite 8)
1.6. `vite build` bruker Vite 8 + plugin-react 6 og skriver `public/v2/`

Container-oppstart (Portainer):
2.1. `docker buildx` bygger `linux/amd64` og `linux/arm64`
2.2. Stage 1a (`node:22-bookworm-slim`) kjører Vite 8-build
2.3. Stage 1b installerer produksjonsdeps og laster better-sqlite3 13
     2.3.1. Prebuild for linux x64/arm64 brukes når den matcher
     2.3.2. Ellers kompilerer `python3` + `build-essential` native addon
2.4. Stage 2 runtime (`node:22-bookworm-slim`) kopierer `node_modules`
2.5. Entrypoint retter volum-eierskap, Node starter, `initDB()` setter
     WAL + FK og kjører eksisterende migrasjoner
2.6. Healthcheck mot `/health` blir grønn

Bare-metal / systemd:
3.1. `install.sh` / `setup-rpi5.sh` installerer Node 22 LTS via NodeSource
3.2. `npm ci --omit=dev` bygger eller laster better-sqlite3 13
3.3. Tjenesten starter på Node 22

## 2.2 Domenemodell-påvirkning

Ingen entiteter eller forretningsregler endres.

```
package.json / package-lock.json: engines + fire pakkeoppgraderinger
Dockerfile: node:20-bookworm-slim → node:22-bookworm-slim (alle stages)
.github/workflows/*.yml: Node 20.x → 22.x
server/db.js: uendret API; bedre-sqlite3 13 lastes via require()
server/migrations/**: urørt
docs/DOMAIN_MODEL.md: ingen endring
```

## 2.3 Edge cases

1. Node 20 i PATH etter oppgradering — `engines` og better-sqlite3 13
   avviser `<22`; install-skript må kreve major >= 22.
2. Node 22.0–22.22.1 — Vite 8 godtar >=22.12, men jsdom 30 krever
   ^22.22.2. `engines` settes til `>=22.22.2 <23`.
3. Frontend-builder bruker `npm ci --ignore-scripts`. Vite 8/Rolldown
   leverer native optional packages; hvis build feiler uten scripts,
   må frontend-stagen tillate install-scripts.
4. better-sqlite3 13 prebuild mangler for en arkitektur — builder har
   allerede python3 + build-essential for fallback-kompilering.
5. linux/arm64 (RPi) — samme bookworm-slim-base som i dag, byttet til
   Node 22; N-API-prebuild skal virke på tvers av Node-ABI.
6. Vite 8 `build()` kaster `BundleError` — isolation-testen leser
   `error.message`; justeres bare hvis plugin-teksten ikke lenger matcher.
7. `build.rollupOptions` er deprecated alias i Vite 8 — beholdes med
   mindre build feiler; ingen unødvendig config-omskriving.
8. jsdom 30 endrer `getComputedStyle()` (lengder til piksler) — klient-
   tester kan feile på CSS-assertions; fiks kun det som faktisk brekker.
9. Branch protection kan fortsatt kreve sjekknavnet
   `Test (Node 20.x, ubuntu-latest)` — jobbnavn oppdateres til 22.x og
   PR-en dokumenterer at required checks må følge etter.
10. Eksisterende SQLite-fil på volum — migrasjoner er urørt; WAL/FK
    settes som før ved `initDB()`.
11. `vite-plugin-pwa` 1.3.0 i lockfilen støtter allerede Vite 8-peer;
    ingen PWA-major med mindre build krever det.
12. Vitest 4.1.12 har peer `vite ^6 || ^7 || ^8` — behold 4.x.

## 2.4 Konsekvenser på tvers

- Frontend: Vite 8 + plugin-react 6; config bare hvis build/tester krever
- Backend: better-sqlite3 13; ingen SQL- eller skjemendring
- Docker: Node 22-base på alle tre stages; multiarch uendret strategi
- CI: alle Node 20-pinninger til 22; coverage-artifact navn oppdateres
- Install: NodeSource 22.x i `install.sh`, `setup-rpi5.sh`, `start.sh`,
  `DEPLOY.md`
- Docs: README, CONTRIBUTING, CI.md, runbooks — Node 22 som gjeldende
- OpenAPI: ingen endring
- Tester: kun nødvendige Vite 8 / jsdom 30-justeringer
- DOMAIN_MODEL.md: nei

## 2.5 Beslutninger

```
DECISION: Node engines-gulv
RECOMMENDATION: ">=22.22.2 <23"
WHY: jsdom 30 krever ^22.22.2; better-sqlite3 13 krever >=22; Vite 8
     krever >=22.12. Ett gulv dekker CI og produksjon. Øvre grense <23
     beholder dagens policy om å ikke late som Node 23+ er testet.
ALTERNATIVES:
- >=22.12.0 <23: produksjon OK, men jsdom 30 kan avvise tidlige 22.12–22.22.1
- >=22.22.2 uten øvre grense: Node 24/26 kan installeres uten CI-dekning
CONSEQUENCE IF DIFFERENT: Enten for lavt gulv for tester, eller bredere
runtime enn det CI faktisk kjører.
```

```
DECISION: Docker base image
RECOMMENDATION: node:22-bookworm-slim på alle tre stages
WHY: Samme Debian-suite som i dag (glibc, apt, UID 1000 node-bruker),
     offisiell multiarch amd64+arm64. Bytte til trixie er unødvendig
     risiko for Portainer-oppstart.
ALTERNATIVES:
- node:22-trixie-slim: nyere glibc, kan bryte native addon mot bookworm-hosts
- pin SHA256: mer reproducerbart, men repoet pinner ikke digest i dag
CONSEQUENCE IF DIFFERENT: Enten ABI/glibc-risiko, eller større Dockerfile-diff.
```

```
DECISION: Pakkeversjoner
RECOMMENDATION: vite 8.4.5, @vitejs/plugin-react 6.3.1, better-sqlite3 ^13.2.0,
jsdom 30.1.3 (nyeste 30.x, ikke 31)
WHY: Oppgaven ber om 13.x / 30.x / 6.x / 8.x. Dependabot pekte på eldre
     patcher; nyeste innenfor samme major er tryggere. jsdom 31 er utenfor
     scope.
ALTERNATIVES:
- Pinne Dependabot-versjonene 13.0.3 / 30.0.1 / 6.0.5: løser PR-ene, men
  etterlater kjente patch-fikser
- Hoppe til jsdom 31: ekstra major uten krav
CONSEQUENCE IF DIFFERENT: Enten mer drift, eller scope-glidning.
```

```
DECISION: Beholde Vitest 4 og vite-plugin-pwa 1.3
RECOMMENDATION: Ikke bump med mindre install/build/tester feiler
WHY: Vitest 4.1 støtter Vite 8. Lockfilen har allerede vite-plugin-pwa
     1.3.0 med Vite 8-peer. Unødvendige majors øker risiko.
ALTERNATIVES:
- Vitest 5: ny major, Node-gulv og API-endringer uten behov
- vite-plugin-pwa 2: ny major uten krav
CONSEQUENCE IF DIFFERENT: Større diff og mer kompatibilitetsarbeid.
```

```
DECISION: CI-jobbnavn
RECOMMENDATION: Endre "Node 20.x" til "Node 22.x" i job names
WHY: Runtime skal være konsistent. Beholde 20 i navnet mens 22 kjører
     ville vært misvisende.
ALTERNATIVES:
- Beholde gamle required-check-navn: branch protection matcher, men lyver
  om Node-versjon
CONSEQUENCE IF DIFFERENT: Operatør må oppdatere required status checks
etter merge hvis protection pinner de gamle navnene.
```

## 2.6 Portainer startup-risk check

- Dockerfile: **ja** (base image Node 20 → 22)
- `.dockerignore`: nei
- `docker-compose.yml`: nei
- `server/http/bootstrap.js`: nei
- `server/config.js`: nei
- `server/index.js`: nei
- `server/db.js` / `server/migrations/**`: nei (driver-major, ikke skjema)
- `install.sh`: **ja** (Node 20 → 22 install)
- `bootstrap.json`: nei
- Nye env-krav for oppstart: nei

PORTAINER-RISK er utløst. Se eget avsnitt under.

## Portainer startup risk

Oppstartssti:
Portainer pull → container create → bootstrap → config load → db init →
migrations → server ready → healthcheck

Endringen treffer:
1. Image pull: ny tag bygget på `node:22-bookworm-slim`
2. Container create: samme entrypoint, tini, gosu, UID 1000
3. db init: better-sqlite3 13 lastes; WAL/FK/migrasjoner uendret

Hva som kan gå galt:
- Native addon mangler for arm64 og kompilering feiler i builder
- Prebuild krever nyere glibc enn bookworm (ikke forventet på slim)
- Frontend-build feiler i stage 1a (Vite 8 / ignore-scripts)
- Node 22 endrer en runtime-API som serveren bruker (lav sannsynlighet)

Rollback: Portainer pinner forrige image-digest / `:main` fra før merge.
Databasefil og volum er uendret; rollback av image er tilstrekkelig.

Verifikasjon: lokal Node 22 + better-sqlite3 13 load/WAL/FK/migrations;
CI Docker-workflow bygger `linux/amd64,linux/arm64` på PR fordi
Dockerfile og package.json endres. Merge krever operatørgodkjenning.

## 2.7 ISO 25010

Maintainability: liten positiv (én LTS-linje, færre utsatte majors)
Functional suitability: uendret (ingen domenefunksjon)
Security: uendret eller svakt positiv (nyere SQLite i better-sqlite3 13)
Portability: uendret mål (amd64+arm64); Node 20 droppes bevisst
Compatibility: Node 20 støttes ikke lenger
Reliability: avhenger av native addon på arm64 — verifiseres i Docker CI

Ingen karakteristikk >= 8.0 skal trekkes under 8.0. Ærlig vurdering:
portability/compatibility endres fordi Node 20 fjernes; det er tilsiktet.

## 2.8 Plan

1. `docs(analysis): add analysis for node22 vite8 upgrade`
2. Runtime + deps + CI/Docker/install i én logisk oppgraderingscommit
   (lockfilen alene overstiger 200 linjer; unntak fordi lockfil-diff
   ikke kan deles uten å gjøre treet inkonsistent)
3. Eventuelle Vite 8 / jsdom 30 test- eller config-fikser
4. Lokal verifikasjon: sqlite-load, tester, lint, format, typecheck,
   build, audit
5. Push + PR mot main, ikke merge

## 2.9 Kompleksitetsvurdering

Ikke «small». Flere runtime-flater, native addon, Docker-base og tre
majors. Analysen over er påkrevd. Ingen domenemodell-endring.
