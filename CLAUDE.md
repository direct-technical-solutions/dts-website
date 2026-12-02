# <site name>

What this file is: what is true of this project alone, loaded only in this repository; the
shared rules are in `~/.claude/CLAUDE.md`; "the user" is the person Claude works with.
Belongs here: rules, how the user and Claude work in this project, and a short entry per
command. Not here: how a tool works inside (its own header comment, or `docs/TOOLS.md`),
history, or anything already in a plan or record. Claude checks this before adding to the file.

*Created from `dts-site-starter`. Every line marked "To fill in" is answered when the site is
created (the DTS Operations Handbook, chapter 7, "Starting a new site"), and the marker removed.*

## About

To fill in: whose site it is, what it is for, and where it is hosted.

## Handbook

- Follows: the DTS Operations Handbook, version: to fill in.
- Type: to fill in (chapter 1's classification: who manages it, what kind of site, who hosts it).
- Exceptions (each with its reason and date in `records/exceptions.md`): to fill in, or "none".
- Status against the site standard (chapter 12): `records/status.md`, started once the site is
  deployed (chapter 7, step 6) and then held complete by `bin/check`; the expected plugin set:
  `records/plugin-set.md`.

## Terms

The places code passes through, in order:

- **Dev site:** the local fresh WordPress (`bin/dev-site`), and its tests on every pull
  request. Where changes are tried out before they reach `main`.
- **`main`:** the repository's accepted code: every change there has passed all checks. Merging
  into `main` makes nothing public by itself.
- **Staging:** the staging site at the host, if the site has one (to fill in), running `main`'s
  code with test content; where the next live deploy is staged.
- **Live:** the public site visitors see. It gets the same `main` code as staging, never a copy
  of staging's files; each site keeps its own content.

## Where things are

- **The tools** (`dts-site-tools`): installed by Composer from `composer.lock` into
  `vendor/dts/site-tools/`, their commands into `bin/` (both ignored by git; the install command
  is in the [tools' `README.md`](https://github.com/direct-technical-solutions/dts-site-tools#using-them-in-a-site),
  the pinned version's copy is in `vendor/dts/site-tools/README.md`, and it runs after a fresh
  clone and after each change to `composer.lock`). Paths such as `tools/…`, `tests/e2e/`,
  `tests/scenario/` and `docs/TOOLS.md` name files there. A change to them is made in the tools'
  own repository, never in `vendor/`.
- `site.json`: the site's facts the tools read (its slug, theme, test pages and where `bin/deploy`
  copies to); no secrets. Its fields are explained in the tools' `tools/site-settings.md`.
- `site-packages/`: the downloaded plugins, pinned by Composer.
- `themes/<theme>/`: the site's child theme of Twenty Twenty-Five. Two kinds of files: the site
  layer (listed in the tools' `tools/site-layer-files.txt`, plus the site's own pictures in
  `assets/images/`; `grain.png` there is shared), which is this site's own; and the shared theme
  files, copied from `dts-site-starter`, whose theme is their master copy. A change to a shared
  file is made in the
  starter first, then copied here by hand, checked, tested and deployed.
- `config/`: the contact form (Contact Form 7) the dev site builds, and its messages.
- `tests/dev-content/`: the dev site's test pages' text; `tests/browser/`: the site's own browser
  tests, if any; `tests/checks/`: the site's own extra checks, if any.
- `records/`: the site's records (`records/README.md`).
- The guides, in `docs/`: `STARTING_A_SITE.md` (followed first, when the site is new),
  `GITHUB_SETTINGS.md`, `DEVELOPER_GUIDE.md` and `FIRST_CONTENT.md`.
- `docs/ROUTINES.md`: the recurring care of the site, the same for every DTS site; each site
  detail it links is a heading in `docs/SITE_SPECIFIC_ROUTINES.md`, and `bin/check` keeps the two
  in step.

## Commands

What each command checks or does, in full: `docs/TOOLS.md`. The scripts need Docker and `jq`
(`bin/deploy` also `git`, `gh`, `rsync`, `ssh`, `curl`, `flock`); they read the site's facts from
`site.json`. Ports: the dev site on 10102 and its mail inbox on 10103 (`.env`), the same for
every site, so one dev site runs at a time.

- `bin/dev-site`: builds the dev site from nothing (an empty database each run).
- `bin/test`: the scenario checks and the browser tests against the dev site.
- `bin/check`: every static check, in pinned containers.
- `bin/deploy staging|live`: run by the user, the only way code reaches staging and live.
- `bin/site-check <address>`: every published page answers with the child theme active.
- `bin/accessibility-scan <address>`: axe and alt text on every page; monthly against live.
- `bin/tools-pin`: writes the site's three workflows for the tools release `composer.lock`
  installs; run after each tools update, on its branch.
- `bin/screenshots previews|baseline|compare`: a before/after check of the look with real
  content, for restyling; local only, never a gate.
- `bin/versions-check`: the dev site's pinned parent theme against WordPress.org, and
  Dependabot's plugin updates; run weekly by `versions.yml`.
- `docker compose stop` / `start` keep the dev site; `docker compose down -v` deletes its data,
  and Claude runs it only when the user asks.

## Testing

- **Before a commit that touches the theme, a plugin or the site's settings,** Claude runs
  `bin/check` and the browser tests of the part changed; the full `bin/test` runs on GitHub for
  every pull request.
- A new test is shown to fail on a planted fault before it counts as working.
- Tests share one dev site and run in parallel: a test that changes something shared (a setting,
  a plugin, the theme, the admin account) runs in a serial group or as a scenario check.

## Framework

- WordPress: PHP follows the WordPress Coding Standards (tabs, `snake_case`, the shared theme
  code's prefix `dtstheme` and text domain `dts-theme`), as `phpcs.xml.dist` enforces.

## Coding standards by language

@~/.claude/TYPESCRIPT_STANDARDS.md

- **PHP** (the theme): the WordPress Coding Standards, as `phpcs.xml.dist` enforces them.
- **The theme's JavaScript:** `~/.claude/TYPESCRIPT_STANDARDS.md`, type-checked and linted by
  `bin/check`. Browser tests are held to clarity: every failure message names what failed.
- **CSS:** Stylelint in `bin/check`.
- **Bash** (`tests/checks/`, `tests/dev-setup.sh`, if any): ShellCheck in `bin/check`.

## Project rules

- **Commit and push are separate decisions of the user.** "commit" means a local commit on a
  branch after the review gate; only on "push" does Claude push the branch, open a pull request,
  wait for its checks and merge. `main` is protected on GitHub (the checks required, no
  force-push), so it never receives commits directly.
- **Pull requests merge by squash;** the pull request's title and description are the squash
  message (the global `PULL_REQUESTS.md`).
- **Git versions only an allow-list.** `.gitignore` ignores everything and allows back only the
  paths listed in it. A new path is versioned only by adding it there, with the user's approval.
- **Before every commit, Claude lists the staged files** and checks that none is a
  `wp-config.php`, a `.sql`/`.sql.gz`, an archive, a log or an export.
- **Theme code never hardcodes the domain.** It asks WordPress for addresses (`home_url()`,
  `get_theme_file_uri()` and similar), so the same theme runs on the dev site, staging and live.
