# GeffenWeverse — legacy compatibility repository

The active GeffenWeverse application is maintained in the STARSHIP LEGACY platform repository:

- Canonical source: `starshiplegacy/starship-legacy-platform/apps/public/geffenweverse/index.html`
- Official entry point: [https://starship-ent.org/#WeverseHome](https://starship-ent.org/#WeverseHome)

This repository is retained as a historical archive for the earlier standalone HTML implementation, its extension script, documentation, and Supabase migrations. Those archived files are not a second active application and must not receive new product features.

## Entry point

`index.html` is a compatibility redirect to the canonical application. Legacy URLs should route users to the official STARSHIP ENT portal rather than launching an independent GeffenWeverse copy.

## Archived material

- `geffenweverse-web-2026-11-14.html` — previous standalone interface.
- `geffenweverse-web.html` — older interface snapshot.
- `gw-extensions.js` — historical theme and order extension.
- `supabase/migrations/` and `docs/` — retained migration and integration history.

Do not delete or re-run archived migrations as part of this redirect. Reconcile any future schema work against the active platform database first.

## Change policy

New navigation, screens, memberships, messaging, themes, and payment integrations belong in the canonical platform application. Keep this repository as a compatibility/archive surface so users do not encounter two independently evolving GeffenWeverse versions.
