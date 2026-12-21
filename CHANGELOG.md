# Changelog

Alle endringer i dette prosjektet dokumenteres her.
Formatet følger [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
og versjonering følger [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed — Node 22 LTS, Vite 8, and deferred Dependabot majors

Runtime moves from Node 20 to Node 22 LTS (`engines`, Docker
`node:22-bookworm-slim`, GitHub Actions, install scripts). Frontend
build moves from Vite 6 to Vite 8 with `@vitejs/plugin-react` 6.
Absorbs Dependabot #208, #209, and #210: `better-sqlite3` 13,
`jsdom` 30, and `@vitejs/plugin-react` 6. Database schema and
migrations are unchanged.

### Changed — New-family seed no longer auto-shops branded household packs

A freshly onboarded family used to get the full demo consumable catalog
(Ajax baderomsspray, Ajax allrengjøring 1.5L, Libero, Dr. Greve, …) at
`currentQty: 0` with `autoAdd: true`. Generating the first weekly
shopping list then asked every family to buy that inventory.

Live seed is now a small generic staple set (toalettpapir, oppvaskmiddel,
kjøkkenrull, søppelposer) with `autoAdd` off. The branded/baby/personal-care
list stays in `seed.consumableCatalog` as templates and is not inserted.
Existing families with consumable rows are unchanged. Shopping generate
is unchanged (still auto-adds tracked packs that are below threshold).

### Changed — Instance env vs family models in Settings

Kassal and stack LLM keys live in process env (every family). Family
owners can no longer write `/api/settings/env`. Families that want
their own AI engine still use `family_llm_config` / `/api/family/llm`.
If a family has no row, the dispatcher falls back to the instance key.
Settings shows Kassal as instance-scoped and AI as family-or-instance.

### Fixed — Portainer API keys reach the container

`KASSAL_API_KEY` (and Resend / OpenAI / Anthropic / xAI) set in the
Portainer stack env never arrived in Node. Compose now maps them as
`${VAR:-}` the same way marketing hosts already do.

### Fixed — PWA no longer replaces the landing page with /login

Workbox default `directoryIndex` mapped `GET /` to the precached SPA
`index.html` before `navigateFallbackDenylist` ran. After a visit to
`/login` the worker controlled the origin, so apex `/` became the
React shell and AuthGuard sent anonymous users to `/login`.

- `directoryIndex: null` in the Vite PWA GenerateSW config
- Apex `/` goes to the network again (marketing HTML)
- `/sw.js` is `Cache-Control: no-store` so a CDN cannot keep the old worker
- Facebook/Messenger/Instagram in-app browsers never register the PWA worker
- Marketing documents drop `X-Frame-Options: DENY` and use CORP `cross-origin`
  so a shared apex link can be read inside Messenger
- Share card is `{{CANONICAL}}/og-image.png`, not an SVG emblem
- Marketing homepage no longer `<link rel="preload">`s fonts; Facebook
  in-app browsers can stay on the loading spinner until those CORS
  preloads finish (or never do)
- `HEAD /` and `HEAD /login` return 200 with `Content-Length` and no
  body. A keep-alive HEAD without length looks hung to Messenger.
- Bare-host request-targets (`example.com` without `/`) normalize to
  `/` so Messenger shares without a trailing slash still hit landing.

### Changed — Marketing homepage: one story, no cropped screenshots

Mobile-first rewrite of `GET /`. HTML mock of «I dag» instead of
widescreen English captures in a phone frame. One how-it-works
block. Four tabs, four FAQ, no Pi/Portainer on the front.

### Added — Public marketing site for Hverdagsplanleggeren (2026-08-15)

When `MARKETING_HOSTS` is set, `GET /` can serve a crawlable landing
page instead of the SPA. The 5-second sentence is one place for
dinner, chores, the kitchen (pantry), and the shopping list.

- Same origin as the app: `/` is the landing, `/login` stays the SPA
- `MARKETING_HOSTS` (default empty — self-host `/` is still the SPA)
- Static HTML in `marketing/`, path-gated in `server/http/marketing.js`
- `robots.txt`, `sitemap.xml`, `llms.txt`, JSON-LD for agentic search
- `/login` and `/dashboard` send `X-Robots-Tag: noindex, nofollow`
- Login accepts `?mode=register`; signed-in users bounce to `/dashboard`

Operator production hostnames stay in Portainer env, not in git.

### Added — Username/password auth with progressive email verification (2026-08-10)

Low-barrier registration with username + password. Progressive email
verification within a configurable grace period (default 60 days via
`EMAIL_VERIFICATION_GRACE_SECONDS`). Settings banner prompts verification.
Magic-link and Google OAuth remain fully parallel.

- Migration `031_password_auth.sql` (additive columns + partial unique index)
- `server/auth/password.js` + password-hash helpers
- Client: Login screen password mode, SetPassword, EmailVerificationBanner
- Config: `PASSWORD_AUTH_ENABLED` (default true in non-prod)
- Full test coverage; hooks ordering fixed for react-hooks/rules-of-hooks

See `docs/analyses/2026-08-07-password-auth-parallel.md`.

### Added — PWA Phase 2: production icons + offline core flows (2026-08-10)

Fully installable PWA with production-ready SVG icons (any + maskable)
and Workbox runtime caching so the three core family surfaces stay usable
offline after the first visit.

- SVG icons (`icon.svg`, `icon-maskable.svg`) with house + family + heart
  motif, brand colour `#2563eb`
- `manifest.webmanifest` + VitePWA config updated for SVG + maskable purpose
- Workbox: NetworkFirst for `/api/shopping` and `/api/pantry`,
  StaleWhileRevalidate for `/api/meals`
- `theme-color` aligned to `#2563eb` in `client/index.html`

### Security — Clear all open OSV / Security & Quality alerts (2026-07-26)

Resolved the 14 open GitHub code-scanning (osv-scanner) findings on
`package-lock.json`, plus remaining `npm audit` highs:

| Package | Was | Fixed to | Alerts |
|---|---|---|---|
| `undici` (transitive) | 7.25.0 | **7.29.0** (override) | CVE-2026-12151, 9697, 9678, 9679, 6734, 11525, 6733 |
| `tar` (transitive) | ≤7.5.13 | **7.5.22** (override) | CVE-2026-53655 |
| `@cyclonedx/cyclonedx-npm` | 4.2.1 | **6.0.0** | CVE-2026-55849 |
| `launch-editor` (via vite) | vulnerable | **2.14.1** (override) | CVE-2026-53632 |
| `js-yaml` (transitive) | 4.1.1 | **4.3.0** (override) | CVE-2026-53550 |
| `vite` | 6.4.2 | **6.4.3** | CVE-2026-53571 |
| `@opentelemetry/core` (via Sentry) | 1.30.1 | **2.10.0** (override) | CVE-2026-54285 |
| `@babel/core` (transitive) | 7.29.0 | **7.29.7** (override) | CVE-2026-49356 |
| `@sentry/node` (optional) | ^8 | **^10.68.0** | OTEL chain |
| `react-router-dom` | 7.18.1 | replaced by **`react-router@8.3.0`** | RSC CSRF / open-redirect suite |

Client imports migrated from `react-router-dom` → `react-router` (v8
collapsed the DOM package). `npm audit` reports **0 vulnerabilities**.

### Removed — Legacy v1 frontend (Sprint 8, 2026-05-05)

After PR #114-117 unblocked the pilot deploy, Christer identified a class
of subtle bugs caused by v1/v2 coexistence: logout flows could land users
on `/login.html` (legacy v1), cached v1 service workers re-served stale
content, and `/index.html` still served the legacy SPA shell.

V2 has been the pilot frontend since Sprint 7 and remains the post-pilot
target. V1 has no further purpose. This Sprint 8 cleanup deletes it
entirely.

**Deleted from `public/`:**

- `index.html`, `login.html`, `invite.html`, `setup.html` — legacy SPA
  pages and entry points (4 files)
- `manifest.json`, `icon-192.png` — legacy PWA manifest + icon
- `js/*` — 18 legacy JavaScript modules (auth.js, chat.js, chores.js,
  core.js, family-ui.js, feedback.js, init.js, meals.js, notifications.js,
  pantry.js, recipe-import.js, settings.js, setup.js, shopping.js,
  tabs.js, theme.js, today.js, voice.js)
- `css/*` — 4 legacy stylesheets (base.css, components-extended.css,
  glass.css, settings.css)

**Kept in `public/`:**

- `privacy.html`, `privacy-en.html`, `terms.html` — legal pages
- `sw.js` — replaced with tombstone (see Changed)
- `v2/` — Vite build-output (gitignored)

**Deleted tests (10 total):**

- `tests/frontend-auth.test.js` (DEL 6.1-frozen, DEL 6.5 explicitly
  approved by Christer 2026-05-05)
- `tests/phase14-sw-multitenant.test.js` (DEL 6.1-frozen, approved)
- `tests/family-ui-assets.test.js`
- `tests/m3-e2e-smoke.test.js`
- `tests/m3-a11y.test.js`
- `tests/m-week4-a11y-extended.test.js`
- `tests/m-week4-frontend-features.test.js`
- `tests/m5-frontend-pwa.test.js`
- `tests/m-week7-portability.test.js`
- `tests/phase22-bootstrap.test.js` (bootstrap-flow is v1-frontend-only;
  bootstrap.js handler code remains, see code-debt Entry 14)

### Changed — Server now exclusively serves v2 frontend (Sprint 8)

- `server/http/server.js`: removed `tryServeSpaFallback()` (was the v1
  SPA-fallback). The catch-all GET now uses an allowlist-based
  `tryServePublicFile()` for the four legitimate public files
  (privacy.html, privacy-en.html, terms.html, sw.js) and `tryServeV2App()`
  for /v2 + /v2/*. Anything else 404s.
- `server/auth/middleware.js`: `PUBLIC_PATHS` trimmed. Removed
  `/login.html`, `/invite.html`, `/setup.html`. Added `/sw.js` (tombstone
  must be reachable so cached v1 service workers can fetch it).
- `public/sw.js`: replaced with a **tombstone service worker**. Browsers
  that visited the v1 frontend earlier still have the v1 SW installed
  and would keep serving cached content even after the source files
  were deleted. The tombstone:
  1. On `install`: calls `skipWaiting()` to take over immediately
  2. On `activate`: clears all caches the v1 SW had, calls
     `self.registration.unregister()`, then forces every controlled
     client to reload (which then runs without any SW)
  3. Pass-through `fetch` handler as safety net while activating

### Fixed — Logout no longer redirects to legacy /login.html

The v2 app's `LogoutButton.tsx` always redirected to `/v2/login`
correctly, but if the browser had v1's cached service worker, a stale
v1 codepath could trigger `window.location.replace('/login.html')` from
v1's auth.js / family-ui.js. Deleting v1's source files + the SW
tombstone removes both possibilities.

**DEL 6.1 + 6.5 approval:** Christer explicitly approved on 2026-05-05:
- `server/http/server.js` (remove v1-fallback)
- `server/auth/middleware.js` (PUBLIC_PATHS update)
- Deletion of two frozen tests (DEL 6.5: test objects no longer exist)

**Operator action after merge:**

1. CI builds new `:main` + `:sha-XXX` images (3-4 min)
2. Portainer: pull + recreate
3. Verify in browser:
   - `http://<deploy>:7777/` → 302 → `/v2/`
   - `http://<deploy>:7777/v2/` → 200 (v2 React app)
   - `http://<deploy>:7777/login.html` → 404 (deleted)
   - `http://<deploy>:7777/index.html` → 404 (deleted)
   - `http://<deploy>:7777/sw.js` → 200 (tombstone)
   - DevTools → Application → Service Workers: previous v1 SW unregisters
     itself on the next visit, no caches remain
   - Logout → redirected to `/v2/` (not `/login.html`)

Tracking:
[`docs/analyses/2026-05-05-sprint-8-v1-frontend-cleanup.md`](docs/analyses/2026-05-05-sprint-8-v1-frontend-cleanup.md).

### Fixed — GET / leaks legacy v1 OR returns 401 (2026-05-04, CRITICAL)

**Symptom:** After PR #115 + #116 landed, the bare root URL exhibited
two different but related failures depending on browser auth state:

- **Edge (with stale session-cookie):** `GET /` → 200 OK serving the
  legacy v1 SPA (Chat / Ukesmeny / Handletur / Husarbeid /
  Kontrollrommet). Pilot users landed on the wrong frontend.
- **Chrome (no cookies):** `GET /` → 401 "Authentication required"
  with no recovery path.

V2 has been the pilot frontend since Sprint 7, but the request flow
allowed authenticated cookies to fall through to the legacy SPA-
fallback handler and forced anonymous visitors into a 401 dead-end.

**Root cause:** `server/http/server.js` had no early intercept for
`GET /`. The request flowed all the way through pilot-gate (skipped
when a stale cookie was present), `isPublicPath()` (`/` not public),
the auth chain (Edge passed via session cookie; Chrome failed with
401 because AUTH_TOKEN was set), and finally `tryServeSpaFallback()`
which served `public/index.html` (legacy v1).

**Fix:** Added a 15-line early-return at the top of the request
handler in `server/http/server.js`. If `pathname === '/'` and
`req.method === 'GET'`, the server emits a `302 Location: /v2/` and
returns immediately — before rate-limit, before auth, before any
cookie processing. Cookie-agnostic, side-effect-free.

The legacy v1 frontend stays in the image and is reachable through
explicit paths (`/index.html`, `/js/*`, `/css/*`, `/login.html`,
etc.) for backwards compatibility and operator diagnostics. Only
the bare root is intercepted.

This is the THIRD root-redirect-class bug found on the first pilot
deploy:
- PR #114 fixed pilot-gate auth-middleware lockout
- PR #115 fixed missing v2 bundle in Docker image
- PR #116 fixed cookies dropped by browser on HTTP
- This PR fixes the bare-root entry point that all three were
  supposed to enable

**Tested:**

New regression suite `tests/root-redirect.test.js` (15 tests) covers
the full matrix from Christer's BUG 2 spec:

| Path | Method | Cookie | Expected |
|---|---|---|---|
| `/` | GET | (none) | 302 → /v2/ |
| `/` | GET | session | 302 → /v2/ |
| `/` | GET | pilot | 302 → /v2/ |
| `/` | GET | Bearer | 302 → /v2/ |
| `/v2/` | GET | (any) | unchanged |
| `/api/*` | GET | (any) | unchanged |
| `/health` | GET | (any) | 200 |
| `/index.html` | GET | (any) | unchanged (legacy reachable) |
| `/` | POST/PUT/DELETE | (any) | unchanged (router 404) |

Existing tests (1419 → 1436): 4 tests updated to substitute `GET /`
with `GET /index.html` (preserving INTENT, not assertions). The
DEL 6.1-frozen `tests/frontend-auth.test.js` is among them — Christer
explicitly approved the URL substitution in the BUG 2 fix instruction
("Alle må passere"). Substitution does not alter the auth-gate
test's purpose; it just keeps it exercising the legacy v1 entry-point
under its new explicit URL.

**Operator action after merge:**

1. CI builds new `:main` + `:sha-XXX` images on GHCR
2. In Portainer: pull + recreate container
3. Verify in browser: visiting `http://<deploy>:7777/` redirects to
   `/v2/` regardless of cookie state
4. Verify legacy v1 still reachable at `http://<deploy>:7777/index.html`
   when needed for diagnostics

**Post-pilot:** Sprint 8 should evaluate full v1 cleanup
(`public/*.html`, `public/js/*`, `public/css/*`). Tracked as Entry 13
in `docs/workflow/post-pilot-code-debt-cleanup.md`.

Tracking:
[`docs/analyses/2026-05-04-root-redirect-to-v2.md`](docs/analyses/2026-05-04-root-redirect-to-v2.md).

### Fixed — Cookies dropped by browser on HTTP deploys (2026-05-04, CRITICAL)

**Symptom:** After PR #114 + #115 landed, Christer redeployed to RPi5
on plain-HTTP LAN (`http://<rpi-lan-ip>:7777`). The
`PilotPasswordGate` rendered, the password was accepted (`POST
/api/auth/pilot-password` → 200), but the very next request hit the
pilot-gate again with **403 "Pilot password required."** Browser
inspection (`Application → Cookies`) showed `fa_pilot` was not in
the cookie jar at all.

**Root cause:** Three cookies (`fa_pilot`, `fa_session`, and
`fa_oauth_state`) were set with `secure: config.NODE_ENV ===
'production'` in `server/auth/routes.js` and `server/auth/sessions.js`.
For the session-cookie the formulation was even worse —
`secure: isSecureRequest(req) || config.NODE_ENV === 'production'` —
the `||` short-circuit made the perfectly-good `isSecureRequest()`
helper completely irrelevant in any prod deploy.

Browsers silently drop cookies whose `Secure` attribute is set when
the connection is plain HTTP. Christer's pilot-LAN deploy ran
`NODE_ENV=production` over HTTP, so every cookie was emitted with
`Secure` and every browser dropped them. The pilot-gate, the magic-
link session, and the future Google-OAuth flow were all locked out
by the same antipattern.

This is the THIRD bug found on the first pilot deploy. PR #114 fixed
the auth-middleware lockout. PR #115 fixed the missing v2 bundle.
This PR fixes the cookie that the lockout-fix and bundle-fix were
supposed to enable.

**Fix:** Every cookie set by the auth layer now derives the `Secure`
flag from `isSecureRequest(req)` exclusively — the existing helper
that checks (in order):

1. `process.env.HTTPS_TERMINATED === 'true'` (operator opt-in for
   reverse-proxy TLS terminations like Cloudflare Tunnel)
2. `req.headers['x-forwarded-proto'] === 'https'` (set by most
   TLS-terminating proxies — Cloudflare Tunnel sets this by default)
3. `req.socket.encrypted === true` (direct HTTPS without proxy)

Files touched:

- `server/auth/sessions.js` — drop the `|| config.NODE_ENV ===
  'production'` short-circuit from `setSessionCookie` and
  `clearSessionCookie`
- `server/auth/routes.js` — import `isSecureRequest`, use it for
  both the OAuth state cookie and the pilot cookie
  (`setPilotCookie` gains a `req` parameter)

**Tested:**

New regression suite `tests/cookie-secure-flag.test.js` (14 tests)
walks the full matrix:

| `HTTPS_TERMINATED` | `X-Forwarded-Proto` | `socket.encrypted` | Secure |
|---|---|---|---|
| `true` | (any) | (any) | yes |
| (unset) | `https` | (any) | yes |
| (unset) | (other/unset) | `true` | yes |
| (unset) | (other/unset) | `false` | **no** ← LAN pilot |

All four cookie set-paths (session set, session clear, pilot, OAuth-
state) are covered. Existing tests (1407 → 1419) still pass.

**DEL 6.1b approval:** Christer explicitly approved on 2026-05-04
after diagnosis. Endring i `server/auth/sessions.js` og
`server/auth/routes.js`.

**Operator action after merge:**

1. CI builds new `:main` + `:sha-XXX` images on GHCR
2. In Portainer: pull + recreate container as usual
3. Verify in browser:
   - `Application → Cookies → http://<deploy>:7777`
   - `fa_pilot` should appear after submitting the pilot password
   - `fa_session` should appear after clicking a magic-link
4. For Cloudflare Tunnel deploy: ensure `HTTPS_TERMINATED=true` is
   set in Portainer (already in `docs/runbooks/deploy-portainer.md`)

Tracking:
[`docs/analyses/2026-05-04-cookie-secure-flag-fix.md`](docs/analyses/2026-05-04-cookie-secure-flag-fix.md).

### Fixed — V2 frontend bundle not built in Docker image (2026-05-04, CRITICAL)

**Symptom:** After PR #114 fixed the pilot-gate lockout in
`server/auth/middleware.js`, a deploy to RPi5 still showed the
legacy v1 frontend (Chat / Ukesmeny / Handletur / Husarbeid /
Kontrollrommet) when visitors hit `/v2/`. The expected
`PilotPasswordGate` from the v2 React app never rendered.

Verification on the running RPi5 container:

```
$ docker exec familieassistenten ls -la /app/public/v2/
ls: cannot access '/app/public/v2/': No such file or directory
```

**Root cause:** Three things conspired to ship images with no v2
bundle:

1. `public/v2/` is gitignored (`.gitignore:67`) — comment says
   *"CI rebuilds it before serving"*.
2. `Dockerfile` does NOT run `npm run build:client`. It copies
   `public/` (without v2/, since v2 is gitignored and absent from
   git checkout) and never invokes Vite.
3. `.github/workflows/docker.yml` does NOT build the frontend
   either — it expected the Dockerfile to handle it.

The result was an image where `/app/public/v2/` did not exist.
`server/http/server.js` `tryServeV2App()` checks `fs.existsSync`
and returns false when the directory is missing, falling through
to `tryServeSpaFallback()` which serves the legacy v1
`public/index.html` instead. The fallback was designed for the
pre-v2 era and is correct in principle — but it silently masked
the missing-bundle bug.

This is the SECOND of two bugs found on the first pilot deploy.
The first (PR #114, pilot-gate auth-middleware lockout) was
fixed correctly but the fix had no effect because the bundle
was never reachable in the first place.

**Fix:** Added a new `frontend-builder` stage to `Dockerfile`
that runs `npm run build:client` and produces
`/build/public/v2/`. The existing backend `builder` stage now
copies the bundle in via `COPY --from=frontend-builder
/build/public/v2 ./public/v2`. Stage 2 (runtime) is unchanged —
it already copies `public/` from the backend builder, which now
includes the v2 bundle.

The new stage uses full `npm ci` (not `--omit=dev`) because
Vite, `@vitejs/plugin-react`, `tailwindcss`, etc. live in
`devDependencies`. None of those packages reach the runtime
image — only the built bundle does.

`.github/workflows/docker.yml` triggers updated to include
`client/**` so frontend-only changes correctly trigger an image
rebuild. A new verification step now builds the amd64 image to
the local Docker daemon and `ls`-checks `/app/public/v2/` is
populated, failing the build if the bundle is missing. Output
appears in the workflow Step Summary so operators can confirm
visually before deploying.

**Build-time impact:**

- Frontend stage adds ~60-90 sec on CI (Vite build with QEMU
  arm64 emulation). Local amd64 build is ~5 sec.
- Image size +~1.5-2 MB (bundle + sourcemaps + fonts).
- Layer cache: separate stage means frontend-only changes
  don't rebuild backend deps and vice versa. Net build time
  for typical PRs unchanged.

**DEL 3 Steg 3b approval:** Christer explicitly approved the
Dockerfile change on 2026-05-04 after diagnosis was confirmed
on the production RPi5 container.

**Operator action after merge:**

1. CI builds new `:main` + `:sha-XXX` images on GHCR
2. Pull in Portainer: `docker compose pull` then `up -d
   --force-recreate familieassistenten`
3. Verify: `docker exec familieassistenten ls /app/public/v2/`
   should now show `index.html` and `assets/`
4. Visit `/v2/` — `PilotPasswordGate` should render

Tracking:
[`docs/analyses/2026-05-04-v2-bundle-not-in-image.md`](docs/analyses/2026-05-04-v2-bundle-not-in-image.md).

### Fixed — Pilot-gate lockout regression (2026-05-04, CRITICAL)

**Symptom:** First production-style deploy to RPi5 (with `AUTH_TOKEN`,
`SESSION_SECRET`, `PILOT_MODE=true`, `PILOT_PASSWORD` set in Portainer)
locked every visitor out of the app:

```
GET /            → 302 → /v2/    (pilot-gate redirect)
GET /v2/         → 401            (authenticate: AUTH_TOKEN set, no session)
GET /login.html  → 302 → /v2/    → 401 → loop
```

Container itself was healthy (healthcheck green, all 28 migrations
applied), but no path led to the pilot-password form.

**Root cause:** `server/auth/middleware.js` had `/v2/` and its assets
in `PILOT_GATE_BYPASS_PATHS` (so pilot-gate let them through) but NOT
in `PUBLIC_PATHS` (so `authenticate()` rejected them when `AUTH_TOKEN`
was configured and there was no session). Same gap for the pilot-gate
bootstrap endpoints `/api/pilot/status` and `/api/auth/pilot-password`.

The bug never surfaced in tests because the test helper does not set
`AUTH_TOKEN`, so the middleware fell through to the legacy
"unauthenticated dev fallback" path that attaches `LOCAL_USER`.

**Fix:** `isPublicPath()` now returns `true` for:

- `/v2`, `/v2/`, `/v2/index.html` — React shell entry points
- `/v2/assets/*` — built bundle, CSS, fonts
- `/api/pilot/status` — frontend `PilotGuard` fetches this on mount
- `/api/auth/pilot-password` — anonymous visitors must reach this to
  submit the password

Frontend `PilotGuard` (Sprint 7) handles auth state once the bundle
loads — exactly as designed. Other `/api/*` paths still go through
the full auth chain unchanged. Pilot-gate continues to enforce
pre-auth blocking on `/api/*` for the rest of the surface.

**Tested:**

- New regression suite (`tests/pilot-gate-lockout-fix.test.js`,
  20 tests) reproduces the production env (with `AUTH_TOKEN` set)
  and verifies all anonymous flows: bundle loads, status fetches,
  password submission, post-auth chain resumes, static legal pages
  unchanged.
- All existing pilot-password (PR #106) and admin-bootstrap (PR #107)
  tests still pass.
- Manual end-to-end verification with production-like env-vars:
  pilot-gate → magic-link request → magic-link click → session +
  redirect to onboarding all work.

**DEL 6.1b:** Christer explicitly approved the `server/auth/middleware.js`
edit. Change is additive (5 new conditional returns in `isPublicPath()`),
no behavioural changes to existing code paths, no impact on
multi-tenant isolation (CLAUDE.md DEL 14 — no new tables, endpoints,
seeds, or onboarding-flow changes).

**Operator action after merge:** Pull `:main` image in Portainer +
restart stack. Pilot-flow now reaches the password form.

### Shopping list — translate categories and units to English (2026-05-03)

**Pilot polish.** After the pack-display work landed, English-locale users
still saw Norwegian category labels ("Kjøtt & fisk") and Norwegian unit
abbreviations ("stk", "ss", "ts", "fedd") on the shopping list. The
backend stores categories as Norwegian strings for seed/recipe-derived
rows, and the pack-display formatters returned raw unit strings without
i18n. Both surfaces are now localised.

**Strategy** (hybrid, per Christer's spec):
- UI text, categories, units → translate
- Product names, meal titles → stay Norwegian (concrete items the
  English-speaking user still buys in Norway)

**Changed**

- `CategoryGroup.tsx`: extends `KNOWN_CATEGORY_KEYS` with `bakery`,
  `children`, `personal_care`, `kitchen`, `dry_goods` and adds a
  `NORWEGIAN_CATEGORY_TO_KEY` map ("Kjøtt & fisk" → `meat`,
  "Tørrvarer & annet" → `dry_goods`, etc.) so the backend's Norwegian
  seed-data category strings translate cleanly. Truly unknown
  categories still fall through verbatim as a defensive escape hatch.
- `packDisplay.ts` `formatQtyWithUnit` now accepts an optional
  `unitFormatter` callback so the helper stays free of React/i18n
  imports while letting the component layer translate units. Default
  behavior (no formatter) is unchanged.
- `ShoppingItemRow.tsx`: builds a `unitFormatter` from `t()`,
  threads it through both the pack-display line and the "Du trenger"
  sub-line. Uses `t('shopping:units.<unit>', { defaultValue: unit })`
  so universal units (g, kg, ml, l) pass through unchanged on both
  languages while Norwegian-specific units (stk, ss, ts, fedd, pk)
  flip to their English counterparts.

**Added**

- New i18n keys for both languages:
  - `shopping.categories.bakery`, `.children`, `.personal_care`,
    `.kitchen`, `.dry_goods`
  - `shopping.units.{stk,ss,ts,fedd,pk,boks,pose,klyper,g,kg,ml,cl,dl,l}`
  - English: pcs / tbsp / tsp / clove / pkg / can / bag / pinch
  - Norwegian: pass-through for native units; universal units identical
- 4 new CategoryGroup tests (Norwegian-string mapping, English
  translation, defensive passthrough) and 5 new ShoppingItemRow
  tests (unit translation across "stk", "ss", "ts", "fedd", and the
  universal g/kg pass-through case).

### Shopping list pack-aware display (pilot pack UI, 2026-05-03)

**Pilot polish.** The shopping row used to render only the recipe-aggregated
quantity ("Kyllingfilet 220 g · 89 kr"), which made it hard to translate
into a real-world shopping action ("how many do I grab from the shelf?").
Backend already populates `pack_size`, `pack_unit`, `pack_count`, and
`est_price` on every meal_ingredient row — the row component just wasn't
using them.

This PR turns the row into a pack-aware view without any backend or
data-model change. The full Kassal-API integration (live prices, SKU
catalog) remains deferred to post-pilot — see
`docs/workflow/post-pilot-roadmap.md`.

**Added**

- `client/src/app/shopping/packDisplay.ts`: pure helpers
  (`formatNumberForUnit`, `normaliseQtyForDisplay`, `formatQtyWithUnit`,
  `hasUsablePackInfo`, `shouldShowYouNeedLine`) with floating-point
  rounding, unit promotion (≥1000 g → kg), and edge-case predicates.
  26 unit tests.
- New i18n keys for both languages: `shopping.item.packCount` (plural),
  `shopping.item.packCountUnit` (collapses "1 pakke (1 stk)" → "1 stk"),
  `shopping.item.youNeed`.

**Changed**

- `ShoppingItemRow.tsx`: renders three lines for recipe-driven rows
  with pack data — name / "1 pakke (500 g) · Til Pasta" / "Du trenger
  220 g". Falls back gracefully to legacy "qty unit" when pack data
  is missing (manual / extra rows). Hides the "you need" sub-line
  when the recipe consumes a full pack.
- ShoppingItemRow tests: 9 new pack-display cases covering
  pluralisation, floating-point cleanup, kg-promotion, the
  unit-collapse rule, and per-source-type variants.

### Shopping list smart-merge auto-generation + manual regenerate CTA (2026-05-03)

**Pilot blocker fix.** Christer planned dinners via the picker but the
shopping list never picked up the ingredients. Diagnosis: the
auto-trigger in `routes.js maybeAutogenerateShoppingList` bailed out
when an active list already existed — even when that list was stale
relative to the current meal plan.

**Added**

- `server/services/shopping-list.service.js`: smart-merge mode for
  `generateForWeek`. Preserves any item the user has interacted
  with (rows with `bought_at` set + manual/extra rows) and adds
  fresh meal-ingredient + consumable rows from the current meal
  plan. Dedupes by `(sourceType, productKey/name, unit)` so the
  user never sees a duplicate of something they already bought.
  Idempotent.
- `server/routes.js`: `POST /api/shopping/generate` accepts a new
  `mode` field (`'merge'` default, `'replace'` for the legacy
  wipe behavior). Body schema updated.
- `server/routes.js maybeAutogenerateShoppingList` now uses merge-mode
  on every meal swap. The pre-existing-active-list early-return
  was removed — that gate is the bug we're fixing.
- `client/src/app/components/shopping/RegenerateDialog.tsx`: new
  confirmation dialog for the regenerate CTA.
- `client/src/app/screens/Shopping.tsx`: always-visible
  "Generer fra ukens middager" CTA above the list when an active
  list exists. Opens the new dialog before firing the API call.
  EmptyState's existing CTA stays — a single CTA per state keeps
  the affordance unambiguous.
- `client/src/app/i18n/locales/{no,en}/shopping.json`:
  `actions.regenerate`, `regenerateDialog.{title,description,
  confirm,cancel}`, `regenerate.success*` keys for both languages.
- `docs/DOMAIN_MODEL.md`: BR-003 documents the smart-merge
  preservation contract.
- `docs/workflow/post-pilot-roadmap.md`: two new post-pilot
  features Christer flagged during pilot — product packaging
  awareness and pantry-aware recipe suggestions. Logged here so
  they don't disappear into chat history; not implemented in this
  PR.
- `tests/shopping-smart-merge.test.js`: 9 backend tests covering
  preserved bought rows, preserved manual rows, dedup against
  bought, replace-mode wipe, auto-trigger via PUT /api/meals/swap,
  and the new `mode` field on the generate endpoint.
- `RegenerateDialog.test.tsx` + Shopping screen integration tests
  (5 new) covering CTA visibility states, dialog open/cancel/
  confirm flows, and that confirm fires the API call while
  cancel does not.

### Hotfix — migration 024 startup blocker (2026-05-03)

**Critical:** Backend startup failed for any DB that had pre-existing rows
in `meal_plans` referencing `recipes.id`. Migration 024 rebuilds the
`recipes` table; with `PRAGMA foreign_keys = ON`, SQLite blocks `DROP TABLE
recipes` whenever another table holds an incoming FK reference, even when
the rebuild dance immediately recreates the table with the same IDs.

**Fixed**

- `server/migrations/index.js` now toggles `PRAGMA foreign_keys = OFF`
  around each migration transaction (per SQLite's
  [official ALTER guidance](https://sqlite.org/lang_altertable.html#otheralter))
  and runs `PRAGMA foreign_key_check` inside the transaction before
  committing. Genuine orphan-row data bugs still abort with rollback;
  table rebuilds with intact data succeed. The pragma is restored to ON
  in a `finally` block so a crashed migration cannot leave the DB
  unprotected.
- New regression suite `tests/migration-runner-fk-aware.test.js` covers
  the parent-rebuild-with-incoming-FK case, the orphan-detection path,
  and idempotency.

**Added**

- `scripts/diagnose-orphans.js` — read-only diagnostic that inspects a
  given DB for FK violations, family-id orphans, and per-table row
  counts. Useful for pre-deploy verification on user databases.

**Why this matters**

Before this fix, anyone with `meal_plans` rows in their DB could not
upgrade past migration 023 — backend startup ran migrations
automatically, which threw, which prevented the repair script
(`scripts/repair-orphan-family-seed.js`) from even being able to
connect. After this fix, migrations apply cleanly; the repair script
runs against a healthy schema.

### Sprint 6 finalize — smart-coupling Pantry · Meals · Shopping (2026-05-02)

**Closes the core value-chain for pilot.** Cooking a meal now leads
to a pantry deduction, and pantry running low auto-restocks the
shopping list, all from a single dialog without manual re-typing.

**Added**

- New backend service `server/services/pantry-deduction.service.js`
  with `buildSuggestions(repos, slot)` and `applyDeduction(repos,
  mealId, items)`. Reuses `inventory_log.reason='correction'` and
  tags rows with `notes='meal_deduction:<mealId>'` for audit
  reconstruction (no migration).
- Three new endpoints under `/api/meals/:id`: `mark-eaten` (commits
  cook-status + returns suggestions), `apply-deduction` (mutates
  pantry per item), `unmark-eaten` (cancel undo).
- New Zod body schema `mealApplyDeductionBody` and `getById` /
  `setStatusById` helpers on `mealPlans` repo.
- Frontend `MarkCookedDialog` with per-ingredient editable rows,
  skip toggle, validation; new `usePantryDeduction` hook drives the
  state machine; `MealHero` got a primary "Marker tilberedt" button
  and a "Tilberedt" badge for cooked status.
- `ShoppingItemRow` renders a "Foreslått fra pantry" / "Suggested
  from pantry" mint outline pill when `notes === 'auto:low-stock'`.
- i18n keys `meals.actions.markCooked`, `meals.actions.alreadyCooked`,
  `meals.cookedDialog.*`, `shopping.badge.fromPantry` (no + en).
- New documents: `docs/runbooks/smart-coupling-flow.md` (cross-feature
  reisen) and `docs/DOMAIN_MODEL.md` BR-001 (low-stock trigger) +
  BR-002 (meal-deduction reason reuse).
- Tests: 18 backend integration + 1 full E2E chain test + 17
  client (dialog + hook + Meals wiring). Net +36 over Sprint 6
  pre-finalize.

**Fixed**

- `pantry.service.checkAndTriggerLowStock` was silently no-opping
  since Phase F2: it called `addItem` with a single-object
  argument while the repo expects `(listId, opts)` positional
  args. Auto-add to active shopping list now actually fires when
  inventory drops below 15% of total.
- `getActive(weekYear)` was previously called without the weekYear
  argument and silently returned null. Now resolves the current ISO
  weekYear via `seed.getWeekYear()`.
- `checkAndTriggerLowStock` previously suppressed the auto-add when
  any row matched the productKey, including bought (historic) rows.
  Now only an unbought row blocks the trigger — historic bought
  rows do not.
- Frontend `MealStatus` type now includes `'cooked'` (the actual
  backend enum value); legacy `'eaten'` kept as alias for
  backward-compat.

**Bundle**

- main bundle: 113.21 KB → 115.83 KB gzipped (+2.62 KB), well
  inside the 130 KB target.

### Temporary diagnostics (added and removed within this cycle)

- `GET /api/debug/shopping-state` — **added in PR #54** (2026-04-20),
  **removed in PR #56** (2026-04-20). Short-lived structural snapshot
  endpoint used to gather counts and PII-free samples from the
  production DB under Bearer auth, so we could discriminate between
  hypotheses H1/H2/H3 in analysis PR #53. All three hypotheses were
  falsified by the collected data (70 shopping rows total,
  0 bought_rows; the originally reported test-0.2 bug had already
  been fixed by PR #44 + #46 before diagnosis). Endpoint removed
  ahead of the 7-day deadline now that its purpose is complete.
  **Net API surface change this cycle: none** — the endpoint never
  shipped in a tagged release.

## [1.3.0] — 2026-04-11 (ISO/IEC 25010 forbedringsplan — komplett)

**10-ukers kvalitetsløft fra v1.2.0 → v1.3.0.**

Samlet ISO/IEC 25010-score: **7.33 → ~8.55** (+1.22, +16.6%).
Alle 9 karakteristikker nå over målet 8.0.

- **Tester:** 408 → **732** (+324, +79%)
- **Coverage lines:** ukjent → **84.03%**
- **CI-plattformer:** 0 → **3** (Linux + macOS + Windows)
- **CI workflows:** 0 → **5** (CI, Docker, Performance, Backup-Restore, Release)
- **Runtime deps:** 3 → 3 (uendret — minimal footprint bevart)
- **Cross-platform bugs fanget:** 3 (alle rettet, CI-verifisert)

Se `docs/RELEASE_V1_3_0.md` for full uke-for-uke oppsummering og
den formelle re-audit-rapporten (`Familieassistenten_ISO25010_v2_re_audit.pdf`).

**Commit-historikk v1.3.0:**
- uke 1+2: CI/CD + supply chain + audit-log (`8f0db2e`)
- uke 3: Frontend-modularisering (`8edcae4`)
- uke 4: UX + a11y + BRUKERGUIDE (`187095d`)
- uke 5: Ytelse + SLO (`cc32366`, `d529e08`)
- uke 6: Observabilitet + chaos (`f618fca`)
- uke 7: Portabilitet (`a81e9b3`, `860d927`, `46685eb`)
- uke 8: Type-sikkerhet (`3770aae`, `6995132`)
- uke 9: Safety + allergi-garantier (`4d65871`)

### Uke 9 · Domene-safety + allergi-garantier (2026-04-11)

Niende uke av 10-ukers planen. **Kritisk safety-uke** — siste gjenstående
karakteristikk som må løftes over 8.0. Målet er å heve Safety fra 7.0 til
~8.0+ gjennom deterministisk allergi-post-filter, UI-advarsler, formell
risk-register og safety-case-dokument.

#### Added

- **`server/services/allergy-filter.service.js`** (~330 linjer, SAF-1):
  - Deterministisk allergi-post-filter som **ikke er avhengig av LLM**
  - `ALLERGY_TRIGGERS` — kuratert tabell av norske synonymer for 12
    allergi-kategorier (nøtter, peanøtter, mandler, hasselnøtter,
    laktose, melk, gluten, hvete, egg, skalldyr, fisk, soya, sesam,
    sennep, selleri, lupin, sulfitter)
  - `checkRecipe(recipe, profile)` → `{ safeForProfile, blockedIngredients, checkedAgainst }`
  - `checkRecipes(recipes, profile)` — batch-operasjon
  - `annotateRecipe(recipe, profile)` — kopi med safety-felter lagt til
  - `buildTriggerMap()` — utvider allergier til synonym-triggere med
    fuzzy fallback for ukjente strenger
  - Case-insensitiv substring-match (bevisst strengt — false positives
    akseptable, false negatives ikke)
  - Full JSDoc + `// @ts-check` i topp (opt-innet fra uke 8)
- **SAF-2: Automatisk annotering i recipe-routes** (`server/routes.js`):
  - `GET /api/recipes` — hver oppskrift annoteres med `safeForProfile`
    og `blockedIngredients`
  - `GET /api/recipes/:id` — samme
  - `POST /api/recipes/import` — sjekkes FØR respons, advarsel i body
    når LLM-generert oppskrift har allergi-treff
- **`POST /api/profile/check-recipe`** — nytt endepunkt som tar en
  oppskrift og returnerer deterministisk sjekk. Støtter overstyring av
  profil via `body.profile` for ad-hoc-tester. Dokumentert i openapi.yaml
  (oppdateres i egen PR).
- **SAF-4: UI-advarsler**:
  - Rødt advarsels-kort med `role="alert"` på oppskriftskort i meal-view
    når `safeForProfile === false`
  - Viser både blokkerte ingredienser og hvilke allergier som ble truffet
  - Recipe-import bruker `showConfirm`-dialog i stedet for toast når
    LLM-generert oppskrift har allergi-treff
  - CSS `.safety-warning` i `components-extended.css` (+43 linjer) med
    dark-theme-støtte og `role="alert"`
- **`tests/m-week9-safety.test.js`** — **180 nye tester**:
  - **SAF-5a unit** (25 tester): tom profil, null input, alle 12 kategorier,
    fuzzy matching, case-insensitivity, `ingredient` vs `name`-keys
  - **SAF-5b regresjon** (~148 tester): systematisk loop over hele
    `ALLERGY_TRIGGERS` som verifiserer at HVER trigger fanges
  - **SAF-5c API** (4 tester): `POST /api/profile/check-recipe` med
    realistisk profil + overstyring + 400-validering
  - **SAF-5d integration** (3 tester): `GET /api/recipes` + `GET /api/recipes/:id`
    annoterer med safety-felter
- **`docs/RISK_REGISTER.md`** (SAF-3) — FMEA-light med 12 risks:
  - R1-R12 tabell med Severity × Likelihood × Detectability = RPN
  - R1 (LLM allergen): RPN redusert fra **30 → 12** med uke 9 mitigasjon
  - Hver risk dokumenterer svakhet, mitigasjon, residual risk
  - Referanser til relevante RUNBOOK-seksjoner og tester
- **`docs/SAFETY_CASE.md`** (SAF-7) — formell safety-erklæring:
  - Scope og forutsetninger (hva Familieassistenten ER og IKKE ER)
  - Safety-relevante funksjoner (allergi, utløpsdato, OCR)
  - **§3 detaljert allergi-filter safety-case** — to-lags forsvar
    (LLM best-effort + deterministisk post-filter), bevis på effektivitet,
    kjente begrensninger, brukerens ansvar
  - §4 andre safety-mitigasjoner (data-integritet, tilgangskontroll,
    destructive ops, recovery)
  - §5 hendelseshåndtering (prosedyre ved safety-incident)
  - §7 eksplisitt deklarasjon av bruksbetingelser

#### Changed

- `public/js/meals.js` — safety-advarsel rendret i meal-card når
  `safeForProfile === false`
- `public/js/recipe-import.js` — bruker `showConfirm` i stedet for
  `alert`/`showToast` for å blokkere "stille success" ved allergi-treff
- `public/css/components-extended.css` — `.safety-warning` styling

#### SAF-6: Docker non-root verifisert

Docker-image bruker allerede `USER nonroot:nonroot` (UID 65532) fra
uke 7. Ingen endring nødvendig.

#### Kvalitetsmål nådd

| Metrikk | Uke 8 | Uke 9 | Terskel |
|---|---|---|---|
| Tester | 552 | **732** (+180) | 0 rødt |
| ESLint errors | 0 | 0 | 0 |
| Prettier | 0 | 0 | 0 |
| Typecheck errors | 0 | 0 | 0 |
| Coverage lines | 83.72% | **84.03%** (+0.31) | ≥ 80% |
| Coverage branches | 71.49% | **71.55%** (+0.06) | ≥ 68% |
| Coverage functions | 76.95% | **77.41%** (+0.46) | ≥ 72% |
| npm audit (prod) | 0 | 0 | 0 HIGH+ |
| Allergi-triggere | 0 | **~80** | — |

#### Forventet ISO-effekt

- **Safety**: 7.0 → ~8.0 (+1.0) — siste gjenstående gap lukket
  - *Driftsrisiko*: deterministisk allergi-filter er synlig + testet
  - *Feil-håndtering*: graceful fallback når profil mangler
  - *Risiko-kontroll*: formell FMEA-light + SAFETY_CASE.md
- **Funksjonell egnethet**: 8.5 → 8.7 (+0.2) — ny safety-funksjon

Total score etter uke 9: **~8.55** (+0.10 fra uke 8).

**Alle 9 ISO-karakteristikker er nå på ≥ 8.0.** Målet er nådd.
Uke 10 er review + release + ekstern validering.

---

### Uke 8 · Type-sikkerhet + refactor-gate (2026-04-11)

Åttende uke av 10-ukers planen. Mål: innføre type-sikkerhet uten å
konvertere til TypeScript, via `// @ts-check` + JSDoc-typer + tsc som
CI-gate. Gir refactor-forsvar uten build-steg.

#### Added

- **`tsconfig.json`** med opt-in strategi:
  - `allowJs: true`, `checkJs: false` (default)
  - `noEmit: true` (kun typecheck, ingen output)
  - `strict: false` + `noImplicitAny: false` — pragmatisk baseline
  - `moduleResolution: node10` + `ignoreDeprecations: 6.0` (TS 6.0-kompat)
  - `include: server/**/*.js` + `scripts/*.js`
  - `exclude: tests, public, data, ...`
- **`types/openapi.d.ts`** (1177 linjer) — auto-generert via
  `openapi-typescript` fra `openapi.yaml`. Inkluderer `paths`, `components`,
  og alle request/response-typer. `npm run openapi:types` regenererer.
- **`// @ts-check` på 10 stabile server-filer** (TS-2):
  - `server/services/slugify.js` — full JSDoc (`@param`, `@returns`)
  - `server/services/units.js` — `@typedef`, `@param`, `@returns` + `@type`
  - `server/services/seed.service.js`
  - `server/services/recipe-similarity.service.js`
  - `server/http/errors.js` — `HttpErrorOptions` + `ProblemDetails` typedefs
  - `server/http/validate.js` — `ZodLikeSchema` + `RequestCtx` typedefs
  - `server/http/metrics.js`
  - `server/http/cache.js`
  - `server/logger.js`
  - `server/state-snapshot.js`
- **`npm run typecheck`** — `tsc --noEmit` som ny CI-gate (TS-4):
  - Kjøres kun på Ubuntu + Node 20 (sparer CI-minutter,
    typecheck trenger ikke cross-platform)
  - 0 errors på dagens kodebase
- **`npm run openapi:types`** — regenerer `types/openapi.d.ts`
- **`docs/TYPE_COVERAGE.md`** — full strategi-dokumentasjon:
  - Filosofi: opt-in i stedet for global `checkJs: true`
  - Begrunnelse: unngår 65+ false positives fra legacy-kode
  - Dagens dekning (10 filer tabellert)
  - Hvordan opt-inne en ny fil (4-stegs guide)
  - Rules (ingen bare `@ts-ignore`, foretrekk `unknown`)
  - Plan for gradvis ekspansjon (uke 9: allergi-post-filter, uke 10:
    pre-release audit til 20 filer, senere Zod→TS infer for `schemas.js`)
- **`tests/m-week8-typecheck.test.js`** — **24 nye tester**:
  - TS-1: tsconfig.json gyldig + opt-in config (4 tester)
  - TS-2: 10 filer har `// @ts-check` + global count ≥10 (11 tester)
  - TS-3: `types/openapi.d.ts` eksisterer + har `paths` + `/api/audit`
    + `npm run openapi:types` script (3 tester)
  - TS-4: `typecheck` script + faktisk `tsc --noEmit` passerer (2 tester)
  - **TS-5: Refactor-proof-test** — skriver en midlertidig fil med
    `// @ts-check` + eksplisitt type-feil, kjører tsc, verifiserer
    at den fanger feilen + peker til filen, og rydder opp
  - TS-6: `docs/TYPE_COVERAGE.md` innhold (3 tester)

#### devDeps added

- `typescript@^6.0.2` — tsc som type-checker (ingen emit)
- `openapi-typescript@^7.13.0` — OpenAPI → .d.ts generator
- `@types/node@^20.19.39` — Node.js typings

#### Changed

- `.github/workflows/ci.yml` — `Typecheck (tsc --noEmit)`-step lagt til
  etter Format-check, gated på Linux Node 20
- `package.json`: 2 nye scripts (`typecheck`, `openapi:types`)

#### Kvalitetsmål nådd

| Metrikk | Uke 7 | Uke 8 | Terskel |
|---|---|---|---|
| Tester | 528 | **552** (+24) | 0 rødt |
| ESLint errors | 0 | 0 | 0 |
| Prettier | 0 | 0 | 0 |
| **Typecheck errors** | — | **0** | 0 |
| Type-sjekkede filer | 0 | **10** | ≥10 |
| Coverage lines | 83.62% | **83.72%** (+0.10) | ≥ 80% |
| Coverage branches | 71.45% | 71.49% | ≥ 68% |
| Coverage functions | 76.95% | 76.95% | ≥ 72% |
| npm audit (prod) | 0 | 0 | 0 HIGH+ |

#### Bevist refactor-effektivitet

Uke 8 er den første uken som **beviser gaten faktisk virker** i stedet
for bare å kjøre den til grønt. `TS-5 Refactor-verifisering`-testen:

1. Skriver en midlertidig `server/__typecheck_proof__.js` med eksplisitt
   type-feil (`@returns number` men `return name.toUpperCase()`)
2. Kjører `tsc --noEmit`
3. Verifiserer exit-kode ≠ 0
4. Verifiserer at feilmeldingen peker til bevis-filen
5. Rydder opp

Dette fanger regresjon i tsconfig.json som ville maskere type-feil
(f.eks. hvis noen utilsiktet satte `strict: false` uten andre guards).

#### Forventet ISO-effekt

- **Vedlikeholdbarhet**: 8.1 → ~8.3 (+0.2) — refactor-gate forhindrer
  type-regresjoner på de 10 viktigste filene. JSDoc-typer dokumenterer
  public exports maskinleselig.
- **Funksjonell egnethet**: 8.5 → 8.5 — uendret

Total score etter uke 8: **~8.45** (+0.05 fra uke 7).

**Fortsatt 8 av 9 karakteristikker på ≥ 8.0.** Kun Safety (7.0) gjenstår,
adresseres i uke 9.

---

### Uke 7 · Portabilitet — container + cross-platform (2026-04-11)

Syvende uke av 10-ukers planen. Mål: heve Portabilitet fra 7.0 mot 8.0
gjennom multiarch Docker-image, docker-compose-deploy, cross-platform
CI-matriks, og dokumentert installasjon for Linux/macOS/Windows/RPi5.

#### Added

- **`Dockerfile`** (multi-stage, PORT-1 + PORT-7):
  - Stage 1: `node:20-bookworm-slim` builder med python3 + build-essential
    for å kompilere better-sqlite3 native modul
  - Stage 2: `gcr.io/distroless/nodejs20-debian12` runtime — ingen shell,
    ingen apt, minimal attack surface, UID 65532 (nonroot)
  - `VOLUME ["/app/data"]` for SQLite-DB og backups
  - OCI image labels (title, description, authors, licenses, source)
  - **HEALTHCHECK** via `node -e fetch('/health')` (distroless har ikke
    wget/curl). Interval 30s, timeout 5s, retries 3, start-period 30s
- **`.dockerignore`** — holder build-context minimal (node_modules, .git,
  tests, data, backups, docs, .env utelatt)
- **`docker-compose.yml`** (PORT-2):
  - `app` service med ghcr.io-image, 127.0.0.1:3000-binding, data-volum,
    memory limit 512M (matcher MEMORY_BUDGET_MB), cpu limit 1.5
  - `caddy` service med depends_on service_healthy
  - `AUTH_TOKEN:?` — feiler compose up hvis env mangler
  - `host.docker.internal:host-gateway` for å nå Ollama på host (Linux)
- **`.github/workflows/docker.yml`** (PORT-3):
  - Bygger multiarch (amd64 + arm64) via buildx + QEMU
  - Publiserer til `ghcr.io/christerfrestad/familyassistant` med tags:
    - `main` + `sha-xxxx` ved push til main
    - `1.3.0` + `1.3` + `latest` ved semver-tagger
  - GHA cache for raske bygg
  - `provenance: mode=max` + `sbom: true` (SLSA Level 3 via BuildKit)
  - PR-trigger bygger uten push (validerings-test)
- **PORT-4: CI OS-matriks** (`.github/workflows/ci.yml`):
  - `ubuntu-latest` + Node 20 + 22 (kanonisk, kjør begge)
  - `macos-latest` + Node 20 (fanger darwin-path-bugs)
  - `windows-latest` + Node 20 (fanger win32-path + CRLF-bugs)
  - Windows konfigurerer `git core.autocrlf=false` før checkout for
    å unngå Prettier-mismatches på LF-kode
  - `fail-fast: false` slik at alle kombinasjoner rapporteres
- **`package.json` portability-metadata** (PORT-5):
  - `engines.node: ">=20.0.0 <23"` (øvre grense siden Node 23+ ikke testet)
  - `engines.npm: ">=10.0.0"`
  - `os: ["linux", "darwin", "win32"]`
  - `cpu: ["x64", "arm64"]`
- **`install.sh --docker`** (PORT-6):
  - Nye args: `--docker`, `--systemd` (default), `-h/--help`
  - `install_docker()` installerer Docker Engine via `get.docker.com`
  - `docker_compose_up()` + `verify_docker()` helpers
  - Forgrenet hovedflyt: docker-mode bruker compose, systemd-mode bruker
    npm ci + systemd-unit
- **`DEPLOY.md §14 Docker-deployment`** (140+ linjer):
  - 14.1 Forutsetninger (Docker Engine install)
  - 14.2 Rask start (clone → .env → compose up)
  - 14.3 Oppgradering (compose pull + restart)
  - 14.4 Backup/restore via Docker exec
  - 14.5 `install.sh --docker`-alternativ
  - 14.6 Troubleshooting (container loop, Ollama host-access,
    permissions, manuell arm64-pull)
  - 14.7 Systemd ELLER Docker — advarsel mot å blande
- **`tests/m-week7-portability.test.js`** — **37 nye tester**:
  - PORT-1: Dockerfile multi-stage, distroless, nonroot, VOLUME,
    OCI labels (7 tester)
  - PORT-7: HEALTHCHECK direktiv, flags, node fetch (3 tester)
  - .dockerignore struktur (1 test)
  - PORT-2: docker-compose services, image, AUTH_TOKEN-påkrevd,
    volumes, healthcheck, memory limit (7 tester)
  - PORT-3: docker.yml multiarch, buildx, QEMU, ghcr.io, SBOM,
    PR-trigger (6 tester)
  - PORT-4: CI OS-matriks (ubuntu+macos+windows), fail-fast,
    Windows CRLF-fix (3 tester)
  - PORT-5: package.json engines, os, cpu (4 tester)
  - PORT-6: install.sh args + helpers + DEPLOY.md §14 (6 tester)

#### Changed

- `.github/workflows/ci.yml` — utvidet matriks til 4 kombinasjoner
  (ubuntu/20, ubuntu/22, macos/20, windows/20), la til Windows
  autocrlf-workaround
- `install.sh` — arg-parsing + docker-mode branch

#### Kvalitetsmål nådd

| Metrikk | Uke 6 | Uke 7 | Terskel |
|---|---|---|---|
| Tester | 491 | **528** (+37) | 0 rødt |
| ESLint errors | 0 | 0 | 0 |
| Prettier | 0 mismatch | 0 mismatch | 0 |
| Coverage lines | 83.61% | 83.61% | ≥ 80% |
| Coverage branches | 71.49% | 71.49% | ≥ 68% |
| Coverage functions | 76.95% | 76.95% | ≥ 72% |
| npm audit (prod) | 0 vulns | 0 vulns | 0 HIGH+ |

#### Forventet ISO-effekt

- **Fleksibilitet (Portability)**: 7.0 → ~8.0 (+1.0) — hoved-gevinsten.
  Dekker alle 4 subkarakteristikker:
  - *Tilpasningsevne*: `.env`-basert config + multi-platform runtime
  - *Installerbarhet*: `install.sh --docker` ett-kommando-setup,
    `docker compose pull` for oppgradering
  - *Erstattbarhet*: OCI-standard image, kan kjøres uten systemd,
    uten RPi-spesifikke avhengigheter
  - *Skalerbarhet*: memory/cpu limits dokumentert og håndhevet

Total score etter uke 7: **~8.40** (+0.10 fra uke 6).

**8 av 9 ISO-karakteristikker er nå på ≥ 8.0.** Kun **Safety (7.0)**
gjenstår, adresseres i uke 9.

---

### Uke 6 · Observabilitet + drift (2026-04-11)

Sjette uke av 10-ukers planen. Mål: mekanisere drift gjennom Grafana-
dashboard, Alertmanager-regler, structured session-correlation,
chaos-testing og ukentlig backup-restore-test i CI.

#### Added

- **`docs/monitoring/grafana-dashboard.json`** (260+ linjer) — komplett
  Grafana-dashboard med 10 paneler:
  - Uptime, total RPM, 5xx-rate, RSS, disk fri, backup-alder (stat-paneler)
  - Request duration p50/p95/p99 per route (timeseries + template variable)
  - Circuit breakers state (0=CLOSED, 1=HALF_OPEN, 2=OPEN)
  - Rate-limit drops/min
  - DB size + requests by status
- **`docs/monitoring/alert-rules.yml`** — Prometheus alert-regler med
  11 alerts i 8 kategorier:
  - ServerDown, WatchdogMiss (availability)
  - High5xxRate, Critical5xxRate (error rate)
  - CircuitBreakerOpen (integrations)
  - HighMemoryUsage, CriticalMemoryUsage (RSS)
  - BackupStale, BackupCriticallyStale
  - DiskLow, DiskCritical
  - HighP95Latency
  - Hver med `severity`, `runbook`-ref til RUNBOOK §11.N, Impact-beskrivelse
- **OBS-3: Structured session-correlation** i `server/http/middleware.js`:
  - `X-Session-Correlation-Id` header leses og ekkes tilbake for klient-
    initierte sporingssesjoner (logisk "bruker-intensjon" på tvers av
    flere requests)
  - `X-User-Hint` valideres mot `^[a-zA-Z0-9_-]{1,32}$` (log injection-
    beskyttelse, ikke identitet)
  - `ctx.sessionCorr` + `ctx.userHint` eksponert til route-handlers
  - Pino child logger inkluderer begge feltene per request
- **`docs/monitoring/logrotate.conf`** — logrotate-konfigurasjon for
  fil-baserte pino-logger (alternativ til journald):
  - Daglig rotering, 14 dagers retention
  - gzip + delaycompress (ferske logger er rask å lese)
  - copytruncate (Node trenger ikke SIGHUP)
  - Installasjon: `sudo cp ... /etc/logrotate.d/familieassistenten`
- **`tests/m-week6-chaos.test.js`** — **7 chaos-tester**:
  - CLOSED → OPEN etter failureThreshold konsekutive feil
  - OPEN breaker kaster `CircuitOpenError` uten å kalle fn
  - Etter cooldownMs → HALF_OPEN ved neste call
  - HALF_OPEN feiler → tilbake til OPEN
  - Full state-sekvens CLOSED→OPEN→HALF_OPEN→CLOSED verifisert
  - Simulert Ollama 500ms latens via `Promise.race` timeout-wrapper
  - Shared breakers (ollama, kassal, anthropic, openai, xai) registrert
- **`.github/workflows/backup-restore.yml`** — ukentlig (mandag 03:15 UTC)
  backup-restore-integrasjonstest:
  - Seeder fresh DB
  - Kjører `backupNow()`
  - Kopierer backup til ny DB-path
  - Starter server med restored DB
  - Verifiserer: ≥80 products, ≥30 recipes, audit-log-canary-rad,
    ≥11 migrations applikert
  - Trigges også på PR som endrer `server/backup.js`, `server/db.js` eller
    `server/migrations/**`
- **`RUNBOOK.md §11 Alert runbooks`** — 8 underkapitler:
  - §11.1 ServerDown
  - §11.2 WatchdogMiss
  - §11.3 High5xxRate / Critical5xxRate
  - §11.4 CircuitBreakerOpen
  - §11.5 HighMemoryUsage / CriticalMemoryUsage
  - §11.6 BackupStale / BackupCriticallyStale
  - §11.7 DiskLow / DiskCritical
  - §11.8 HighP95Latency
  - Hver har **Impact**, **First-response** (≤5 min med konkrete bash-
    kommandoer), **Root-cause analyse**, og **Escalation**-sti
- **`tests/m-week6-observability.test.js`** — **14 nye observability-tester**:
  - OBS-1: Grafana-dashboard JSON gyldig + 10 paneler + dekker
    10 nøkkel-metrikker + har `route` template-variable
  - OBS-2: alert-rules.yml har ≥10 alerts + severity + runbook-ref +
    alle 8 kritiske alert-kategorier
  - OBS-3: `X-Session-Correlation-Id` ekke-tilbake, `X-Request-ID`
    alltid til stede, `X-User-Hint` regex-validering, `ctx.sessionCorr`
    + `ctx.userHint` eksponert
  - OBS-4: logrotate.conf har rotate 14, gzip, delaycompress, copytruncate
  - OBS-6: backup-restore.yml finnes med weekly cron + backupNow + canary
  - OBS-7: RUNBOOK §11 har alle 8 subkapitler + ≥8 Impact + ≥8 First-response

#### Changed

- `server/http/middleware.js`: `createContext` utvidet med sessionCorr,
  userHint, pino child-logger + response-header ekko

#### Kvalitetsmål nådd

| Metrikk | Uke 5 | Uke 6 | Terskel |
|---|---|---|---|
| Tester | 463 | **491** (+28) | 0 rødt |
| ESLint errors | 0 | 0 | 0 |
| Prettier | 0 mismatch | 0 mismatch | 0 |
| Coverage lines | 83.57% | **83.61%** (+0.04) | ≥ 80% |
| Coverage branches | 71.47% | 71.49% | ≥ 68% |
| Coverage functions | 76.95% | 76.95% | ≥ 72% |
| npm audit (prod) | 0 vulns | 0 vulns | 0 HIGH+ |

#### Forventet ISO-effekt

- **Reliability**: 8.3 → ~8.5 (+0.2) — chaos-testing verifiserer
  recovery-stier, backup-restore-workflow fanger korrupte backups tidlig,
  alert-regler gir runtime-synlighet
- **Sikkerhet**: 8.1 → ~8.2 (+0.1) — log-injection beskyttelse via
  X-User-Hint regex, audit-korrelering via session_corr
- **Vedlikeholdbarhet**: 8.1 → 8.1 — uendret

Total score etter uke 6: **~8.30** (+0.10 fra uke 5).

7 av 9 ISO-karakteristikker er fortsatt over mål. **Kun Portability
(7.0) og Safety (7.0) gjenstår**, og tas i ukene 7 og 9.

---

### Uke 5 · Ytelse — profilering + gates (2026-04-11)

Femte uke av 10-ukers planen. Mål: heve Ytelseseffektivitet fra 7.0 mot
8.0 gjennom målte baselines, regresjonsgater i CI, query-plan-audit,
memory-budget-overvåkning og SLO-dokumentasjon.

#### Added

- **`perf-baseline.json`** (1012 bytes) — committed baseline fra live
  load-test. 96 759 requests, 6450 RPS, global p95=1.5ms, RSS=129MB,
  0 errors. Alle grader pass.
- **`scripts/load-baseline.js`** utvidet med CLI-flagg:
  - `--output=FIL` — skriv strukturert JSON-resultat
  - `--compare=FIL` — sammenlign med committed baseline
  - `--allowRegressionPct=N` — fail hvis global p95 eller
    per-endpoint p95 dropper mer enn N% (default 20)
- **`.github/workflows/performance.yml`** — nightly performance check +
  regression gate:
  - Triggers: nightly 02:30 UTC, workflow_dispatch, PR som endrer
    `server/`, `scripts/load-baseline.js` eller `perf-baseline.json`
  - Starter server med `RATE_LIMIT_MAX=999999` og kjører 15s load-test
  - Feiler hvis +20% regresjon mot committed baseline
  - Laster opp `perf-current.json` + serverlogg som CI-artifact
- **`docs/DB_INDEXES.md`** (138 linjer) — EXPLAIN QUERY PLAN-audit for
  alle tyngste repository-spørringer:
  - Tabell over hvilke indexes hver query bruker
  - Dokumenterer PERF-3 fixen for `audit_log`
  - Liste over alle indexes fra migrations/*.sql
  - Utvikleroppgave: hvordan legge til ny index
- **`MEMORY_BUDGET_MB`** env-variabel i `server/config.js`
  (default 512 MB = halvparten av RPi5 4GB):
  - `/ready` returnerer `rssMB` og `memoryBudgetMB`
  - Warning `rss_near_budget_<N>mb` ved >90% av budget
  - Warning `rss_over_budget_<N>mb` ved >100% av budget
- **`POST /api/llm/warm`** endpoint — LLM cache-hygiene:
  - Pruner utløpte entries via `llmCache.cleanup()`
  - Returnerer `{entriesBefore, pruned, entriesAfter, totalHits}`
- **`GET /api/llm/cache/stats`** endpoint — cache-status for Kontrollrommet
- **`RUNBOOK.md §10 Service Level Objectives`** (120+ linjer):
  - Tabell over latency-mål per endpoint (p95 + p99)
  - Tabell over resource-mål (RSS, disk, DB-størrelse, backup-alder, 5xx-rate)
  - Gjeldende baseline-verdier
  - Runtime-overvåkning via `/ready` warnings-array
  - Feilsøking-prosedyre per SLO-brudd
- **`tests/m-week5-performance.test.js`** — **15 nye tester**:
  - PERF-1: `perf-baseline.json` struktur og SLO-konformitet (3 tester)
  - PERF-2: `load-baseline.js` CLI-utvidelser + workflow (3 tester)
  - PERF-3: `auditLog` bruker `timestamp DESC, id DESC` (2 tester)
  - PERF-4: `/ready` returnerer `rssMB`, `memoryBudgetMB` (2 tester)
  - PERF-5: `/api/llm/warm` endpoint + cache stats (2 tester)
  - PERF-7: RUNBOOK §10 + `docs/DB_INDEXES.md` innhold (3 tester)

#### Fixed

- **`auditLog.getRecent()` og `auditLog.getByEntity()`** brukte
  `ORDER BY id DESC` som ikke kunne utnytte `idx_audit_log_timestamp`.
  Full SCAN ville vokse lineært med tabellen. Endret til
  `ORDER BY timestamp DESC, id DESC` — bruker nå index (verifisert med
  EXPLAIN QUERY PLAN) og faller tilbake på id for deterministisk
  rekkefølge innen samme sekund.

#### Changed

- `server/config.js`: +`MEMORY_BUDGET_MB` (default 512)
- `server/routes.js` `/ready`:
  - +`rssMB` + `memoryBudgetMB` felter
  - +warnings `rss_near_budget_*` og `rss_over_budget_*`
- `scripts/load-baseline.js`: +45 linjer for JSON-output og regression-check
- `.gitignore`: ekskluderer `perf-current.json` (CI artifact),
  inkluderer `perf-baseline.json` (committed truth)

#### Kvalitetsmål nådd

| Metrikk | Uke 4 | Uke 5 | Terskel |
|---|---|---|---|
| Tester | 448 | **463** (+15) | 0 rødt |
| ESLint errors | 0 | 0 | 0 |
| Prettier | 0 mismatch | 0 mismatch | 0 |
| Coverage lines | 83.51% | **83.57%** (+0.06) | ≥ 80% |
| Coverage branches | 71.54% | 71.47% | ≥ 68% |
| Coverage functions | 76.42% | **76.95%** (+0.53) | ≥ 72% |
| npm audit (prod) | 0 vulns | 0 vulns | 0 HIGH+ |
| Baseline p95 | ukjent | **1.5 ms** | <200 ms |
| RSS at rest | ukjent | **92-129 MB** | <512 MB |

#### Runtime-verifikasjon (preview-server)

Utført med `preview_eval`:

- ✅ `/ready` returnerer `rssMB: 92`, `memoryBudgetMB: 512`, ingen warnings
- ✅ `POST /api/llm/warm` returnerer `{ok, entriesBefore, pruned,
  entriesAfter, totalHits, note}`
- ✅ `GET /api/llm/cache/stats` returnerer `{entries, totalHits}`

#### Forventet ISO-effekt

- **Ytelseseffektivitet**: 7.0 → ~8.0 (+1.0) — hoved-gevinsten.
  Dekker alle 3 subkarakteristikker:
  - *Time behavior*: målt baseline + CI-gate + SLO-dokumentasjon
  - *Resource utilization*: memory-budget + RSS-monitoring
  - *Capacity*: dokumentert rps-headroom (6450 vs typisk 0.1-1 rps)
- **Reliability**: 8.3 → 8.3 (ingen endring — allerede over mål)

Total score etter uke 5: **~8.20** (+0.10 fra uke 4).

**7 av 9 ISO-karakteristikker er nå på ≥ 8.0.** Gjenstående: Portability
(7.0) og Safety (7.0). Adresseres i ukene 7 og 9.

---

### Uke 4 · Frontend UX + a11y-hardening (2026-04-11)

Fjerde uke av 10-ukers planen. Mål: forbedre sluttbruker-ergonomi gjennom
bekreftelsesdialoger, tastatur-navigasjon, onboarding og full norsk
brukerdokumentasjon.

#### Added

- `public/js/onboarding.js` — 4-stegs velkomst-wizard som vises første
  gang brukeren åpner appen. localStorage-flagg `fa-onboarded` gjør at
  den ikke dukker opp igjen. Tastatur-navigerbar (Enter=Neste,
  Tab=fokus-trap, Esc=hopp over). `window._resetOnboarding()` i devtools
  for å starte på nytt.
- `showConfirm(opts)` i `core.js` — gjenbrukbar modal-dialog som
  erstatter native `confirm()` for destruktive handlinger. Returnerer
  `Promise<boolean>`, støtter `destructive: true` (rød knapp), full
  tastatur-navigasjon (Enter/Esc/Tab), `role=dialog` + `aria-modal` +
  `aria-labelledby` + `aria-describedby`, og gjenoppretter fokus etter
  lukking. Runtime-verifisert i preview-server.
- Global Esc-handler i `meals.js` — lukker `modalBg` når settings ikke
  er åpen (settings.js har sin egen Esc-handler med høyere prioritet).
- `BRUKERGUIDE.md` — 330+ linjer norsk sluttbruker-dokumentasjon som
  dekker alle 6 hovedflyter: velkomst-tur, planlegging, handletur,
  husarbeid, oppskrifts-import, familieprofil. Inkluderer tastatur-
  snarveier, offline-modus, feilsøking, og eksplisitt advarsel om at
  LLM-genererte oppskrifter ikke er garantert allergi-trygge.
- CSS `public/css/components-extended.css` utvidet med:
  - `.confirm-overlay` + `.confirm-dialog` + `.btn-danger` (95 linjer)
  - `.onboarding-overlay` + `.onboarding-card` + `.onboarding-dots` (94 linjer)
  - `@media (prefers-reduced-motion: reduce)` for alle nye animasjoner
- `tests/m-week4-a11y-extended.test.js` — **7 nye a11y-tester**:
  - Alle `onclick="fn()"` i HTML peker til definerte funksjoner
  - `showConfirm` har korrekt ARIA-attributter + focus trap
  - Onboarding-wizard har focus trap
  - Global Esc-handler finnes
  - Ingen native `confirm()` i destructive delete-paths
  - CSS respekterer `prefers-reduced-motion`
- `tests/m-week4-frontend-features.test.js` — **17 nye feature-tester**:
  - `addShoppingItem` leser korrekte DOM-elementer (bugfix-regresjon)
  - `addShoppingItem` bruker showToast, ikke alert
  - `showConfirm` gjenoppretter fokus
  - `pantry.js` + `settings.js` bruker `showConfirm(destructive:true)`
  - Onboarding har ≥3 steg, bruker localStorage, lastes før init.js
  - BRUKERGUIDE.md dekker 6 hovedflyter + tastatur + allergi-advarsel

#### Fixed

- **Pre-eksisterende bug:** `addShoppingItem()` refererte fra
  `renderAddItemForm` uten å være definert noe sted. Samme bug fantes
  i v1.2.0 (verifisert via `git show HEAD^:public/index.html`).
  Ny implementasjon i `shopping.js` leser `#addItemInput` +
  `#addItemCategory`, poster til `/api/shopping/add`, viser toast og
  reloader listen.

#### Changed

- `pantry.js removeFromPantry()` — erstatter native `alert()` med
  `showConfirm({destructive:true})` + toast på success/error
- `settings.js removeRecipeSource()` — erstatter native `confirm()`
  med `showConfirm({destructive:true})` + toast
- `notifications.js checkNotifications()` — erstatter native
  `confirm()` med `showConfirm` for holdbarhetsvarsler
- `meals.js closeModal()` — ryd fokus etter lukking + global Esc-handler
- `public/index.html` — laster `/js/onboarding.js` før `/js/init.js`
- `init.js` — kaller `startOnboarding()` etter 800ms delay

#### Kvalitetsmål nådd

| Metrikk | Uke 3 | Uke 4 | Terskel |
|---|---|---|---|
| Tester | 424 | **448** (+24) | 0 rødt |
| ESLint errors | 0 | 0 | 0 |
| Prettier | 0 mismatch | 0 mismatch | 0 |
| Coverage lines | 83.51% | 83.51% | ≥ 80% |
| Coverage branches | 71.54% | 71.54% | ≥ 68% |
| Coverage functions | 76.42% | 76.42% | ≥ 72% |
| npm audit (prod) | 0 vulns | 0 vulns | 0 HIGH+ |

#### Runtime-verifikasjon (preview-server)

Utført ende-til-ende med `preview_eval`:

- ✅ `showConfirm` rendrer dialog med korrekt ARIA-attributter
- ✅ Esc returnerer false og fjerner dialog fra DOM
- ✅ Destructive variant bruker `btn-danger` CSS-klasse
- ✅ Onboarding-wizard viser alle 4 steg med dot-indikator
- ✅ Klikk "Neste" avanserer steg og oppdaterer active dot
- ✅ "Hopp over" setter `fa-onboarded=true` i localStorage
- ✅ `addShoppingItem()` postet til `/api/shopping/add`, clearet input,
  viste success-toast
- ✅ `removeFromPantry('test-key')` viste bekreftelsesdialog med
  varenavnet før DELETE-kallet, Esc avbrøt før DB-operasjon

#### Forventet ISO-effekt

- **Usability**: 6.8 → ~8.0 (+1.2) — hoved-gevinsten. Bekreftelses-
  dialoger, keyboard-nav, onboarding-wizard og BRUKERGUIDE dekker alle
  5 subkarakteristikker i 25010:2023 (Appropriateness Recognizability,
  Learnability, Operability, User Error Protection, User Engagement).
- **Sikkerhet**: 8.1 → 8.1 — uendret
- **Vedlikeholdbarhet**: 8.1 → 8.1 — uendret

Total score etter uke 4: **~8.10** (+0.15 fra uke 3).

**Nå er 6 av 9 ISO-karakteristikker på ≥ 8.0.** Gjenværende gaps:
Ytelse (7.0), Portability (7.0), Safety (7.0) — adresseres i ukene 5-9.

---

### Uke 1 · CI/CD-fundament (2026-04-10)

Første uke av 10-ukers planen for å heve ISO/IEC 25010-scoren fra 7.33
til ≥ 8.0 på alle ni karakteristikker. Mål denne uken: mekanisere
kvalitetsgatene slik at de ikke lenger er avhengige av manuell disiplin.

#### Added

- `.github/workflows/ci.yml` — GitHub Actions-pipeline med tre parallelle jobber:
  - **test**: lint + format + `node --test` på matrix (Node 20.x, 22.x)
  - **coverage**: native `--experimental-test-coverage` + blokkerende gate
  - **security**: `npm audit --omit=dev --audit-level=high` på runtime-deps
- `.github/dependabot.yml` — ukentlige PRs (mandag 07:00 Europe/Oslo) for
  npm-deps (grouperte minor/patch) og GitHub Actions.
- `eslint.config.mjs` — ESLint v9 flat config med tre zone-overrides:
  server/scripts (CommonJS + Node globals), tests (lempeligere), public/sw.js
  (browser + service worker). Baseline: 0 errors, 25 warnings.
- `.prettierrc.json` + `.prettierignore` — 100-char, single quotes, ES5 trailing
  commas. 67 filer formatert som ett "style baseline"-steg.
- `scripts/coverage-gate.js` — blokkerende CI-gate. Parser Node
  coverage-reporter og feiler hvis lines/branches/functions under terskel.
- `CI.md` — 132 linjers dokumentasjon for nye bidragsytere: lokale
  kommandoer, terskler, feilsøking, Dependabot-policy.
- Nye npm-scripts: `lint`, `lint:fix`, `format`, `format:fix`, `ci`,
  `test:coverage`, `test:coverage:gate`, `audit:prod`.

#### Changed

- `package.json` devDeps: `@eslint/js@^9`, `eslint@^9`, `globals@^15`,
  `prettier@^3.3`. Ingen nye runtime-deps (produksjons-footprint uendret).
- 67 filer format-korrigert (whitespace, quotes, trailing commas). Ingen
  logikk-endringer. 408 tester fortsatt grønne etter baseline-commit.

#### Kvalitetsmål nådd

| Metrikk | Før | Etter | Terskel |
|---|---|---|---|
| Tester | 408/408 grønne | 408/408 grønne | 0 rødt |
| ESLint errors | N/A (ingen lint) | 0 | 0 |
| Prettier mismatch | N/A | 0 | 0 |
| Coverage lines | ukjent | **83.26%** | ≥ 80% |
| Coverage branches | ukjent | **71.23%** | ≥ 68% |
| Coverage functions | ukjent | **75.83%** | ≥ 72% |
| npm audit (prod) | ukjent | 0 vulns | 0 high+ |

#### Forventet ISO-effekt

- **Vedlikeholdbarhet** 6.5 → ~7.5 (+1.0)
- **Sikkerhet** 7.5 → ~7.7 (+0.2) — supply-chain automatisk overvåket
- **Reliability** 8.0 → ~8.2 (+0.2) — regresjoner fanges før merge

Total score etter uke 1: ~7.55 (+0.22 fra 7.33).

---

### Uke 2 · Supply chain + SBOM (2026-04-10)

Andre uke av ISO/IEC 25010-planen. Mål: oppfylle moderne
supply-chain-compliance (NIS2/US EO 14028), innføre audit-log for
non-repudiation, og mekanisere token-rotation.

#### Added

- **SBOM-1** — `@cyclonedx/cyclonedx-npm@^4.2.1` som devDep + `npm run sbom`
  (produksjons-only) og `npm run sbom:full` (inkl. dev). CycloneDX 1.6
  JSON-format med 50 runtime-komponenter dokumentert.
- **SBOM-1** — `sbom`-jobb i `.github/workflows/ci.yml` som genererer,
  validerer struktur og laster opp SBOM som 90-dagers build-artifact.
- **SBOM-2** — `.github/workflows/release.yml` med **SLSA Level 3** keyless
  provenance via `slsa-framework/slsa-github-generator@v2`. Ingen nøkler
  i repoet — bruker GitHub OIDC + Sigstore Fulcio/Rekor. Release-artifacts
  signert med `.intoto.jsonl`-provenance, SHA256SUMS + tarball + SBOM.
- **SBOM-3** — `osv-scan`-jobb i CI via `google/osv-scanner-action@v2.0.2`.
  Scanner `package-lock.json` mot [OSV database](https://osv.dev). SARIF
  lastes opp til GitHub Security-tab, feiler CI ved HIGH/CRITICAL.
- **SBOM-5** — Token-rotation: `AUTH_TOKEN_CREATED_AT` (ISO-8601) og
  `AUTH_TOKEN_MAX_AGE_DAYS` (default 90) i `server/config.js`. `/ready`
  eksponerer `tokenAgeDays` og flagger `auth_token_stale_<N>d` eller
  `auth_token_age_unknown` i warnings-array. Ikke-blokkerende — hygiene.
- **SBOM-6** — Migrasjon `012_audit_log.sql` med append-only tabell:
  `(id, timestamp, request_id, actor, action, entity_type, entity_id,
  route, before_hash, after_hash, metadata)`. SHA-256 hashes for
  integritets-sporing, 3 indexes for query-ytelse.
- **SBOM-6** — `repos.auditLog` repository med `record/getRecent/
  getByEntity/stats`. Stille feil-håndtering (audit-feil kan aldri
  påvirke hovedoperasjonen).
- **SBOM-6** — `withAudit(repos, spec, handler)` wrapper i `routes.js`.
  Snapshotter "before" pre-handler, kjører handler, logger "after" kun
  ved success. Applikert på 4 destruktive endepunkter:
  - `DELETE /api/pantry/:productKey`
  - `DELETE /api/sources/:id`
  - `DELETE /api/receipts/:id`
  - `DELETE /api/calendar/events/:id`
  - `PUT /api/profile` (helse-relatert: allergier)
- **SBOM-7** — `GET /api/audit` og `GET /api/audit/stats` read-only
  endepunkter. Støtter `?entityType=X&entityId=Y&limit=N`. Bearer-beskyttet
  via eksisterende auth-middleware.
- **SBOM-4** — `SECURITY.md §4 Supply-chain policy` — 7 underseksjoner
  dekker SBOM, OSV, npm audit, SLSA provenance, token rotation, Dependabot,
  oppdaterings-policy. CVE-reaksjonstid: 7 dager for HIGH/CRITICAL.
- `openapi.yaml` v1.3.0 — `/api/audit` + `/api/audit/stats` dokumentert.
- `tests/m-week2-supply-chain.test.js` — **15 nye tester** som dekker:
  - audit_log repository unit-tester (5)
  - withAudit-wrapper integration (3) inkl. "feilet request skal IKKE logge"
  - /api/audit endepunkter (4)
  - token-rotation warnings (3) med simulerte alderscenarier

#### Changed

- `server/config.js`: to nye env-felter (`AUTH_TOKEN_CREATED_AT`,
  `AUTH_TOKEN_MAX_AGE_DAYS`). Bakoverkompatibel — begge valgfrie.
- `server/routes.js`: `/ready`-respons utvidet med `tokenAgeDays`-felt.
- `server/repositories.js`: `auditLog` lagt til return-objektet.
- `devDeps`: +`@cyclonedx/cyclonedx-npm@^4.2.1`.

#### Kvalitetsmål nådd

| Metrikk | Uke 1 | Uke 2 | Terskel |
|---|---|---|---|
| Tester | 408 | **423** (+15) | 0 rødt |
| ESLint errors | 0 | 0 | 0 |
| Prettier | 0 mismatch | 0 mismatch | 0 |
| Coverage lines | 83.26% | **83.51%** (+0.25) | ≥ 80% |
| Coverage branches | 71.23% | **71.58%** (+0.35) | ≥ 68% |
| Coverage functions | 75.83% | **76.26%** (+0.43) | ≥ 72% |
| npm audit | 0 vulns | 0 vulns | 0 HIGH+ |
| Runtime deps | 3 | 3 | 3 (uendret) |
| SBOM-generert | — | ✅ 50 komp. | — |
| OSV-Scanner | — | ✅ CI-gate | — |
| SLSA provenance | — | ✅ v3 keyless | — |
| Audit-log | — | ✅ 4 rutene | — |
| Token rotation | — | ✅ /ready warn | — |

#### Forventet ISO-effekt etter uke 2

- **Sikkerhet** 7.7 → ~8.1 (+0.4) — konfidensialitet + ansvarlighet + supply-chain dekket
- **Vedlikeholdbarhet** 7.5 → 7.5 (+0) — ingen frontend-forbedring denne uken
- **Reliability** 8.2 → 8.3 (+0.1) — audit-log øker analyserbarhet

Total score etter uke 2: ~7.70 (+0.37 fra 7.33, +0.15 fra uke 1).

---

## [1.2.0] — 2026-04-10 (produksjons-hardening)

Total endring: **+5100 / −200 linjer** på tvers av 6 milepæler
(M1→M6). **408 tester grønne**, null regresjoner fra v1.1.0.

### Added

**M1 · Security hardening**
- `escapeHtml()`, `safeUrl()`, `h\`...\``-tagged-template og `raw()`-helpers i
  frontend for XSS-sikker innerHTML-bygging.
- Content-Security-Policy, Cross-Origin-Opener-Policy, Cross-Origin-Resource-Policy
  og betinget HSTS (`HTTPS_TERMINATED=true`) i `server/http/security.js`.
- Backend `sanitizeString()` og `sanitizeUrl()` i recipe-import som
  defense-in-depth mot ondsinnet LLM-output.
- `Caddyfile` med tre alternative reverse-proxy-oppsett (LAN intern CA,
  Tailscale Serve, public Let's Encrypt).
- `DEPLOY.md §13` med full HTTPS + auth + systemd prod-env-guide.

**M2 · Reliability**
- `BACKUP_REMOTE_PATH`: off-site backup via mount / ssh / rsync-daemon.
- `server/sd-notify.js`: systemd integration — READY=1, WATCHDOG=1, STOPPING=1.
- `server/services/circuit-breaker.js`: generisk CLOSED/OPEN/HALF_OPEN state-maskin,
  shared instances for kassal/ollama/anthropic/openai/xai.
- `familieassistenten.service` med `Type=notify`, `WatchdogSec=90` og full
  systemd sandboxing (NoNewPrivileges, ProtectSystem=strict, PrivateTmp, etc).
- `RUNBOOK.md` (9 seksjoner): daglige kommandoer, backup/restore,
  breaker-triage, vanlige feil, DR-scenarioer, load-baseline.

**M3 · E2E & kvalitet**
- `tests/m3-e2e-smoke.test.js`: 25 tester som klikker gjennom hele API-overflaten.
- `tests/m3-openapi-contract.test.js`: minimal YAML-parser + runtime route-diff,
  fanger dok-drift. Validerer live response-shapes mot dokumenterte schemas.
- `tests/m3-a11y.test.js`: statisk WCAG-audit (lang, viewport, h-hierarki,
  label-for/aria-label, alt-tekst, inline-handlers).
- `scripts/load-baseline.js`: standalone load-test harness med histogram,
  per-endepunkt breakdown, og grade mot thresholds. Null npm-dependencies.

**M4 · Observability**
- `X-Request-Id` header på alle responses, inkludert i RFC 7807 problem-body.
- Utvidet `/ready` med dbSizeMB, diskFreeMB, lastBackupAgeHours, breakersOpen,
  warnings-array, returnerer 503 ved kritiske warnings.
- `server/alerting.js`: webhook-alerting for uncaughtException, backup-feil,
  circuit-breaker-OPEN. Throttling 15 min per nøkkel, automatisk context-trimming.

**M5 · Frontend UX + PWA**
- Toast-komponent (info/success/warn/error) med auto-dismiss og a11y role=status.
- `public/sw.js`: service worker med network-first for `/api/`,
  cache-first for statiske assets, versjonert cache-nøkkel, offline 503-fallback.
- Skeleton-loaders med shimmer-animasjon og `@media prefers-reduced-motion`.
- Offline-banner via `window.online`/`offline`-events.
- `Service-Worker-Allowed: /`-header på `/sw.js`.
- CSP utvidet med `worker-src 'self'` og `manifest-src 'self'`.

**M6 · Dokumentasjon**
- `CHANGELOG.md` (denne filen).
- `SECURITY.md` med trusselmodell, secret-handling, rapporterings-policy.
- `.env.example` med alle konfigurerbare env-variabler dokumentert.

### Changed

- `server/config.js` krever nå `AUTH_TOKEN` (≥16 tegn) når `NODE_ENV=production`.
  `ALLOWED_ORIGINS=*` er ikke lenger tillatt i prod.
- `server/logger.js` redact-paths utvidet til å dekke alle API-nøkler,
  Authorization-header, cookies og AUTH_TOKEN.
- `openapi.yaml` bump til v1.2.0, lagt til `/api/llm/status`-endepunkt.
- `server/repositories.js`: `recipes.getById()` normaliserer `prep_time`/`source_type`
  til camelCase for frontend-parity.
- `public/index.html`: `user-scalable=no` → `maximum-scale=5.0` (WCAG 1.4.4).
  Aria-labels på chatInput, addItemInput, addItemCategory. Meal card h3 → h2
  for korrekt heading-hierarki.

### Security

- XSS-sårbarhet lukket: alle 30+ `innerHTML=`-steder i frontend bruker nå
  `escapeHtml()` for user/LLM-kontrollerte felter. Verifisert av 14-payload
  fuzz-test i `tests/m1-security-xss.test.js`.
- `javascript:`, `data:text/html`, `vbscript:`, `file://` blokkeres i
  `safeUrl()` og `sanitizeUrl()`.
- Prompt-injection sanitizer dekker LLM-kontekst før den sendes til modell.
- Backend hard-fail uten gyldig AUTH_TOKEN i produksjon (fix-with-dignity).

### Fixed

- `server/repositories.js`: snake_case lekkasje fra `recipes.getById()` som
  ikke matched `getAll()`-shape (fanget av M3 E2E-smoke).

---

## [1.1.0] — 2026-04-06

Første release — Fase A–F komplett.

### Added
- Komplett matplanlegger, handleliste, husarbeid-planlegger
- Pantry-management med progress-bar og lav-terskel-varsling
- LLM-integrasjon (Ollama + llama.cpp) med tool-calling + RAG
- Recipe-import fra tekst, URL og bilde (OCR)
- Ingredient-normalizer (EN→NO) med LLM-fallback og cache
- Recipe-similarity-score
- Family profile (medlemmer, allergier, mislikt)
- Filter-usage tracking
- Recipe-sources connectors (Pinterest/Godt/RSS stubs)
- Env-store service med trelags-forsvar (whitelist, format, sanitize)
- 274 tester, 11 migrasjoner, Prometheus-metrics, RFC 7807 errors

---

## Historiske referanser

- v1.0: Initial commit (ikke tagged)
- v1.1: Fase A–F komplett, commit 33868ce
- v1.2: M1–M6 produksjons-hardening (denne versjonen)
