# Changelog

What changed in each release of the starter, for the person creating a site from it and for a
site carrying a change to the shared theme files over by hand. A site made from the starter keeps
no link to it, so each entry names the files a site would copy (the shared theme files) or
change (its own copy of a file it started from). The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/), where below 1.0 a minor version may change what a
site has to do.

## [0.3.1] - 2026-11-30

The tools 0.8.1, and two shared comments that named the starter's light look.

**Raise the tools** to 0.8.1 as `docs/DEVELOPER_GUIDE.md`'s "A pin can be raised by hand" says:
the version in `composer.json`, `composer update dts/site-tools`, then `bin/tools-pin` and
`bin/dev-site`. Nothing else in the site has to change.

**Copy:** the shared theme files `assets/css/components/site-header.css` and `site-carousel.css`
(comments only). The theme's `Version` stays: no pattern changed.

### Changed

- The tools are 0.8.1, and the workflows call 0.8.1. A first deploy whose page check fails now
  says what comes next (activate the theme and the plugins named as new, then run it again);
  a site without a contact form passes `bin/test`, the form's tests left out and named; and
  `bin/dev-site` names a missing form mail or messages file, where before the form got an empty
  mail setting or the build stopped without saying why.
- The comments in `site-header.css` and `site-carousel.css` name no color, since a site's look
  may be dark. The scrollbar comment names the palette's `accent-6` thumb on its `accent-5`
  track, which a site keeps at least 3:1 apart (4.60:1 on the starter).

## [0.3.0] - 2026-11-30

The starter read as a whole before the first site is created from it. A site carrying this over
by hand does it in this order.

**First:** raise the tools to 0.8.0, and with them rename `config/booking-form.txt`,
`booking-form-mail.json` and `booking-form-messages.json` to `config/contact-form*` and the test
page's shortcode title to `[contact-form-7 title="Contact form"]` (the tools' 0.8.0 entry);
until then `bin/dev-site` and `bin/test` refuse.

**Copy:** the shared theme files this release changes: `functions.php`; the nine new files in
`includes/` (`assets.php`, `carousels.php`, `contact-form.php`, `editing-guide.php`, `embeds.php`,
`menu.php`, `privacy-link.php`, `site-facts-handlers.php`, `video-players.php`);
`includes/class-dtstheme-site-facts.php`, `includes/enum-dtstheme-carousel-scan.php` and
`includes/video-facade.php`; the stylesheets `buttons.css`, `form.css`, `site-carousel.css`,
`site-cta.css`, `site-header.css`, `site-hero.css`, `texture.css` and `video-facade.css`;
`assets/js/video-pause.js`; `patterns/video-carousel.php`. Also `docs/ROUTINES.md`, the same for
every site.

**Change by hand:** the site's own `style.css` `Version` (a pattern changed); the heading
"Booking form" in its `docs/SITE_SPECIFIC_ROUTINES.md` to "Contact form" (`bin/check` keeps it in
step with ROUTINES' link); any of its own code that calls `dtstheme_page_has_booking_form()`,
now `dtstheme_page_has_contact_form()`.

**Not needed for an existing site:** the Composer names below matter only when a site is created.

**Guides:** `docs/STARTING_A_SITE.md`, `docs/DEVELOPER_GUIDE.md` and `docs/FIRST_CONTENT.md`
changed; a site that keeps copies of them copies them again.

### Changed

- The tools are 0.8.0: the form is the contact form (`config/contact-form*`, the Contact page's
  shortcode), and the workflows call 0.8.0.
- `functions.php` is split into one file per job in `includes/`; it keeps the constants the tools
  read or several files share, and the list of what it loads. No change in behavior: every
  function moved word for word, and each hook's callbacks run in their old order.
- `dtstheme_page_has_booking_form()` is now `dtstheme_page_has_contact_form()`; ROUTINES' monthly
  step is the "Contact form test", and SITE_SPECIFIC_ROUTINES' heading "Contact form".
- `composer.json` and `site-packages/composer.json` are named `dts/site` and `dts/site-packages`,
  names a site never changes: renaming them made the lock files out of date, which `bin/check`
  fails. `phpcs.xml.dist`'s ruleset is `dts-site`; `site-packages`' license is
  `GPL-2.0-or-later`.
- The theme's `Version` is 0.2.0, since the video carousel pattern changed.

### Fixed

- `STARTING_A_SITE.md`'s first deploy always went to staging, then live; for a site replacing
  one already live, that copied the new theme and plugins onto the old site. The host and first
  deploy now follow `FIRST_CONTENT.md`'s two cases, and the content comes after the host. A
  replacing site's preview is `deploy.live` until launch, so nothing points at the old site
  before then, and the launch is done in one sitting after a fresh backup. Staging comes first
  wherever there is one, and a first deploy's page check fails until the theme is activated.
- Renaming the theme folder broke the home test page's picture, since `home.html` names the
  folder; it joins step 2's rename table.
- The shared theme's comments described the first site's green and black look; they now describe
  the starter's, with every reason and measurement kept. The carousel examples are "Tutorials"
  and "Interviews", also in the pattern's description shown to editors.
- 0.2.0 said the comments no longer named the first site's pages; some still did (the video
  facade's measurements, `ROUTINES.md`'s stories), and this release removes them.
