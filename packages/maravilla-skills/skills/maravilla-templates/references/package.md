# The template's package: blueprint, create-site, post_install

This is how Maravilla's own templates (classes, club, conference, business,
performing arts) are built. Follow the same shape: the platform calls your
package exactly as it calls theirs.

## The model in one paragraph

The package is the org's **shared layer**. Every project made from the template
is a **site** (an instance) with its own story root, series and store.

- The demo content ships as a **blueprint**: package content under
  `/blueprints/<template>/<bp>/...` in each workspace. It is never published or
  sold, and nobody edits it.
- A **`create-site` verb** copies the blueprint into a site's own paths and
  rewrites every path, reference and key inside the copies.
- `post_install` runs the setup hooks and `create-site` for the package's first
  site.
- For every further project, the platform calls `create-site` itself, with the
  same input and that project's names.

There are no seed scripts. The demo exists because the verb stamps it.

Do not ship schema, flows or staff screens that Studio already has. Use the
Studio verticals (events, ticketing, commerce, classes, ...) and bring only
your content and verbs.

## Layout

```
raisin-package/
  manifest.yaml
  content/
    events/blueprints/.node.yaml                   # studio:Folder "Blueprints (never published)"
    events/blueprints/<template>/<bp>/...          # the demo's events/courses/pages
    ticketing/blueprints/<template>/<bp>/pools/... # ticket categories (archived in the blueprint)
    catalog/blueprints/<template>/<bp>/products/...
    commerce/blueprints/<template>/<bp>/{membership,promotions,payment-methods}/...
    people/<shared>/...                            # shared content, never rewritten
    functions/lib/<template>/create-site/{.node.yaml,index.js,map.js,...}
    functions/lib/<template>/setup/<hook>/{.node.yaml,index.js}
scripts/install-hooks.test.mjs                     # the hooks on an in-memory engine
```

Every node is a folder with a `.node.yaml` (`node_type`, `properties`) and its
children. Name blueprint nodes with the blueprint prefix, for example
`<bp>-piano-kids-term`, so that a copy's name is the series plus the rest:
`<series>-piano-kids-term`.

## manifest.yaml

```yaml
name: my-venue                 # your own; never a Maravilla template's package name
version: 0.1.0                 # bump with every release that changes the package
title: My Venue Template
description: >-
  What the package installs: the blueprint, the verbs, what post_install does.
provides:
  functions:
    - /lib/my-venue/create-site
    - /lib/my-venue/setup/site-access
    - /lib/my-venue/setup/checkout-settings
post_install:                  # in order, after EVERY install of the package
  - function: /lib/my-venue/setup/site-access
  - function: /lib/my-venue/setup/checkout-settings
    input: { origin: '{env:SITE_URL:-}' }
  - function: /lib/my-venue/create-site     # the first site
    input:
      story: '{env:STUDIO_STORY:-/my-venue}'
      series: '{env:VENUE_SERIES:-my-venue}'
      title: '{env:SITE_TITLE:-}'
      blueprint: my-venue
      site_origin: '{env:PREVIEW_SERVER:-http://localhost:3131}'
      store:
        mode: own
        path: '{env:STUDIO_STORE_PATH:-}'
        title: My Venue
        currency: CHF
        country_code: CH
        settings: { prices_include_tax: true, locales: [en, de, fr, it], default_locale: en }
```

`{env:NAME:-default}` is replaced with the project's variable at install time.

- The platform sets `STUDIO_STORY`, `SITE_TITLE` (the title chosen in the
  dialog), `PREVIEW_SERVER` and `SITE_URL`.
- Your own variables come from `env` in `template.yaml`, or from the instance's
  `series_env` / `store_env`.

## A function

`.node.yaml`:

```yaml
node_type: raisin:Function
properties:
  name: my-venue-create-site
  title: "My venue: create a site"
  description: What it does, that it is idempotent, and who may run it.
  enabled: true
  language: javascript
  execution_mode: async
  entry_file: index.js:handler
  version: 1
  input_schema:
    type: object
    additionalProperties: true
    required: [story, series]
    properties:
      story: { type: string }
      series: { type: string }
      title: { type: string }
      blueprint: { type: string }
      store: { type: object }
      site_origin: { type: string }
      adopt: { type: boolean }
      dry_run: { type: boolean }
  resource_limits:
    timeout_ms: 290000         # create-site may take up to ~290 s; hooks 30000
```

`index.js` uses the engine API that functions get:

- `raisin.sql.query(sql, params)`
- `raisin.nodes.get(ws, path)`, `raisin.nodes.create(...)`,
  `raisin.nodes.updateProperty(...)`
- `raisin.functions.call(path, input)`
- `raisin.context` (`caller`, `repo_id`)

```js
const STAFF = ['studio_admin', 'studio_editor'];

/** The system (post_install, the platform) or Studio staff; never anonymous, never a nested anonymous call. */
function callerAllowed() {
  const c = typeof raisin !== 'undefined' && raisin.context ? raisin.context.caller : undefined;
  if (!c || typeof c !== 'object' || c.anonymous) return false;
  if (c.is_system === true || c.is_system_admin === true) return true;
  return (Array.isArray(c.roles) ? c.roles : []).some((r) => STAFF.includes(r));
}

const refuse = (reason, detail) => ({ success: false, reason, detail: detail || reason });

export async function handler(input) {
  if (!callerAllowed()) throw new Error('forbidden: only the system or Studio staff may run this');
  // ...validate input, then plan, then write
}
```

