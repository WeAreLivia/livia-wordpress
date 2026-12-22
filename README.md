# Livia for WordPress

The WordPress plugin of [Livia](https://www.wearelivia.com), the hospitality platform for restaurants. It connects a
WordPress site to one or several restaurants' Livia spaces, so that the site can offer group booking and Livia's
conversational assistant without any code.

![Livia settings screen in the WordPress admin](docs/screenshots/settings.png)

## What it does

- **Group booking page**: one real WordPress page per restaurant, at the address you choose, showing the
  restaurant's Livia group booking page with its assistant, inside the theme (its header and footer kept) or as a
  landing page (without them, and without the scripts of other booking tools that the site prints). Livia's content is
  cached and the last version received is kept when Livia cannot be reached. A visitor arriving with `?couverts=N`
  (1 to 999) starts the conversation with N guests.
- **Site widgets**: one Livia bubble per restaurant, on all pages, all pages but some, or only some. A page shows one
  bubble at most, never on a group booking page. Each page or post can keep, remove or change its bubble in the
  "Livia" panel of the editor.
- **Widgets in the content**: the "Livia widget" block, the "Livia" element of Elementor (3.5 or later), or the
  shortcode `[livia_widget widget="..."]` for the classic editor and other page builders.
- **Cache and optimisation tools**: Livia's scripts escape the delay, deferral, minification and combination of the
  common cache and optimisation tools, and its stylesheets their style optimisations, through the tools' own hooks and
  the attributes they read on a tag; the group booking pages escape their page cache and image lazy loading. Nothing is
  written in the tools' settings. The "Advanced settings" tab shows the state of each rule for each tool detected and
  the rules to copy into a tool without hooks; the plugin never clears the tools' cache by itself, the tab's button
  does, and the screen asks for it after an update or a change of display mode or styles. The tools and their hooks are
  in `includes/class-livia-cache.php`.
- **Booking experience**: a window that asks for the number of guests (and the restaurant, when the site connects
  several) and leads the visitor to the right path for that restaurant: its booking tool for a small party, its Livia
  conversation or group booking page for a group, its contact or private hire tool for an event. The thresholds and
  paths are set per restaurant. Any link to `#reserver` or of class `livia-reserver` opens it, as do the "Book
  button" and "How many of you?" blocks and Elementor elements, and the shortcodes `[livia_reserver]` and
  `[livia_convives]`.

![The booking window asking for the number of guests](docs/screenshots/booking-window.png)

## Requirements

- WordPress 6.5 or later (tested up to 7.1)
- PHP 7.4 or later
- Permalinks other than "Plain"
- A Livia account with the WordPress connector turned on for each restaurant

## Installation

1. Download `livia-<version>.zip` from the [latest release](https://github.com/WeAreLivia/livia-wordpress/releases/latest).
2. In WordPress, go to Plugins > Add New Plugin > Upload Plugin, choose the zip, install and activate it.
3. In your Livia space, open the Connectors section, then the WordPress connector, and copy the restaurant's key
   (`lvwp_...`).
4. Open the **Livia** menu in WordPress, paste the key and click **Connect**. **Add a restaurant** connects another
   one.
5. In the **Site widget**, **Booking page** and **Booking experience** tabs, choose each restaurant's bubble and
   pages, the address and display mode of its booking page, and its thresholds and paths; in **Advanced settings**, the
   styles of the booking pages. Each tab saves on its own.

Deactivating the plugin turns the published group booking pages into drafts; activating it again publishes them
again. On a multisite network, a network-wide activation does so on every site, and a network-wide deactivation on
every site that has not also activated the plugin for itself. Removing a restaurant turns its page into a
draft. Deleting the plugin leaves the pages as drafts and removes its settings.

## Updates

Updates come through WordPress's standard update screen, served by Livia to sites presenting a valid restaurant key.
Each release zip carries an Ed25519 signature: the plugin installs a downloaded update only when the signature
matches the public key it embeds. See [SECURITY.md](SECURITY.md).

On a network where the plugin is active on sub-sites only, the network's update screen runs without the plugin, so
nothing would check the signature there: it lists the new version without a package. Download the new version's zip
from your Livia space or from the [latest release](https://github.com/WeAreLivia/livia-wordpress/releases/latest),
then upload it with Plugins > Add New Plugin > Upload Plugin, replacing the installed version. Do not network-activate
it again. The upload does not check the signature (only an update the plugin downloads itself is checked), so take the
zip from those two places only.

## Configuration

The plugin calls the Livia service at `https://chat.booking.wearelivia.com`. A site can point it elsewhere in
`wp-config.php`:

```php
define( 'LIVIA_SERVICE_URL', 'https://...' ); // Address the WordPress server calls.
define( 'LIVIA_PUBLIC_URL', 'https://...' );  // Address visitors' browsers load scripts and previews from; defaults to LIVIA_SERVICE_URL.
```

## Local development

For Codex and Claude Code, see [AGENTS.md](AGENTS.md).

Use Node.js 24 and Docker. The zip checks require Bash, `tar`, `zip` and a Git checkout
where `git archive HEAD` can read the committed files. PHP runs in the containers of
[`@wordpress/env`](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/).
Run the commands from the repository root.

```bash
set -e
npm ci --ignore-scripts
npm run build                 # blocks, editor panel and booking window, from src/ to build/
npm run test:js               # booking decisions and zip checks
npm run zip                   # writes dist/livia-<version>.zip (after npm run build)
```

Use test data and verify the service and browser URLs in `.wp-env.json` before connecting a site.
The default test setup includes Elementor. To run the oldest supported versions without it, create a
`.wp-env.override.json` (ignored by git) before starting wp-env:

```json
{ "core": "WordPress/WordPress#6.5-branch", "phpVersion": "7.4", "plugins": [ "." ] }
```

### Checks

After the build, run this Bash script in a dedicated checkout with no wp-env instance running.
wp-env mounts the plugin under the checkout's directory name, which can differ between worktrees.

```bash
set -eu
plugin="wp-content/plugins/$(basename "$PWD")"
trap 'npx wp-env stop' EXIT
npx wp-env start --auto-port
npx wp-env run tests-cli --env-cwd="$plugin" composer install --no-interaction --no-progress
# Coding standards (WordPress Coding Standards, PHP 7.4+ compatibility)
npx wp-env run tests-cli --env-cwd="$plugin" vendor/bin/phpcs
# Unit tests
npx wp-env run tests-cli --env-cwd="$plugin" vendor/bin/phpunit -c phpunit-unit.xml.dist
# Integration tests (Livia faked through the pre_http_request filter)
npx wp-env run tests-cli --env-cwd="$plugin" vendor/bin/phpunit -c phpunit-integration.xml.dist
npx wp-env run tests-cli --env-cwd="$plugin" env WP_MULTISITE=1 vendor/bin/phpunit -c phpunit-integration.xml.dist
# Only with the default setup. Omit this line for the older versions above.
npx wp-env run tests-cli --env-cwd="$plugin" env LIVIA_TEST_ELEMENTOR=1 vendor/bin/phpunit -c phpunit-integration.xml.dist
```

The [CI workflow](.github/workflows/ci.yml) defines the WordPress and PHP integration matrix.
It runs PHPCS, PHP syntax checks and unit tests separately, and builds the zip.

### Translations

Source strings are in English. After the JavaScript build, start wp-env with `npx wp-env start --auto-port`.
Run `npm run i18n` to update `languages/livia.pot` and `languages/livia-fr_FR.po` and compile the translations.
Translate the new entries, then run it again. Stop wp-env with `npx wp-env stop` when done, even on failure.

## Publishing a version

1. Set the new version in `livia.php` (the `Version` header and `LIVIA_VERSION`) and as `Stable tag` in `readme.txt`.
   Add release notes under a `## <version>` heading in [CHANGELOG.md](CHANGELOG.md), without the `v` prefix.
   The release job rejects missing or empty notes.
2. Run the [development checks](#local-development) and verify the zip with
   `node bin/check-zip.mjs dist/livia-<version>.zip` against the committed files of the release candidate.
3. After the merge and approval to publish, fetch `origin/main` and verify its full commit SHA against the approved
   revision. Verify the commit signature separately and check that `v<version>` is free on the remote.
   Create a signed tag on that exact commit with
   `git tag -s -m`, verify it with `git verify-tag` and push only that tag. Stop on any failure.
4. The [Release workflow](.github/workflows/release.yml) builds `livia-<version>.zip` in a job without any secret,
   then, in a second job that installs and builds nothing, checks the zip against the tag (`bin/check-zip.mjs`),
   signs it (`bin/sign-zip.mjs`) and attaches the zip and `livia-<version>.zip.sig` (its detached Ed25519 signature,
   base64) to the GitHub release of the tag. It stops at the first check that fails: the reasons are in
   `.github/workflows/release.yml`, `bin/build-zip.sh`, `bin/check-zip.mjs` and `bin/sign-zip.mjs`.

The second job runs in the GitHub environment `release`, which only accepts the tags `v*` and requires a reviewer's
approval. The secret `LIVIA_WP_SIGNING_KEY`, the private key (the 32-byte Ed25519 seed in base64), is stored in that
environment only, never in the repository's secrets. The matching public key (32 bytes in base64) is
`Livia_Updater::SIGNING_KEY` in `includes/class-livia-updater.php`; the Livia update service verifies the releases
with the same public key. The key pair cannot be changed without reinstalling the plugin on every site: installed
sites keep the old public key and refuse a release signed with another seed. If the seed is lost, no installed site
accepts an update. To generate a pair, run this on a trusted machine, outside CI and any shared or recorded
terminal. Put the seed in the secret `LIVIA_WP_SIGNING_KEY` of the `release` environment, and keep an encrypted
backup of it (for example a team password manager), never in the repository, in CI or in a shared terminal:

```bash
node -e "const k=require('crypto').generateKeyPairSync('ed25519');console.log('LIVIA_WP_SIGNING_KEY', k.privateKey.export({format:'der',type:'pkcs8'}).subarray(16).toString('base64'));console.log('SIGNING_KEY', k.publicKey.export({format:'der',type:'spki'}).subarray(12).toString('base64'))"
```

## Security

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## License

Proprietary, provided to Livia's customers to run the plugin on their own WordPress sites. See [LICENSE](LICENSE).