- `DEVELOPER_GUIDE.md` links the tools' install command and shows how to raise a plugin's pin in
  `site-packages/`; `README.md` and `STARTING_A_SITE.md` say to change `theme.json`'s values, not
  replace the file, and that `grain.png` is shared; `README.md`'s contrast ratios are recomputed
  (5.13, 7.60, 9.64); `CLAUDE.md` lists `bin/screenshots` and `bin/versions-check`.

## [0.2.0] - 2026-11-28

### Added

- Four guides in `docs/`: `STARTING_A_SITE.md` (from "Use this template" to a new site whose
  checks pass), `GITHUB_SETTINGS.md` (the repository's settings, how Claude sets them with `gh`,
  reads them back and tests the protection, and where to see them on GitHub's website),
  `DEVELOPER_GUIDE.md` (for a developer new to a site) and `FIRST_CONTENT.md` (a new site's real
  pages and photos, from planning to launch). A site made from 0.1.0 can copy all four.

### Changed

- The comments and documents no longer cite the first site's plans ("template plan T9", "plan
  D29"), which a new site does not have; each says its reason in plain words instead, or simply
  drops the reference. References to the old `docs/SITE_CHECKLIST.md`, which the starter never
  had, now name the handbook's chapter 12 item. The theme's comments also tell the first site's
  story without "the user" (who, in a new site, is that site's developer), name no page of the
  first site, and use American spelling. Comments only: no code changed. A site carrying
  this over copies the shared theme files and `docs/ROUTINES.md`, and makes the same changes by
  hand in its own `.github/dependabot.yml`, `site-packages/composer.json`, `phpstan.neon.dist` and
  `records/README.md`.
- `README.md`'s steps for starting a site moved into `docs/STARTING_A_SITE.md`; the README lists
  the guides instead.
- `CLAUDE.md` names the guides, and states the shared ports (10102 and 10103) instead of asking
  for a block of ports.
- The theme's `Version` is 0.1.1, since a comment in `patterns/` changed.

## [0.1.0] - 2026-11-27

### Added

- The starter as its own repository, from the first DTS site's `starter/` folder: the full child
  theme `themes/dts-starter/` (the shared theme files and a neutral site layer), `site.json`,
  the downloaded plugins in `site-packages/`, neutral test pages, its own contact form in
  `config/`, the tools pinned in `composer.json`, the three workflows and Dependabot's settings,
  the PHP checkers' settings, `docs/ROUTINES.md` with a blank `docs/SITE_SPECIFIC_ROUTINES.md`,
  `records/README.md`, a project `CLAUDE.md` to fill in, and this repository's license.

[0.3.1]: https://github.com/direct-technical-solutions/dts-site-starter/releases/tag/v0.3.1
[0.3.0]: https://github.com/direct-technical-solutions/dts-site-starter/releases/tag/v0.3.0
[0.2.0]: https://github.com/direct-technical-solutions/dts-site-starter/releases/tag/v0.2.0
[0.1.0]: https://github.com/direct-technical-solutions/dts-site-starter/releases/tag/v0.1.0
