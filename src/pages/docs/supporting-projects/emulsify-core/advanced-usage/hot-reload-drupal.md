---
title: Hot Reload Drupal
pageTitle: Hot Reload Drupal
description: Automatically refresh your Drupal site while npm run develop rebuilds theme assets.
---

## What `npm run develop` reloads

`npm run develop` runs two processes:

- **`vite build --watch`** rebuilds your theme's CSS and JavaScript whenever a source file changes. For Drupal Single Directory Components, the built component files (CSS, JavaScript and Twig) are written to your theme's `components/` folder.
- **Storybook** (`storybook dev`, port `6006`) uses Vite's hot module replacement, so stories update as you edit Twig, Sass and JavaScript.

The Vite watch build writes files but does **not** refresh pages on your Drupal site. To refresh Drupal automatically, run [BrowserSync](https://browsersync.io/docs/command-line) alongside `npm run develop` and have it watch the built files.

## Live reload Drupal with BrowserSync

1. Install BrowserSync in your theme:

   ```bash
   npm install --save-dev browser-sync
   ```

2. Add a script to your theme's `package.json` that proxies your local Drupal site and reloads when built files change. This example uses a Lando URL:

   ```json
   "scripts": {
     "sync": "browser-sync start --proxy 'https://PROJECT.lndo.site' --port 32778 --files 'components/**/*.css' 'components/**/*.js' 'components/**/*.twig' 'dist/**/*.css' 'dist/**/*.js' 'templates/**/*.twig' --reload-delay 500 --no-open"
   }
   ```

   - List each pattern on its own. BrowserSync splits `--files` on commas, so `*.{css,js}` doesn't work.
   - `--reload-delay 500` waits for Vite to finish writing before the page reloads.
   - `templates/**/*.twig` is for template overrides. New themes don't have that folder.

3. Run `npm run develop` in one terminal and `npm run sync` in another, then browse your site through the BrowserSync URL. If your site uses HTTPS, that URL is `https://localhost:32778`, and your browser shows a certificate warning the first time.

CSS changes are injected without a page reload. Twig and JavaScript changes reload the page.

Your local environment may need a different proxy URL, port or watched paths. See [BrowserSync's command-line docs](https://browsersync.io/docs/command-line). If you use Lando, see [Lando Environments](/docs/supporting-projects/emulsify-core/advanced-usage/lando-environments) for exposing the BrowserSync and Storybook ports through Lando's proxy.

### Troubleshooting

If your changes don't appear after the page reloads, Drupal is serving cached output. On your local site:

- Turn off **Aggregate CSS files** and **Aggregate JavaScript files** (**Configuration > Development > Performance**). With aggregation on, CSS changes don't appear until you rebuild caches.
- Turn on **Twig development mode** and **Do not cache markup** (**Configuration > Development > Development settings**, Drupal 10.1 and later), so Twig changes appear without a cache rebuild.

Or run `drush cr` after each change. For more options, see [Disabling and debugging caching](https://www.drupal.org/docs/develop/development-tools/disabling-and-debugging-caching).
