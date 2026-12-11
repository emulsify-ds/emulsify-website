---
title: Connecting Figma to a GitHub repository
pageTitle: Connecting Figma to a GitHub repository
description: How to connect Tokens Studio to a GitHub repository for the Emulsify UI Kit.
---

The Emulsify UI Kit keeps its design tokens in Figma with the [Tokens Studio](https://tokens.studio/) plugin. This guide connects Tokens Studio to a GitHub repository so tokens flow from Figma into your theme. You need a GitHub repository and a GitHub personal access token.

## If you already have a GitHub account and a GitHub repository, skip to step 3

### 1. Create a GitHub account

Go to <https://github.com/signup> and create an account.

### 2. Create a new repository

Go to <https://github.com/new> and create a new repository. Give it any name you like, make it public or private and initialize it with a README. Tokens Studio can't sync to an empty repository.

### 3. Generate your Personal Access Token

Go to [Personal Access Tokens](https://github.com/settings/tokens), or click your avatar in the top right, go to `Settings` > `Developer Settings` > `Personal Access Tokens`.

You can either create a personal access token with the older **'Classic'** scopes, or with **'Fine-grained tokens'** scope:

- **Classic**: Generate a new token and select scope `repo`, decide for yourself when that token should expire. Scroll down and click `Generate token`.

- **Fine-grained tokens**: Generate a new token, decide for yourself when that token should expire. Select the repos you want to allow access for, and under 'Repository permissions' make sure the option `Contents` has `Read and write` selected. Scroll down and click `Generate token`.

Once you've created your token, copy the token, you'll need it in a second and won't see it again if you close the page.

Never share this token with anyone who shouldn't have access to your repository. Treat it like a password.

### 4. Add GitHub as a sync provider in Tokens Studio

In Figma, open the Tokens Studio plugin and go to **Settings**. Under **Sync providers**, select **Add new**, then choose **GitHub** and fill in:

- **Name**: any label (it's only shown in the plugin UI)
- **Personal access token**: the token you just created
- **Repository (owner/repo)**: for example `my-org/my-theme`
- **Branch**: your default branch (probably `main`)
- **Token storage location (file/folder path)**: for the Emulsify UI Kit, use `src/tokens/figma.tokens.json`
- **Base URL**: only needed for GitHub Enterprise Server

Use the file option, not a folder. The UI Kit's build scripts expect all token sets in one file at `src/tokens/figma.tokens.json`. Syncing to a folder of files needs a paid Tokens Studio plan, and the UI Kit scripts don't support it.

### 5. Push your initial set of tokens

When you save the sync provider, the plugin compares your tokens with the repository and asks you to push or pull.

To push, add a commit message, e.g. "Initial commit".

If you're adding a repository that already contains tokens, the plugin will ask you if you want to pull the latest tokens. This will overwrite your locally stored tokens, so make sure to back these up if you don't want them to get removed.

### 6. Push or pull changes

Whenever you change tokens in Tokens Studio, push them to GitHub from the plugin and add a commit message. To get the latest changes, pull from GitHub. The plugin shows push and pull indicators when your local tokens differ from the repository.

With a paid Tokens Studio plan you can also choose or create the branch you push to, so you can try new tokens without overwriting the live ones.

### 7. Build the tokens into CSS

After Tokens Studio pushes `src/tokens/figma.tokens.json`, pull the changes into your theme and generate the CSS custom properties your components use:

```bash
npm run tokens:build
```

This writes `src/tokens/transformed.tokens.json` and `src/tokens/tokens.scss`. In the Emulsify UI Kit repository, the "Create tokens" GitHub Action runs this step on every pull request and commits the result.

The script needs two dependencies. Install them in your theme before the first run:

```bash
npm install --save-dev style-dictionary@^5.5.0 token-transformer@^0.0.33
```

Projects created with `emulsify init` already have the `tokens:build` script. Themes generated with `drush emulsify` (Whisk) don't, so add these scripts to your theme's `package.json`:

```json
"style-dictionary:build": "node ./src/tokens/tokensTransform.mjs",
"tokens:build": "npm run tokens:transform && npm run style-dictionary:build",
"tokens:transform": "token-transformer ./src/tokens/figma.tokens.json ./src/tokens/transformed.tokens.json"
```

## Further reading

- [Tokens Studio GitHub sync documentation](https://docs.tokens.studio/token-storage/remote/sync-git-github)
