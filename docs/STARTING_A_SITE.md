# Starting a new site

This guide takes a new site from "Use this template" to a repository whose checks all pass,
ready for the site's own look and content.

It is the detailed version of steps 3 and 4 of "Starting a new site" in chapter 7 of the DTS
Operations Handbook. The handbook has the whole job in order, from classifying the site to its care after launch.

**Who does what.** Steps marked **(developer)** need a person, on GitHub or in a browser.
Claude can do the other steps, asking the developer before each change, as the project's
`CLAUDE.md` says.

## Before starting

- The site's type is decided (handbook chapter 1).
- The webmaster address exists, and the customer's accounts are created on it (chapter 3).
- The computer has Docker, `jq`, `git` and `gh`. Deploying later also needs `rsync`, `ssh`,
  `curl` and `flock`.

## 1. Create the repository

1. **(developer)** On GitHub, open `dts-site-starter` and choose **Use this template**, then
   **Create a new repository**:
   - Owner: `direct-technical-solutions`.
   - Name: lowercase, for example `smith-plumbing`.
   - "Include all branches": leave it off.

   The new repository starts with a single commit. None of the starter's history comes with it.
2. **(developer)** Clone the repository into its own folder, and start a new Claude session in
   that folder. Each project has its own session.
3. Write down which starter the site came from, in a new file `records/starter.md`:

   ```markdown
   # Starter version

   Created from dts-site-starter v<version> (commit <commit>) on <date>.
   ```

   - The version is the starter's newest tag.
   - The commit is the starter's `main` at that moment. It can be newer than the tag.
   - This command shows both:
     `git ls-remote https://github.com/direct-technical-solutions/dts-site-starter main 'refs/tags/*'`

## 2. Give the site its own names

Change these from the starter's names to the site's:

| File | What to change |
|---|---|
| `site.json` | `slug`: the site's short name, in lowercase letters, digits and hyphens. It names the dev site and its storage in Docker. |
| `site.json` | `devSiteTitle`: the dev site's title, shown in its browser tab and admin. |
| `site.json` | `theme`: the theme folder's new name. |
| `site.json` | `namesSharedCodeMustNotUse`: the site's own names and its host's. `bin/check` fails if any of them appears in the shared code. |
| `themes/dts-starter/` | Rename the folder to the `theme` name. |
| `tests/dev-content/home.html` | The theme folder's name in the picture's address (`/wp-content/themes/dts-starter/…`). |
| The theme's `style.css` | `Theme Name` and `Description`. Leave `Text Domain` as `dts-theme`: it is the same in every site, so a shared change can be copied without renaming anything. |
| `CLAUDE.md` and `README.md` | The title. Rewrite the README so it describes the site, not the starter. |

Every `site.json` field is explained in the tools' `tools/site-settings.md`.

## 3. Answer the "to fill in" lines

`CLAUDE.md`, `docs/SITE_SPECIFIC_ROUTINES.md` and `records/README.md` have lines marked "to fill
in". Answer each one and remove the marker. This command finds them all:

```sh
grep -ni "to fill in" CLAUDE.md docs/SITE_SPECIFIC_ROUTINES.md records/README.md
```

If a line cannot be answered yet (for example, the host is not chosen), leave the marker and add
what it is waiting for.

## 4. Install the tools and build the dev site

1. Install the tools with the command in the
   [tools' `README.md`](https://github.com/direct-technical-solutions/dts-site-tools#using-them-in-a-site).
   Run it again after every change to `composer.lock`. The version this site pins is in
   `vendor/dts/site-tools/README.md` once installed.
2. Run `bin/dev-site`. It builds the dev site from nothing. The first time, it also creates
   `.env`, the dev site's settings with random passwords. `.env` is never committed.
   - Dev site: http://localhost:10102
   - Mail inbox: http://localhost:10103

   Every site uses these same ports, because only one dev site runs at a time. If another site's
   dev site is running, `bin/dev-site` stops and shows the command that stops the other one
   (`docker compose -p <slug>-dev stop`, which keeps its data).
3. Run `bin/check` and `bin/test`. Everything must pass before anything else changes. Then any
   later failure comes from the new site's own changes, not from the starter.
4. Put the work so far on a branch, open a pull request, and merge it once both checks pass.

## 5. Set up the repository on GitHub

"Use this template" copies only the files, none of the settings. `docs/GITHUB_SETTINGS.md` lists
the settings and how to set and check them:

1. Claude sets them with `gh`, after the developer's yes (part 1). The branch protection comes
   last, after the pull request in step 4 has run its checks.
2. Claude reads every setting back from GitHub and shows a table, each setting passed or failed
   (part 2). A failed one is set again until every row passes.
3. Claude tries to push an empty commit straight into `main`, which GitHub must refuse (part 3).

The same file has a checklist for looking at the settings on GitHub's website, for anyone who
wants to see them.

## 6. Make it the site's own

The theme has two kinds of files.

**The site layer** belongs to this site. Make each file the site's own:

| File | What it holds |
|---|---|
| `theme.json` | The colors, fonts and spacing. Change their values; keep its page templates, template parts and the design tokens the shared stylesheets read (each name stays, only its value changes). |
| `style.css` | The theme's name and description (step 2). Raise its `Version` with every change to `patterns/`, or staging and live can show the old patterns for up to 30 minutes. |
| `parts/header.html`, `parts/footer.html`, `parts/call-to-action.html` | The header, the footer and the call to action. |
| `patterns/site-logo.php`, and the logo and the site's own pictures in `assets/images/` (`grain.png` there is shared) | The logo and the site's other pictures. |
| `site-facts.json` | The site's facts: old addresses to redirect, the organization's type, the towns it serves, and outside sources the pages may load. Each entry has a `reason`. |
| `includes/site-text.php` | The link example in the editing guide in the admin. |

The tools keep this list in `tools/site-layer-files.txt`.

When the colors change, check the contrast of every pair of colors the theme puts together, as
the table in the starter's README does. Text needs at least 4.5:1, buttons and focus rings 3:1.

**The shared theme files** are everything else in the theme. Do not change them here. Make the
change in `dts-site-starter` first, then copy it into each site that wants it.

Then:
- Replace the dev site's test pages with the site's own: their text in `tests/dev-content/`, their
  list in `site.json`'s `testPages`.
- Change the contact form in `config/` if the site needs other fields. The shared tests need
  required fields "Your name" and "Your email", a "Send" button, every other field optional, and a
  mail that names the sender's name and address.

## 7. The host and the first deploy

**(developer)** Create the site at its host (handbook chapter 7, step 5, and chapter 2), with a
staging site if it has one, and set up the place where the content is built, as
`docs/FIRST_CONTENT.md` step 4 says for the site's case: a new address (the future live site,
behind a password) or a site replacing one already live (a temporary preview). That step adds the
`deploy` section to `site.json` and deploys.

## 8. The real content and the launch

Build the real content and launch the site as `docs/FIRST_CONTENT.md` describes. Its last part
finishes chapter 7's step 6: the uptime monitor, the activity log, the monthly routine, the
backups, and the status sheet `records/status.md`. From then on `bin/check` makes sure the status
sheet stays complete.
