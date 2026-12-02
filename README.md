# DTS Starter

*In this file "the user" is the person Claude works with, and "Claude" is the assistant.*

The site a new DTS brochure site starts from (the DTS Operations Handbook, chapter 7): a
WordPress child theme of Twenty Twenty-Five with a neutral, light placeholder look, logo and
wording that work out of the box and are replaced by the site's own, and everything a site's
repository needs to be checked, tested and deployed with DTS's tools (`dts-site-tools`). It is a
GitHub template repository: a new site is created with "Use this template", which gives it a
fresh history. The starter itself is never deployed; it is checked and tested like any site, on
every pull request and weekly.

## The guides

- `docs/STARTING_A_SITE.md`: from "Use this template" to a new site whose checks all pass.
- `docs/GITHUB_SETTINGS.md`: the repository's settings on GitHub, and how to set and check them.
- `docs/DEVELOPER_GUIDE.md`: for a developer new to a site: how to run it, and how a change
  reaches live.
- `docs/FIRST_CONTENT.md`: a new site's real pages and photos, from planning them to launch.

## What is here

- `site.json`: the starter's site facts, in the same form as every site's (the tools'
  `tools/site-settings.md`): four test pages (Home, About, Contact, Privacy Policy) and no
  plugins of its own (`localPlugins` empty). No `deploy` section: the starter is never deployed.
- `composer.json`, `composer.lock`: the tools, at one release. `.github/`: the three workflows
  calling the tools' shared ones (written by `bin/tools-pin`) and Dependabot's settings.
  `phpcs.xml.dist`, `phpstan.neon.dist`: the PHP checkers' settings.
- `site-packages/`: the downloaded plugins a new site starts with, pinned with Composer like
  every site's: Contact Form 7, Yoast SEO, Simple History, and DTS's Site Hardening and Editing
  Help. `bin/dev-site` installs them from its `composer.lock` into `site-packages/wp-content/`
  (ignored by git). Dependabot keeps them up to date, as on every site.
- `config/`: the contact form the dev site builds (name, email and an optional message) and its
  messages after sending; staging and live get the same form and texts typed in by hand.
- `docs/ROUTINES.md` (the same for every DTS site) and `docs/SITE_SPECIFIC_ROUTINES.md` (the
  site's details, blank here); `records/README.md` (what a site keeps in its records).
- `CLAUDE.md`: the project's rules for working with Claude, with the handbook section to fill
  in; `.claude/agents/`: the project's subagents.
- `themes/dts-starter/`: the starter's full child theme. Two kinds of files:
  - **The shared theme files** (the component stylesheets, the scripts, `functions.php` and the
    PHP files in `includes/` (all but `site-text.php`, which is the site's), the page templates,
    the video carousel pattern, the grain picture): this theme is their master
    copy. A change to them is made here, through a pull request, and then copied by hand into
    each site that wants it, where it is checked, tested and deployed; a site made from a
    template keeps no link to it. No `screenshot.png`: each new site makes its own once its
    pages exist.
  - **The site layer,** the files listed in the tools' `tools/site-layer-files.txt`, plus the
    logo and the site's own pictures in `assets/images/` (`grain.png` is shared), each made the
    new site's own (`theme.json` by changing its values, keeping its templates, parts and
    tokens) and left as it is when a shared change is copied:
    - `theme.json`: the palette below and every design token the components read.
    - `style.css`: the theme's name and description, which a new site changes, and its
      `Version`, raised with every change to `patterns/`.
    - `parts/`: the header, the footer and the call to action ("Ready to talk?", a button "Get
      in touch" to `/contact/`).
    - `patterns/site-logo.php` and `assets/images/site-logo.svg`: a placeholder mark.
    - `site-facts.json`: the site's facts as settings, each entry with its reason; no old
      addresses, no areas served, the plain schema.org Organization, and the
      Content-Security-Policy's outside sources for the contact form's Turnstile check only.
      The theme's click-to-load videos allow their own player; a site pasting YouTube's player
      code into its pages adds https://www.youtube.com there. `bin/check` holds its shape.
    - `includes/site-text.php`: the guide's link example, the one site fact that is translated
      text and so stays PHP.
- `tests/dev-content/`: neutral text for the four pages, where a site keeps its test pages. The
  Contact page holds the contact form's shortcode.

The shared theme code's text domain (`dts-theme`) and PHP prefix (`dtstheme_`, `DTSTHEME_`) are
the same in every site, so a change to the shared files is copied without renaming.

The shared form tests (in the tools) need two required fields labeled "Your name" and "Your
email", a "Send" button, every other field optional, and a mail body naming the name and the
address; a site's own form keeps to that.

## The palette and its contrast

Computed with WCAG 2.2's formula for each pair of colors the components put together (contrast
is checked by the pairs in use); every pair passes level AA, 4.5:1 for text and 3:1 for
controls and focus rings. The tightest is the muted text on the placeholder panel, 4.60:1.

| Role (slug) | Color | Pair | Ratio |
|---|---|---|---|
| Page (`base`) | `#ffffff` | | |
| Text (`contrast`) | `#1b1f24` | on the page / on the light gray panel | 16.56 / 15.03 |
| Paragraphs (`contrast-soft`) | `#3a4048` | on the page / on the light gray panel | 10.46 / 9.50 |
| Accent (`accent-1`) | `#1d5fc2` | white button label on it | 6.06 |
| | | white label at the button highlight's top edge (`#2f6cc7`) | 5.13 |
| | | white label on its hover color (`#1951a5`) | 7.60 |
| | | as a focus ring or outline on the page / on the light gray panel | 6.06 / 5.50 |
| Deep accent (`accent-2`) | `#163f7a` | the call to action: white text on it | 10.36 |
| | | white text on the grain's brightest speck (`#1c447e`) | 9.64 |
| | | its button: deep blue label on white | 10.36 |
| Links (`accent-3`) | `#1a55ad` | on the page / on the light gray panel | 7.13 / 6.47 |
| Light gray (`accent-4`) | `#f2f4f7` | the features panel and form fields | |
| Line gray (`accent-5`) | `#dde2e8` | dividers (decorative) | |
| Muted gray (`accent-6`) | `#5b6470` | field borders on the field / on the page | 5.44 / 6.00 |
| | | placeholder text on line gray | 4.60 |
| Form error | `#b42318` | on the page | 6.57 |
| Header | white at 90% | text over it, black content beneath (worst case) | 13.21 |
| Carousel arrows | white on black at 60% | white content beneath (worst case) | 5.74 |
| Video play triangle | white on black at 75% | white picture beneath (worst case) | 10.41 |

A change to the palette is checked again the same way, every pair it touches, before it is kept.

## License

GPL-2.0-or-later (`LICENSE`), as WordPress and Twenty Twenty-Five are.
