---
name: maravilla-templates
description: "Turn a Maravilla Cloud site into a template your organization offers under “New project”: repository layout, the build pipeline, the raisin-package (blueprint, the create-site verb, idempotent post_install hooks, offline hook tests), the `.maravilla/template.yaml` entry (titles and descriptions in en/de/fr/it, preview images, env, Studio requirements), tagging a release and choosing it in the console (Organization settings → Templates). Use when someone wants to make, check, update or publish a project template, starter, blueprint or “app” for their organization."
---

# Maravilla templates

A **template** is a git repository in your organization's git on Maravilla. You
add its entry in the console under **Organization settings → Templates**, and from
then on your organization's **New project** dialog offers it. Only your
organization sees it. Picking it:

1. creates the project and its empty repository;
2. for a `studio` template, connects the project to the org's Studio (Studio is
   switched on if needed) and issues the site's key, preview secret and deploy
   token;
3. writes the template's `env` into the project;
4. checks the versions (`min_studio`, `min_raisindb`);
5. copies the repository at the pinned `ref` into the project as one commit on
   `main`. That push runs the template's own pipeline. The pipeline's
   `maravilla package deploy` installs `raisin-package/`, and the package's
   `post_install` hooks run in the org's RaisinDB.

A template is a starting point, not a dependency. Projects created earlier keep
their code when you release a new version.

## Your job, in order

Work through these steps with the person. Do each step yourself where you can,
and say what you changed. Never invent their content: ask for the titles,
descriptions and pictures.

### 1. Make the repository deploy on its own

- `.maravilla/pipeline/build.yml` builds, checks and deploys on every push to
  `main`. It needs:
  - `on: { push: { branches: [main] }, manual: true }`
  - `webhook: { deploy: true }`. Without it the build is green and nothing is
    released.
  - for a Studio template: `maravilla package deploy raisin-package --mode skip`
    after `maravilla build` and `maravilla check`. `skip` keeps what editors
    changed in Studio. It authenticates with `MARAVILLA_DEPLOY_TOKEN`, which
    the platform provides.
- Nothing in the repository may be specific to the org that built it:
  - no `.env`, secrets, API keys or hard-coded domains;
  - no story path, store or series written into code. Read them from the
    environment (`STUDIO_STORY`, your own `*_SERIES` variable).
- Test from a clean clone: `npm ci && maravilla build && maravilla check`.

Minimal pipeline (Luat app with a package):

```yaml
name: build-and-deploy
image: node:22
on:
  push:
    branches: [main]
  manual: true
webhook:
  deploy: true
jobs:
  build:
    cache:
      key: "npm-{{ hash('package-lock.json') }}"
      restore_keys: [npm-]
      paths: [.npm]
    commands:
      - npm install -g @maravilla-labs/cli@latest
      - npm ci --cache .npm --prefer-offline
      - maravilla build
      - maravilla check
      - maravilla package deploy raisin-package --mode skip
    artifacts:
      paths: [build/]
```

### 2. The package: blueprint, create-site, post_install (Studio templates)

**Read `references/package.md` before writing any of this.** It is the shape
of Maravilla's own templates, and the platform calls your package exactly as
it calls theirs:

- The demo content is a **blueprint** in the package (`*/blueprints/<template>/<bp>/...`).
  It is never published or sold.
- The **`create-site` verb** stamps one site from the blueprint: it copies and
  rewrites paths and keys, sets up the store, and adds the checkout origin. It
  is idempotent per site, has `dry_run`, and runs for the system or Studio
  staff only.
- **`post_install`** runs the setup hooks (`default_roles`, checkout origins),
  then `create-site` for the first site. It runs after EVERY install, so
  everything must be idempotent.
- `template.yaml` `studio.instance` lets every further project get its own site.
  The platform calls the same verb, with that project's story, series and
  store.
- `scripts/install-hooks.test.mjs` proves all of it offline:
  - a fresh install builds the demo;
  - a second run writes nothing;
  - a second site shares nothing with the first;
  - an editor's change survives.

  Run it in the pipeline.

When the person has an existing site, turn its content into the blueprint.
Do not write a seed script.

### 3. Write `.maravilla/template.yaml`

This is the template's entry. Commit it in the repository; the console reads it
at the release tag chosen. All four languages are required for `title` and
`description`.

