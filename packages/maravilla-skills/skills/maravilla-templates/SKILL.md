---
name: maravilla-templates
description: "Turn a Maravilla Cloud site into a template your organization offers under “New project”: repository layout, the build pipeline, the raisin-package (blueprint, the create-site verb, idempotent post_install hooks, offline hook tests), `.maravilla/template.yaml` (the Studio requirements), tagging a release, and listing it privately in the partner portal (texts in en/de/fr/it, highlights, modules, submitting a version from the repository). Use when someone wants to make, check, update or publish a project template, starter, blueprint or “app” for their organization."
---

# Maravilla templates

A **template** is a repository in your organization's git on Maravilla that you
list in the **partner portal** (Templates). A **private** listing appears under
**New project** in your own organization, its sandboxes and the client
organizations you manage. It is free, and nothing is checked or reviewed. Every
time someone there picks it:

1. the project and its empty repository are created;
2. for a Studio template, the project is connected to the org's Studio (Studio
   is switched on if needed), and gets its site key, preview secret and deploy
   token;
3. the versions are checked (`min_studio`, `min_raisindb`);
4. the repository at the published commit is copied into the project as one
   commit on `main`. That push runs the template's own pipeline: `maravilla
   package deploy` installs `raisin-package/`, its `post_install` hooks run, and
   `create-site` makes this project's own site.

One listing gives as many projects as the org needs. Each project gets its own
site when `template.yaml` declares `studio.instance`; without it the org has one
site of the template. A template is a starting point, not a dependency: projects
keep their code when you publish a new version, and they see "Update
available".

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

### 3. Write `.maravilla/template.yaml` (Studio templates)

This file tells the platform how to install the template. It is read at the
commit you publish. Texts, images and modules are not in it; they are the
listing's, edited in the portal. Only `studio` is read:

```yaml
studio:
  site_template: connected     # always `connected`
  story_path: /my-venue        # the story your post_install creates (the org's first site)
  live_branch: publish         # what visitors read: publish or main
  min_raisindb: 0.7.31         # required
  min_studio: 0.4.307          # required
  commerce: true               # the site sells: offers "Let buyers create an account"
  package: my-venue            # the raisin-package manifest `name`; never a Maravilla template's
  plan_modules: [ticketing]    # content, events, events_full, ticketing, seating, groups, shop, pos
  instance:                    # every project its own site (omit: one site per org)
    function: my-venue-create-site
    path: /lib/my-venue/create-site
    default_series: my-venue
    series_env: VENUE_SERIES
    store_env: STUDIO_STORE_PATH
  # site_key_roles: [my_venue_site_verbs]   # roles YOUR package ships for the site key
```

The publish step refuses a file that breaks a rule and names it:

- a missing `studio` section, `min_raisindb` or `min_studio`;
- `site_template` other than `connected`;
- an unknown `plan_modules` value;
- `site_key_roles` with `admin` or Studio staff roles, or without `package`;
- a `package` name a Maravilla template uses.

A Luat app (no Studio) needs no file.

Your own project variables are not set from the file yet. Read them with a
default in code and in `post_install` (`{env:NAME:-default}`); the platform sets
`STUDIO_STORY`, `SITE_TITLE`, `SITE_URL`, `PREVIEW_SERVER` and the instance's
`series_env` / `store_env`.

### 4. Release

```bash
git add -A && git commit -m "Template v1.0.0"
git tag template-v1.0.0
git push origin main --tags
```

Bump `version` in `raisin-package/manifest.yaml` with every release that
changes the package. `.maravilla/template.yaml` must be in the tagged commit.

### 5. List it in the partner portal

1. Open **Templates** in the partner portal. You need your Maravilla account
   connected, and it must be an owner or admin of your partner organization.
2. The first time, accept the Publisher Terms.
3. Create a **private listing**:
   - a slug;
   - kind (Studio site or app) and category;
   - a title, a one-sentence description and a long description (Markdown),
     with English required and German, French and Italian optional;
   - 3 to 5 highlights;
   - the Studio modules the template needs.

   Write the texts with the person. Ask what the site is for, write it in their
   voice, and offer the translations.
4. On the listing, **submit a version**:
   - choose the repository;
   - give the tag (`template-v1.0.0`) or a full commit id;
   - give a version number (`1.0.0`) and one line on what it contains.

   A private version is live at once.
5. For a new release: tag it, then submit a version with the new tag and a
   higher number.

### 6. Try it

Create a new project from it under **New project** in your organization. The
project page shows each install step: Studio, versions, env, copy, package
(waiting for the first pipeline run and its `post_install` results) and site.
If a step fails, fix the cause in the template, tag a new release, submit it as
a new version, and press **Retry** on the test project.

## Checklist before publishing

- [ ] The pipeline deploys from a clean clone, and `webhook.deploy: true` is set.
- [ ] No secrets, `.env` files or org-specific values are in the repository.
- [ ] The package `version` is bumped, and the hooks are idempotent (run them twice).
- [ ] `.maravilla/template.yaml` (`studio` section) is committed, and the release is a pushed `template-vX.Y.Z` tag.
- [ ] `node --test scripts/install-hooks.test.mjs` passes (fresh install, second run, second site).
- [ ] The listing's title, description, long description and highlights are written (English required; offer de, fr, it).
- [ ] `story_path` matches what `post_install` creates.
