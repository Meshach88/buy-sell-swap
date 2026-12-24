# CLAUDE.md

BuySellSwap is a gadget marketplace for Kaduna. Buyers pay through the platform, and the money is held until they confirm delivery. See [README.md](README.md) for setup and conventions.

## Project status: keep STATUS.md current

[STATUS.md](STATUS.md) lists what is done and what still needs doing for `api/` and `web/`. **Update it in the same change as any work that finishes, adds or drops an item.**

- Tick the box and move the item to "Done", or add new items you find.
- Update "Last updated", the test counts and the submodule commits in the header.

## Layout

- `api/`: Laravel 13 REST API (Sanctum, spatie roles, MySQL). Git submodule → `buy-sell-swap-api`.
- `web/`: React + Vite web app, JavaScript, mobile-first. Git submodule → `buy-sell-swap-web`.
- `design/bss-canvas/`: design screens. Prefixes: `Mc` mobile customer, `Ms` mobile seller, `Wc` web customer, `Ws` web seller, `Wa` web admin.
- `deploy/`: Nginx, Supervisor and `deploy.sh` for the VPS.

## Submodule workflow

`api` and `web` are separate repos. Commit inside the submodule first. Then, in this repo, commit the submodule pointer bump, e.g. `Bump api submodule: <what changed>`. Commit STATUS.md updates in this repo.

## Commands

- API tests: `cd api && php artisan test` (uses the `buysellswap_test` database)
- Web tests: `cd web && npm test`. Lint: `npm run lint`.
- Run locally: `php artisan serve` in `api/` and `npm run dev` in `web/`. Vite proxies `/api` to the API.

## Conventions (short version; details in README)

- Money is whole kobo everywhere. Format with `App\Support\Money` (API) or `formatNaira` (web).
- Store times in UTC and show them in Lagos time.
- Statuses are PHP enums in `api/app/Enums`, stored as strings.
- New Lucide icons go in `web/src/components/ui/core/icons.js`.
- Unbuilt features show a "coming soon" toast. Replace the toast when you build the feature.
