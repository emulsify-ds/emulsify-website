---
title: Lando Environments
pageTitle: Lando Environments
description: Use Lando to run Emulsify Drupal in a portable local environment.
---

## Why use Lando?

1. Standardizing local environments is simple and effective.
2. Your development environment is portable, so you only need Docker and Lando to develop.
3. Complicated infrastructure can be stood up quickly.
4. Versions of services can be changed with simple line updates.
5. Local environments can be extended with automation easily.
6. You can ensure specific versions of your tools are set, so they do not vary from machine-to-machine.

### Dependencies

- [Docker](https://docs.docker.com/get-docker/)
- [Lando](https://lando.dev/download/)

### Basic Lando stack

1. The `drupal11` recipe handles most of the work:

   ```yaml
   recipe: drupal11
   config:
     php: '8.3'
   ```

2. Node.js and npm need to be available in the app server. The build steps below install them, along with the Emulsify CLI. Lando tooling then makes `node`, `npm` and `emulsify` available as `lando` commands.

   ```yaml
   services:
     appserver:
       build_as_root:
         - apt-get update -qq -y && apt-get install -qq -y apt-transport-https build-essential unzip ca-certificates curl gnupg
         - apt-get install -qq -y chromium
         - mkdir -p /etc/apt/keyrings
         - curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
         - echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_24.x nodistro main" | tee /etc/apt/sources.list.d/nodesource.list
         - apt-get update -qq -y && apt-get install -y nodejs
         - npm install --silent -g @emulsify/cli
   tooling:
     node:
       service: appserver
     npm:
       service: appserver
     emulsify:
       service: appserver
   ```

   Emulsify Core requires Node.js 24.13.0 or newer. Run `lando node --version` after `lando start` to confirm.

   The `chromium` line installs the system libraries Chrome needs to run accessibility tests (`npm run a11y`) inside Lando. Chrome also needs the `--no-sandbox` flag in a container. Add it in your theme's `config/emulsify-core/a11y.config.js`:

   ```js
   pa11y: {
     chromeLaunchConfig: { args: ['--no-sandbox'] },
   },
   ```

   If you don't run accessibility tests in Lando, you can remove the `chromium` line.

3. Storybook runs on port `6006` (`npm run develop` or `npm run storybook`). If you set up [live reload for Drupal](/docs/supporting-projects/emulsify-core/advanced-usage/hot-reload-drupal) with BrowserSync, that example uses port `32778`.

   Proxy addresses that point to these ports let you open Storybook and BrowserSync at addresses like `http://storybook.example.lndo.site`, with no port number. Since these are proxies and not direct port forwards, several projects can use the same ports at once.

   By default, Storybook only listens on `127.0.0.1` inside the container, so the proxy can't reach it. Set `SBCONFIG_HOSTNAME` to `0.0.0.0` so Storybook listens on all of the container's interfaces.

   ```yaml
   services:
     appserver:
       overrides:
         environment:
           SBCONFIG_HOSTNAME: '0.0.0.0'
   proxy:
     appserver:
       - example.lndo.site
       - storybook.example.lndo.site:6006
       - browsersync.example.lndo.site:32778
   ```

   If another tool already uses ports 80 and 443, Lando moves its proxy to other ports, such as `8000` and `444`. Run `lando info` to see your URLs.

   Storybook's live updates connect straight to port `6006`, not through the proxy. Through the proxy, reload the page to see your changes. To get live updates, also publish the port on your machine and use the `http://` address:

   ```yaml
   services:
     appserver:
       overrides:
         ports:
           - '127.0.0.1:6006:6006'
   ```

   Only one project can use port `6006` this way at a time. Run `lando rebuild -y` after you change `overrides`.

## Full example

### .lando.yml

This example sets up Emulsify Drupal on Drupal 11 in a Lando environment. Replace `example` with your project name.

```yaml
name: example
recipe: drupal11
config:
  php: '8.3'
  via: apache
  webroot: ./web
  database: mysql
services:
  appserver:
    overrides:
      environment:
        DRUSH_OPTIONS_URI: 'https://example.lndo.site'
        SBCONFIG_HOSTNAME: '0.0.0.0'
    build:
      - composer install
    build_as_root:
      - apt-get update -qq -y && apt-get install -qq -y apt-transport-https build-essential unzip ca-certificates curl gnupg
      - apt-get install -qq -y chromium
      - mkdir -p /etc/apt/keyrings
      - curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
      - echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_24.x nodistro main" | tee /etc/apt/sources.list.d/nodesource.list
      - apt-get update -qq -y && apt-get install -y nodejs
      - npm install --silent -g @emulsify/cli
proxy:
  appserver:
    - example.lndo.site
    - storybook.example.lndo.site:6006
    - browsersync.example.lndo.site:32778
tooling:
  drush:
    service: appserver
    cmd: /app/vendor/bin/drush --root=/app/web
  node:
    service: appserver
  npm:
    service: appserver
  emulsify:
    service: appserver
```

### Setup

1. Create a Drupal project with Composer: `composer create-project drupal/recommended-project my-project`. See [Starting a Site Using Drupal Composer Project Templates](https://www.drupal.org/docs/develop/using-composer/starting-a-site-using-drupal-composer-project-templates) for more information.
2. Add the `.lando.yml` file above to the project root.
3. Run `lando start`. After it builds, you can run `lando node`, `lando npm`, `lando emulsify` and `lando drush`.
4. Add Drush, the Emulsify parent theme and Emulsify Tools:

   ```bash
   lando composer require drush/drush 'drupal/emulsify:^7' 'drupal/emulsify_tools:^2' --with-all-dependencies
   ```

5. Install Drupal. The database settings are the `drupal11` recipe defaults:

   ```bash
   lando drush site:install standard --db-url=mysql://drupal11:drupal11@database/drupal11 --account-pass=admin -y
   ```

6. Enable Emulsify Tools, then generate and enable a child theme:

   ```bash
   lando drush en emulsify_tools -y
   lando drush emulsify my_theme
   lando drush theme:enable my_theme -y
   lando drush config:set system.theme default my_theme -y
   lando drush cr
   ```

7. Install the theme's dependencies and start development:

   ```bash
   cd web/themes/custom/my_theme
   lando npm install
   lando npm run develop
   ```

   Lando runs each command in the same folder inside the container. A new theme has no components yet, so the Vite build shows an error until you add a component or [install a component system](/docs/supporting-projects/emulsify-cli/emulsify-cli-usage). Storybook still starts. Open it at `http://storybook.example.lndo.site`.

See [Emulsify Drupal](/docs/emulsify-drupal) for more detail on each step.
