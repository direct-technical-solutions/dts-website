# This site's routine details

*In this file "the user" is the person Claude works with, and "Claude" is the assistant.*

What `docs/ROUTINES.md` leaves to each site: its places, accounts, addresses and its own
plugins and theme. `docs/ROUTINES.md` links to each heading below, and `bin/check` fails if a
link finds no heading here or a heading here has no link. A new site fills in every heading as
it is set up (handbook chapter 7, "Starting a new site"); until then each says what belongs
there. No secrets here: passwords and keys are in the password manager, and the server's address
is in the user's SSH settings.

## Places

To fill in: the live address, and staging's address and how it is protected, or "no staging" and
why.

## Deploy keys

To fill in: the command that loads each place's deploy key, and the short names in the user's
SSH settings that `site.json`'s `deploy` section names.

## Host

To fill in: the host and plan; how it updates WordPress, themes and plugins; its backups and how
long they are kept; browser caching; where to look when the site is down; where the certificate
and the domain's renewal are managed.

## Mail

To fill in: the sender address and the mail service sending it; where the form's mail arrives;
how long the mail service keeps its records.

## Contact form

To fill in: the page that holds the contact form (Contact Form 7). In the starter it is the
Contact page, `/contact/`.

## Uptime monitor

To fill in: the monitor, its account, how it alerts, and the keyword it looks for.

## Plugins and theme

To fill in: what `bin/deploy` delivers (the plugins pinned in `site-packages/composer.json` and
the site's child theme) and what is updated by hand, staging first (WordPress, the parent theme,
any plugin installed on the server only).

## Theme frame

To fill in: the page templates under Templates, and the template parts under Patterns →
Template parts. In the starter: three page templates; Header, Footer and the call-to-action
panel.

## Site Health

To fill in: the recommendations WordPress's Site Health shows on live that are known and need
nothing done, each with its reason.

## Expected set

To fill in: where the expected plugins, must-use files, themes and accounts are recorded
(`records/plugin-set.md`), how they are read on the server, and which keys the server's
`~/.ssh/authorized_keys` should hold.

## Monthly report

To fill in: where the monthly report goes and where the uptime record is kept, or "none" and
why.

## Staging content refresh

To fill in: anything about this site that the steps in `docs/ROUTINES.md` do not cover, or
"nothing".

## Video pictures

To fill in: whether the site uses the click-to-load videos. Their pictures are kept in
`wp-content/uploads/dts-theme-video-pictures/`.
