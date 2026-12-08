# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

2.7.5 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline (90 errors), `config.platform.php` pinned to `Requires PHP` 8.1, a prod-only `vendor/composer/installed.json`, and `mai-sites.json` gitignored.

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-testimonials` prints only the plugin name.
- `php tests/schema-test.php` prints "All passed" (10 checks, dependency-free).
- `zsh ~/Plugins/.agents/stan-baseline.sh mai-testimonials check` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- Smoke site: sportsdataio.test symlinks this plugin.

## Gotchas

- Paid plugin: pushing an annotated `X.Y.Z` tag creates the GitHub Release through `.github/workflows/release.yml`.
- `.distignore` and `.gitattributes` are copies of the fleet source in mai-accordion. Keep them byte-identical.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
- No npm build. `.gitignore` still lists `node_modules` from an older setup; harmless.
