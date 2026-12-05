---
title: Basic Usage
pageTitle: Basic Usage
description: Common commands and story basics for projects built on Emulsify Core.
---

Most of your day-to-day interaction will involve building and running Storybook via commands (npm scripts), and writing new stories. Those tasks are documented here.

## Commands

Run these commands from your theme or project root. You need Node.js 24.13 or later. If you use nvm, run `nvm use` to pick the version set in the project's `.nvmrc` file.

### Storybook

Develop: `npm run develop`

This runs 2 tasks at the same time. You can also run each one on its own:

1. `npm run vite`: builds your JavaScript, Sass, Twig files and SVG sprite, and builds them again when you save a change.
2. `npm run storybook`: starts Storybook on port 6006.

**Deploy Storybook**

`npm run storybook-build`

This runs the production build, then writes a static Storybook to the `.out/` folder. You can deploy that folder to any static host. [See the Emulsify Storybook demo](https://storybook.emulsify.info/).

#### Build

`npm run build`

This runs a production Vite build with the shared Emulsify Core config. CSS and JavaScript are minified, with no source maps. Use it for deployments and CI. Global assets go to `dist/`. In Drupal themes that use Single Directory Components, the built component CSS, JavaScript and Twig files go to the `components/` folder.

#### Linting and formatting

- `npm run lint`: checks JavaScript with ESLint and Sass with Stylelint, using the configs in `config/emulsify-core/`.
- `npm run lint-fix`: runs the same checks and fixes what it can.
- `npm run format`: runs `lint-fix`, then formats your files with Prettier.

#### Testing Accessibility

`npm run a11y`

This builds Storybook, then runs Pa11y on every story it finds in the build. Because it builds Storybook first, it takes longer than linting. Use the [a11y.config.js](https://github.com/emulsify-ds/emulsify-drupal/blob/main/whisk/config/emulsify-core/a11y.config.js) file in `config/emulsify-core/` to ignore specific rules or to add story IDs by hand. See [Accessibility Testing](/docs/supporting-projects/emulsify-core/advanced-usage/accessibility-testing) for more.

#### Tests

`npm run test` runs your Jest tests (`*.test.js` files) and writes a coverage report to `.coverage/`. `npm run twatch` runs them again each time you save a change.

#### Project audit

`npm run audit`

This checks your project for upgrade and health issues. For example, Twig `include()` and `source()` paths that don't resolve, CSS asset URLs that can't be found, old Webpack patterns, and Twig stories that should use `renderTwig()`. `npm run audit:twig-stories` runs only the Twig story check. Add `-- --json` to get a JSON report, or `-- --fail-on warn` to make CI fail on warnings.

#### Component inspector

`npm run inspect:components`

This lists the Twig components Emulsify Core finds, with their namespaces and their source and output folders. Add `-- --json` to get a JSON report. Drupal themes include this script. In other projects, run `npx --no-install emulsify-inspect-components`.

## Writing Stories

Writing components in Emulsify follows standard practices. You create your component Twig, .scss and/or .js files in component-specific directories. [See our overview and example](/docs/supporting-projects/emulsify-core/basic-usage/writing-stories).