## The create-site contract (the platform depends on it)

**Input:**

```
{ story: "/<slug>", series, title, series_title?, blueprint,
  store: { mode: own|shared|none, path?, title?, currency?, country_code?, settings? },
  site_origin, adopt?, dry_run? }
```

**Output:**

- success: `{ success: true, created, story, series_path?, store_path?, warnings: [], note? }`
- refusal: `{ success: false, reason, detail }`

Rules:

1. **Validate before reading anything.**
   - `story` matches `^/[a-z0-9][a-z0-9-]{1,62}$`.
   - `series` matches `^[a-z0-9][a-z0-9-]{0,62}$`.
   - `site_origin` is https, or http on localhost.
   - Refuse anything else with `refuse(...)`.
2. **Idempotent per site.**
   - When a site is complete, put a marker on its root, for example
     `my_venue_site: { blueprint, series, store_path, completed: true }`.
   - A call for a completed site returns `created: false` and writes nothing,
     except adding a new `site_origin` to the checkout settings. A custom domain
     is just one more call.
   - A call after a failure resumes: it creates what is missing and keeps what
     exists.
3. **Copy, then rewrite.**
   - Copy the blueprint trees to the site's paths (COPY TREE keeps
     translations and child order):
     - `events:<story>/...`
     - `ticketing:/<series>-...`
     - `catalog:/<series>-...`
     - `commerce:/membership/<series>-...`
   - Then rewrite every path, reference and key inside the copies from the
     blueprint to the site. Keep the rewrite rules pure in `map.js`, so they
     can be tested.
   - Status: copies of draft/archived blueprint nodes get their real status
     (the blueprint can store it as `blueprint_status`).
   - Dates: move demo dates to the near future.
4. **A target that exists is kept as it is.** Never overwrite what an editor
   or another site chose. Two sites never share a node, a store (unless
   `mode: shared`) or a membership key.
5. **The store.**
   - `own`: create it if missing, with the blueprint's payment methods.
   - `shared`: bind an existing store under `/stores/`.
   - `none`: no store.
   - Then offer the site's ticket pools and products in it.
6. **Nothing is published.** The site reads the working branch with its key,
   unless your template reads `publish` (`live_branch`); then publish through
   Studio's publish flow.
7. `dry_run: true` plans and writes nothing. It is your best debugging tool.
8. A Studio verb that refuses must make the function **throw**, so the
   install fails visibly and the next install retries. Expected states go in
   `warnings`.

Declare the verb in `template.yaml` so every new project of the org gets its own
site (omit `instance` and the org has one site of this template):

```yaml
studio:
  story_path: /my-venue              # = the post_install default story
  instance:
    function: my-venue-create-site   # the function's `name`
    path: /lib/my-venue/create-site  # its path; its post_install entry is the base input
    default_series: my-venue         # = the post_install default series
    series_env: VENUE_SERIES         # set on every further project
    store_env: STUDIO_STORE_PATH     # set when the person picks a shared store
```

## Setup hooks

Small, single-purpose and idempotent, and allowed to run for the system only
(or for staff). Typical ones:

- **site-access:** the `default_roles` a buyer's new account gets (for example
  `authenticated_user`, `studio_ticket_buyer`, `studio_member`).
  - Write a FIXED list from the code, never from input.
  - Write it only while the repository states none.
  - Never write `allow_registration`. That is the org's decision; report it
    in `warnings`.
- **checkout-settings:** add the site origin to
  `apps:/local/checkout-settings/default` `allowed_origins`.
  - Only add, never remove.
  - https only (http on localhost).
- **public-assets / email-redirects / ...:** the same pattern. Read, compute
  what is missing, write only that, and report.

Return `{ success: true, warnings: [...] }`. Throw only for a real failure: a
thrown error fails the template install and shows on the project page.

If something cannot be done in this environment (for example a workspace that
can't be read), add a warning and return. A hook that fails on every install for
a reason no retry fixes blocks the org.

## Site key roles (optional)

If the site calls verbs of your package (a booking, a quote form), ship a role
in the package that may execute only those verbs, for example
`my_venue_site_verbs`. List it in `template.yaml`:

```yaml
studio:
  package: my-venue
  site_key_roles: [my_venue_site_verbs]
```

`admin` and Studio staff roles are refused. The site's key writes nothing
itself: buyers write with their own token, and staff in Studio.

## Prove it offline: scripts/install-hooks.test.mjs

Run the hooks and `create-site` against an in-memory fake of `raisin.sql`,
`raisin.nodes` and `raisin.functions`, loaded with the package's real
`content/`. Prove these four things:

1. The manifest's `post_install` input builds the demo on a fresh install.
2. A second run writes nothing.
3. A second site (another story and series) sits beside the first and shares
   no node or key.
4. A value an editor changed is not overwritten.

Add `node --test scripts/install-hooks.test.mjs` to the pipeline before
`maravilla package deploy`.

## Going live

1. Push to `main` of the template repository (it is itself a project, so its
   pipeline deploys it). Check the package node's `post_install_results` in
   Studio.
2. Tag `template-vX.Y.Z`, then submit it as a version of your listing in the
   partner portal (Templates).
3. Create a test project from it. The install waits for the package at the
   copied version, then calls `create-site` for the project's own site.
