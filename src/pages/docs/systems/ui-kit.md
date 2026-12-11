---
title: Emulsify UI Kit
pageTitle: Emulsify UI kit
description: The Emulsify UI Kit is a tool for designers and front-end engineers to build high-quality user interfaces effectively and efficiently while maintaining WCAG 2.2 AA standards and project performance goals.
---

## Vision for the UI kit

The Emulsify UI Kit is a tool for designers and front-end engineers to build high-quality user interfaces effectively and efficiently while maintaining WCAG 2.2 AA standards and project performance goals.

The Emulsify UI Kit gives users access to a library of prebuilt tokens and components that follow accessibility best practices and are easy to customize. The components in the kit are fully responsive, carefully designed, and can be implemented for modification in every project.

## Goals of the Emulsify UI Kit

- Create efficiency in the user interface design process
- Establish consistency in user interface design
- Maintain high accessibility standards

The Emulsify UI Kit has two distinct building blocks: the Figma and the code repo. These two items are kept in alignment for a seamless experience.

## What the Emulsify UI Kit is not

- Handcuffs. If using the kit is a barrier to a successful project, do what you need to for your project to be successful and provide feedback on why the kit was a barrier.
- A "default" visual design. Your visual design work should be tailor-made for each of your clients.

## There are two parts of this UI Kit

- [Figma UI Kit](https://www.figma.com/community/file/1141071510618977331)
- [Storybook](https://emulsify-ds.github.io/emulsify-ui-kit/)

## Installing the UI Kit in your project

From inside an Emulsify project (a directory with `project.emulsify.json`), install the UI Kit as your system with the [Emulsify CLI](/docs/supporting-projects/emulsify-cli):

```bash
emulsify system install emulsify-ui-kit
```

This installs the components marked as required, plus their dependencies. To install every component in the kit, add `--all`:

```bash
emulsify system install emulsify-ui-kit --all
```

You can also run `emulsify system install` with no arguments to use the guided installer, then choose **Emulsify UI Kit**.

The UI Kit currently provides a Drupal variant. Installing it adds components to `src/components/`, plus `src/foundation`, `src/layout`, `src/tokens`, `src/util`, `config/configma.json`, `config/sd.config.json`, and a set of icons in `assets/icons/`.

## Connecting components with Figma

First, get your own copy of the [Emulsify UI kit](https://www.figma.com/community/file/1141071510618977331) from the Figma community.

The strength of this UI kit leans on its connection with Figma via [Tokens Studio](https://tokens.studio/).

To connect the Figma file with your code, follow [Connecting Figma to a GitHub repository](/docs/systems/ui-kit/connecting-figma-to-github), or see the [Tokens Studio GitHub sync documentation](https://docs.tokens.studio/token-storage/remote/sync-git-github).

### From Figma to CSS

Tokens Studio syncs all token sets to a single file, `src/tokens/figma.tokens.json`. Run this command to turn that file into CSS custom properties:

```bash
npm run tokens:build
```

This runs `token-transformer` to create `src/tokens/transformed.tokens.json`, then Style Dictionary (configured in `config/sd.config.json`) to write `src/tokens/tokens.scss`.

The Emulsify Drupal starter includes the `tokens:build` script, but not its dependencies. Install them in your theme before the first run:

```bash
npm install --save-dev style-dictionary@^5.5.0 token-transformer@^0.0.33
```

The UI Kit repository also runs this step on pull requests through its "Create tokens" GitHub Action.

## Creating a component

A complete component meets the following criteria:

1. Design tokens are defined as their own set in Figma, in the Tokens Studio plugin (for example `components/button`), and they use references to values defined in the `semantic` set as much as possible.
2. The component has an independent frame in Figma.
3. The component's CSS file uses the generated design tokens as much as possible. See button example below.
4. A component's story connects to the corresponding Figma frame, defined in `config/configma.json`.
5. The component passes WCAG 2 AA.

## Example component

The [button component](https://emulsify-ds.github.io/emulsify-ui-kit/?path=/story/components-button--basic) shows how design tokens connect Figma with the code. Tokens exported from Figma become CSS custom properties in `src/tokens/tokens.scss` (for example `--button-color-bkg` and `--button-padding-x`), and the component's Sass uses them instead of hard-coded values:

```scss
$button-styles: (
  primary: (
    text: var(--button-color-label),
    text-hover: var(--button-color-label-hover),
    bg: var(--button-color-bkg),
    bg-hover: var(--button-color-bkg-hover),
    border: var(--button-border-color),
    border-hover: var(--button-border-color-hover),
    // ...inverse values omitted
  ),
  // clean, disabled ...
);

@mixin button-base {
  & {
    border: var(--button-border-width-border) solid;
    font-weight: var(--button-font-weight-label);
    text-transform: var(--button-text-case);
    border-radius: var(--button-radius);
  }
}

@mixin button-size($size: null) {
  & {
    padding: var(--button-padding-y) var(--button-padding-x);
  }
}
```

See the full [`button.scss`](https://github.com/emulsify-ds/emulsify-ui-kit/blob/main/src/components/button/button.scss) for the color mixin and the `data-button-style` variants.

### Naming tokens

See [this whiteboard](https://www.figma.com/file/l6MIPQCewbIJoKvZpxhAwr/Token-Naming?node-id=0%3A1&t=5IaZF2ZNEoruxEld-1) that outlines the preferred naming convention for design tokens.

### Connecting a component's story to the corresponding Figma frame

Storybook shows the Figma frame in a **Design** tab. This tab needs the designs addon, so install it in your theme first:

```bash
npm install --save-dev @storybook/addon-designs@^11
```

Then add it to `config/emulsify-core/storybook/main.js`:

```js
const configOverrides = {
  addons: ['@storybook/addon-designs'],
};
```

1. In Figma, select the frame to share and activate the Share button (in the upper right hand corner).
2. In the share modal make sure that "Link to selected frame" is checked and activate "Copy link".
3. Open `config/configma.json` and confirm the following:
4. Using this example: `https://www.figma.com/file/[FIGMA_FILE_ID]/[FIGMA_FILE_NAME]?node-id=[NODE_ID]`
5. Confirm that `url` has the correct `FIGMA_FILE_ID` and `FIGMA_FILE_NAME`.
6. Add your component name to the file as a key with the `NODE_ID` being the value.
7. Import `configma.json` into your story (adjust the relative path to your component's depth):

   ```js
   import figma from '../../../config/configma.json';
   ```

8. In the parameters of your story, include `figma.url` plus the component's key, as shown below.

```js
export const basic = {
  args: {
    // ...
  },
  parameters: {
    design: {
      type: 'figma',
      url: figma.url + figma.button,
    },
  },
};
```

The `url` value in `configma.json` ends in `?node-id=`, so each component key only stores the URL-encoded node ID (for example `"button": "22077%3A27"`).
