---
title: Defining a Custom System
pageTitle: Defining a Custom System
description: Define your own Emulsify system so the CLI can install its components into projects.
---

When you're building your custom system, you'll need to add new components to your `system.emulsify.json` file in order for the CLI to know they exist, and what to do with them.

## Start from a scaffold

The CLI can generate a valid, installable system repository for you:

```bash
emulsify system create "My System" --directory ./systems --platform drupal --git
```

This creates `./systems/my-system` with a `system.emulsify.json`, an installable `example-card` component, a README, a `.gitignore` and a placeholder `LICENSE`. Pass `--homepage` and `--repository` to set real URLs. Otherwise they default to `https://TODO.invalid/...` placeholders that you must replace before publishing. Add `--dry-run` to preview the files, or use `--no-git` to skip Git initialization.

## Example

The process is pretty straightforward. Here is a shortened version of the [system.emulsify.json for Emulsify UI Kit](https://github.com/emulsify-ds/emulsify-ui-kit/blob/main/system.emulsify.json). The real file has more directories, files and components.

```json
{
  "name": "emulsify-ui-kit",
  "homepage": "https://github.com/emulsify-ds/emulsify-ui-kit",
  "repository": "https://github.com/emulsify-ds/emulsify-ui-kit.git",
  "structure": [
    {
      "name": "components",
      "description": "Components commonly used in higher-level components"
    }
  ],
  "variants": [
    {
      "platform": "drupal",
      "structureImplementations": [
        {
          "name": "components",
          "directory": "./src/components/"
        }
      ],
      "directories": [
        {
          "name": "foundation",
          "path": "./src/foundation",
          "destinationPath": "./src/foundation",
          "description": "Contains foundational sass functions for all components."
        }
      ],
      "files": [
        {
          "name": "sd.config",
          "path": "./config/sd.config.json",
          "destinationPath": "./config/sd.config.json",
          "description": "Style Dictionary configuration"
        }
      ],
      "components": [
        {
          "name": "button",
          "structure": "components",
          "required": true,
          "dependency": ["icons"]
        },
        {
          "name": "card",
          "structure": "components",
          "required": true,
          "dependency": ["link", "image", "typography"]
        }
      ]
    }
  ]
}
```

At the top level, `name` (at least 3 characters), `homepage` (URL), `repository` (URL) and `structure` are required. The CLI warns about keys it doesn't know, but still installs the system.

## Name

The "name" key is simply used to identify your system. That's about it.

```json
  "name": "emulsify-ui-kit",
```

### Homepage

The "homepage" key is used to link to your system's main web site. This will often be the system's repository, but if you have a separate website used to document your system, for example, you can link to that.

```json
  "homepage": "https://github.com/emulsify-ds/emulsify-ui-kit",
```

### Repository

The "repository" key is used to identify the location your system can be installed from. The UI Kit is hosted on GitHub so it's the git URL in this example.

```json
  "repository": "https://github.com/emulsify-ds/emulsify-ui-kit.git",
```

### Minimum CLI version

The optional "minimumCliVersion" key sets the oldest Emulsify CLI version that can use your system, for example `"2.5.0"`. If someone runs an older version, the CLI tells them how to upgrade.

```json
  "minimumCliVersion": "2.5.0",
```

### Structure

The structure section is where you define the "structure" (or categories) of your components. The UI Kit uses a single "components" category. A system that follows an atomic methodology could define "atoms", "molecules" and "organisms" instead. Every structure item needs both a "name" and a "description".

```json
  "structure": [
    {
      "name": "components",
      "description": "Components commonly used in higher-level components"
    }
  ],
```

### Variants

The "variants" array is where you define the variants you support. This example only has one variant to support Drupal sites, but you could have additional variants for other platforms. Each variant requires a "platform", a "structureImplementations" array and a "components" array. "directories" and "files" are optional.

"platform" can be a single platform (`drupal`, `wordpress` or `none`) or an expression that targets several, such as `"drupal || wordpress"`. A `none` variant is generic and can be installed into any project. When installing, the CLI prefers an exact platform match, then an expression that contains the project's platform, then a `none` variant. Use `emulsify system install --variant "<expression>"` to pick one explicitly.

```json
  "variants": [
    {
      "platform": "drupal",
      "structureImplementations": [],
      "directories": [],
      "files": [],
      "components": []
    }
  ]
```

### Structure Implementation

In the "variants" array, there's a "drupal" variant, and in that variant, you'll see the "structureImplementations" array. This tells the CLI where, in the directory structure of a project, components of each type should be installed.

So when you run `emulsify component install button` from within your project, this example installs the button component at `<project>/src/components/button`. The component's source in the system repository must live at the same relative path (`src/components/button`).

```json
      "structureImplementations": [
        {
          "name": "components",
          "directory": "./src/components/"
        }
      ],
```

### Directories

Sometimes, you know that any time you install your system, you'll always want a set of components, files, etc. that all live in a specific directory. This is very common for "base-level" components, styles, mixins, etc. that may not even necessarily qualify as components, but are considered required for every project.

The "directories" array lets you specify one or more directories that should be copied, in whole, any time the system is installed.

In the example below, we're bringing over the foundation directory, which includes the Sass functions all components use.

```json
      "directories": [
        {
          "name": "foundation",
          "path": "./src/foundation",
          "destinationPath": "./src/foundation",
          "description": "Contains foundational sass functions for all components."
        }
      ],
```

### Files

Like directories, there may be specific files that are required that don't necessarily relate to any other grouping of files. The "files" array lets you choose specific files to copy over on install.

This example shows how the Style Dictionary configuration file is copied as a required file.

```json
      "files": [
        {
          "name": "sd.config",
          "path": "./config/sd.config.json",
          "destinationPath": "./config/sd.config.json",
          "description": "Style Dictionary configuration"
        }
      ],
```

### Components

Finally, individual components can be identified to the system so that projects can install them individually, as needed.

In this example, you'll see that each component has a "structure" key that evaluates to one of the options in the "structureImplementations" section. This tells the CLI where the component should be installed.

Then, each component also requires a "name", which identifies the directory that contains the component files.

_Note: if you have multiple components nested in a common directory like "components/cards/news-card" and "components/cards/event-card" you can specify them individually by giving them the names "cards/news-card" and "cards/event-card", respectively. And/or you can support installing them both at the same time by creating a "components" entry simply named "cards", and that will install everything in the "cards" directory, recursively._

Some of the components also have `"required": true`. This tells the CLI to install that component upon initial install as a required component.

Components can also include an optional "description", and a "dependency" array that lists other components in the same variant that must be installed with it. In this example, running `emulsify component install card` also installs `link`, `image` and `typography`.

```json
      "components": [
        {
          "name": "button",
          "structure": "components",
          "required": true,
          "dependency": ["icons"]
        },
        {
          "name": "card",
          "structure": "components",
          "required": true,
          "dependency": ["link", "image", "typography"]
        }
      ]
```

If a component needs npm packages, list them in "npmDependencies". The CLI adds them to the project when it installs the component. A system that uses "npmDependencies" must also set `"minimumCliVersion": "2.5.0"`.

```json
{
  "name": "slider",
  "structure": "components",
  "dependency": ["button", "icons"],
  "npmDependencies": { "swiper": "^11.2.0" }
}
```

## Test and publish your system

Commit and tag the system, then install it into a project from a local path or a remote `.git` URL:

```bash
emulsify system install --repository /path/to/my-system --checkout v0.1.0
emulsify system install --repository https://github.com/acme/my-system.git --checkout v1.0.0
```

Remote URLs must end in `.git`. Use tags or commit hashes so every install gets the same version.

## Turn a project's components into a system

If components you installed from another system have become the basis of your own, run `emulsify system detach`. It removes only the `system` and `variant` entries from `project.emulsify.json` and leaves your components in place. Then run `emulsify system create`, copy the components into the scaffold, and update `system.emulsify.json`. `system create` doesn't import them automatically.

For the full reference, see the [system schema](https://github.com/emulsify-ds/emulsify-cli/blob/main/src/schemas/system.json) and the [variant schema](https://github.com/emulsify-ds/emulsify-cli/blob/main/src/schemas/variant.json) in the Emulsify CLI repository.
