# App structure and component placement

Part of skill [code-style](SKILL.md). Style, not rules.

## Read the repo's structure first

Before choosing a file, map the layers of the repo at hand (5 minutes, not a tour):

- Workspaces or packages (`package.json` `workspaces`, `pnpm-workspace.yaml`, monorepo tool config).
- Entry points: server/functions `index`, router, app shell; build config for each bundle.
- The path a request takes, e.g. **HTTP API:** entry → handler/middleware → router → controller → service →
  repository/data layer. **UI:** route → (lazy loader) → page → component or hook.
- Where webhooks, background jobs, schedules and triggers are declared.
- Source vs build output: edit `src/`, never `lib/`/`dist/`.

Indexed repo: use CodeGraph for callers and paths instead of grepping blind.

### Common conventions

- Lean handlers, controllers, components; services hold business logic; one data-access module per collection/table.
- Look for an existing helper first. Constants and lookups in the repo's constants folder, config in its config folder.
- Register routes in the right routes file, edit in place. Syntax, comments, lint: [SKILL.md](SKILL.md).
- Commits: English, Conventional Commits.
- API response shape: follow the repo. If its docs disagree with each other, follow the code and note the conflict.

## Where Admin components go

Applies to any UI: admin screens and customer-facing pages. Decide placement within the task scope:

1. **Find existing UI.** ACs + mockup; use an internal or library component with the same behaviour if it fits.
2. **Check callers on every UI surface.** Before editing, splitting or moving: trace direct imports, alias
   imports and re-export files in every bundle that may use it (admin, storefront/widget, public pages).
3. **Find where it will be used.** Count existing callers + screens named in the decided spec; repeated renders
   in one screen = one use. Second use unknown: place it next to the page and move on.
4. **Try one shared props and callback interface.** Compare behaviour and reason for change at each place;
   share only the truly identical part. Route, permission, business branches stay where they belong.

| Outcome | Location |
|---|---|
| One screen, or other uses still guesses | Next to the page. |
| Several screens share the same business rule | The module owning that business logic. |
| Several areas share UI behaviour with the same props/callbacks | The repo's shared components folder. |
| Admin and customer-facing bundle | A component usable in both; if UI or runtime differ, separate wrappers sharing only the compatible part. |

Both bundles: check the lighter bundle's dependencies and aliases before changing imports; admin-only libraries
and context stay in the admin wrapper; recheck affected caller flows on both sides.
Promoting to shared: one **Used** line naming the places and the confirmed shared behaviour.
Refs: [FSD Pages First](https://feature-sliced.design/docs/guides/migration/from-v2-0), [GOV.UK Design System](https://design-system.service.gov.uk/community/contribution-criteria/), [Atomic Design](https://atomicdesign.bradfrost.com/chapter-2/).
