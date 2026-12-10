# AGENTS.md

Context for AI coding agents working on LocalDev Switcher. `CLAUDE.md` is a symlink to this file.

## What LocalDev Switcher is

**LocalDev Switcher** toggles a WordPress site between two copies of the same plugin or theme: the released copy (from VCS or WordPress.org) in `<slug>/`, and a local development copy in `localdev-<slug>/`. It adds a switch link to the plugin's row on the Plugins screen and to the theme on the Themes screen, and makes sure only one copy of a pair is active. Everything lives in `localdev-switcher.php`, in `class LocalDevSwitcher`.

It's built by Michael Wender (Wenmark Digital Solutions). The repo is public at `mwender/localdev-switcher`, and it's published on WordPress.org at https://wordpress.org/plugins/localdev-switcher/.

## The development site

LocalDev Switcher breaks the workspace's usual layout, because a `localdev-localdev-switcher` pair would make it switch between copies of itself (both declare `class LocalDevSwitcher`, and it skips its own row). See "LocalDev Switcher is the exception to the layout" in `~/webdev/wordpress-plugins/AGENTS.md`.

- Site root: `~/webdev/wordpress-plugins/localdev-switcher`, plain WordPress (not Bedrock), served by Valet as `https://localdev-switcher.test` (PHP 8.4, `valet isolate`), database `wp_localdev_switcher` under the Mini's `macmini` MariaDB login. `WP_DEBUG_LOG` is on, so notices land in `wp-content/debug.log`. Mail is caught by Mailpit. Log in as `webmaster`.
- `wp-content/plugins/localdev-switcher` is this working checkout, with no released twin beside it. WP-CLI works from inside this folder.
- **Test pairs** to switch, all copies of WordPress.org code with no changes:
  - Plugin: `classic-editor` ↔ `localdev-classic-editor`.
  - Block theme: `twentytwentyfive` ↔ `localdev-twentytwentyfive`.
  - Classic theme: `twentytwentyone` ↔ `localdev-twentytwentyone`.
  - Child theme: `tt5-child` ↔ `localdev-tt5-child`, both children of `twentytwentyfive` (an empty `style.css` and `functions.php`).
- Plugin Check is installed. Run it on a release build in a folder named `localdev-switcher`.

## Release checks

A release build is checked on GiftKit's site (`~/webdev/wordpress-plugins/giftkit`), where the released copy is in daily use switching GiftKit's two copies: swap the build into `giftkit/wp-content/plugins/localdev-switcher` (it's active there), run `wp plugin check localdev-switcher` and a toggle round-trip on GiftKit's row, then put the released copy back.

## Packaging and releases

- **`.distignore`** decides what ships; keep agent docs and build tooling in it.
- **Deploying:** publishing a GitHub release runs `.github/workflows/deploy.yml` (10up's deploy action), which commits the release to WordPress.org SVN. `update-assets.yml`, run by hand, pushes only `readme.txt` and `.wordpress-org/`, which is how a "Tested up to" bump reaches WordPress.org without a release.
- "Tested up to" is declared only in `readme.txt`, as WordPress.org requires.

## Open work

Theme switching works, but customizations stay with the copy they were made on (theme mods, Global Styles, edited templates, Additional CSS). What was measured, the options and Michael's decisions are in https://github.com/mwender/localdev-switcher/issues/2.
