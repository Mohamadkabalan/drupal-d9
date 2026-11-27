# drupal-d9

A Composer-managed Drupal 9.3 site set up for Platform.sh hosting, with a custom front-end theme (`mri`) built for Layout Builder custom block types.

## Built on

- [Drupal](https://www.drupal.org) core 9.3.6 (GPL-2.0-or-later), installed in `web/core`
- A Composer Drupal project template (`drupal-composer/drupal-project` style: `scripts/composer/ScriptHandler.php`, `load.environment.php`) with Platform.sh configuration (`.platform.app.yaml`, `.platform/`, `settings.platformsh.php`, Drush Platform.sh helpers)
- Contributed modules from drupal.org in `web/modules/contrib` (GPL-2.0-or-later), including Paragraphs, Layout Builder Restrictions/Modal, Layout Builder UX, Webform, Metatag, Pathauto, Redirect, Search API, Linkit, Config Split/Ignore, Redis, Site Settings and Twig Tweak; three contrib patches are applied via `cweagans/composer-patches`
- `devvlybase`: a starter base theme (normalize + default templates) from an employer's Drupal starter kit

## What was added

- **`web/themes/mri`**: a sub-theme of `classy` with
  - Twig templates for around 25 custom block bundles used in Layout Builder (homepage hero, video hero, image gallery, card grid, CTA, FAQs, testimonials, profiles, program tabs, document list, quote, and others), in both `block--bundle--*` and `block--inline-block--*` variants
  - Sass partials per block type and page (events, news, profiles), built on Foundation 6 with a Gulp pipeline
  - Mobile push menu and Slick carousel integration (`js/`)
- Composer dependency selection and patch list in `composer.json`
- Exported site configuration in `config/sync`

## Stack

PHP 7.4, Drupal 9.3, MySQL, Redis (Platform.sh service), Drush 10, Twig, Sass, Foundation 6, Gulp.

## Running locally

```bash
composer install
cp .env.example .env        # set MYSQL_* values
# point web/sites/default/settings.local.php at your database, then
vendor/bin/drush site:install --existing-config
```

Theme assets (in `web/themes/mri`):

```bash
cp example.gulpfile.js gulpfile.js
npm install
npx gulp style    # or: npx gulp watch
```

The theme depends on Font Awesome Pro, which needs your own Font Awesome npm token.

## Structure

```
config/sync/            Exported Drupal configuration
web/themes/mri/         Custom sub-theme (templates, sass, js)
web/themes/devvlybase/  Starter base theme
web/modules/contrib/    Contributed modules (Composer-managed)
.platform.app.yaml      Platform.sh application definition
drush/                  Drush config and Platform.sh helpers
```