```yaml
id: venue                      # stable; lowercase, digits, _ or -; max 40; never reuse
kind: studio                   # studio (runs on the org's Studio) | luat (any app)
title: { en: Venue, de: Veranstaltungsort, fr: Lieu, it: Luogo }
description:
  en: Website for a venue with program, tickets and a shop.
  de: Website für einen Veranstaltungsort mit Programm, Tickets und Shop.
  fr: Site pour un lieu avec programme, billets et boutique.
  it: Sito per un luogo con programma, biglietti e negozio.
category: events
# no `source`: it is the repository and release tag chosen in the console
studio:                        # kind: studio only
  site_template: connected     # always `connected` for a git template
  story_path: /my-venue        # the story your post_install creates (the org's first site)
  live_branch: publish         # what visitors read: publish (default for templates) or main
  min_raisindb: 0.7.31         # required
  min_studio: 0.4.307          # required
  commerce: true               # the site sells: offers "Let buyers create an account"
  package: my-venue            # manifest `name`; required with site_key_roles
  plan_modules: [ticketing]    # content, events, events_full, ticketing, seating, groups, shop, pos
  # site_key_roles: [my_venue_site_verbs]   # roles YOUR package ships for the site key
  # instance:                  # several sites per org; omit = one site per org
  #   function: my-venue-create-site
  #   path: /lib/my-venue/create-site
  #   default_series: my-venue
  #   series_env: VENUE_SERIES
env:                           # project variables the template needs
  - key: VENUE_SERIES
    value: my-venue
    description: Shown in the console
  - key: VENUE_WEBHOOK_SECRET
    generate: secret           # a random 64-hex secret per project
previews:                      # https:// images; the first one is the card picture
  - url: https://<your-site>/previews/home.png
    alt: { en: Home page, de: Startseite, fr: Page d'accueil, it: Pagina iniziale }
  - url: https://<your-site>/previews/tickets.png
    alt: { en: Ticket shop, de: Ticketshop, fr: Billetterie, it: Biglietteria }
```

What the console refuses, and why:

- A repository outside your organization's git. Only your org's own
  repositories are offered.
- A branch instead of a release tag. Every new project would get whatever the
  branch holds that day.
- A missing language, an unknown `plan_modules` value, an env key that is not
  `A-Z0-9_`.
- Variables the platform sets itself:
  - `RAISINDB_*`
  - `SITE_DOMAIN`, `SITE_URL`, `PREVIEW_SERVER`
  - `MARAVILLA_*`
  - `STUDIO_STORY`, `STUDIO_PREVIEW_SECRET`, `STUDIO_LIVE_BRANCH`, `STUDIO_BUYER_SECRET`
- `site_key_roles` with `admin` or `studio_*` staff roles.
- `commercial` (price). Paid templates are not available yet.
- Preview URLs that are not `https://`.
- A `package` name that a Maravilla template already uses.

`source`, `visibility` and `publisher` are ignored. An org template is always
visible only to its org, and it comes from the repository and tag chosen.

**Preview images.** Take screenshots of the running demo site, 16:9, at least
1600×900, home page first. Host them where they stay reachable over https; the
demo site's own `static/previews/` is a good place. Write a real `alt` text per
language.

**Descriptions.** One sentence, saying what the site is for and what it
includes. Write it in the person's voice, then translate it into the other
three languages. Ask them to check any language they read.

### 4. Release

```bash
git add -A && git commit -m "Template v1.0.0"
git tag template-v1.0.0
git push origin main --tags
```

Bump `version` in `raisin-package/manifest.yaml` with every release that
changes the package. `template.yaml` must be committed in the tagged commit,
because the console reads it at that tag.

### 5. Choose it in the console

1. Go to **Organization settings → Templates → Add template**. This needs
   module management rights in the org.
2. Choose the repository, then the release tag.
3. The console reads `.maravilla/template.yaml` at that tag and shows the card
   as it will appear under “New project”, or the first rule it breaks.
4. Press **Publish**.

The template's id becomes `@<org-handle>/<id>`. To ship a new version, tag a
new release and use **Update** on the template to choose the new tag. The `id`
cannot change.

### 6. Try it

Create a new project from it under **New project** in the org. The project page
shows each install step: Studio, versions, env, copy, package (waiting for the
first pipeline run and its `post_install` results) and site. If a step fails,
fix the cause in the template, release a new tag, choose it with **Update**,
and press **Retry** on the test project. Before the copy, Retry takes the
template's current tag.

## Checklist before saving

- [ ] The pipeline deploys from a clean clone, and `webhook.deploy: true` is set.
- [ ] No secrets, `.env` files or org-specific values are in the repository.
- [ ] The package `version` is bumped, and the hooks are idempotent (run them twice).
- [ ] `.maravilla/template.yaml` is committed, and the release is a pushed `template-vX.Y.Z` tag.
- [ ] `node --test scripts/install-hooks.test.mjs` passes (fresh install, second run, second site).
- [ ] Title and description exist in en, de, fr and it.
- [ ] Preview images are https, 16:9, and have alt text.
- [ ] `story_path` matches what `post_install` creates.
