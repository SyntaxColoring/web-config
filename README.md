## Overview

This repo has my preferred linting and formatting configurations for my web projects.

## Adding these configs to a project

These configs are meant to be copy-pasted into each project.

### Install dependencies

```sh
npm install --save-dev eslint @eslint/js typescript-eslint typescript

npm install --save-dev --save-exact prettier
npm install --save-dev @ianvs/prettier-plugin-sort-imports

# For React projects:
npm install --save-dev eslint-plugin-react-hooks eslint-plugin-react-refresh
```

If the project template came with any other plugins, uninstall them.

### Copy the configs

Copy [`eslint.config.js`](./eslint.config.js) and [`prettier.config.js`](./prettier.config.js) into the project's root. Delete any old `.prettierrc` or other ESLint or Prettier config files.

Delete the React parts if the project isn't using React.

### Configure TypeScript

TypeScript config tends to be environment-dependent, so we leave it to the project starter template. However:

- Make sure `"strict": true` is set.
- Some starter templates include things like `noUnusedLocals` and `noFallthroughCasesInSwitch`. Those should be covered by the lint config here, so you don't need them.

### Add conventional package.json scripts

Add these scripts to your `package.json`:

```json
"scripts": {
  "check": "npm run check-types && npm run check-lint && npm run check-format",
  "check-types": "tsc",
  "check-lint": "eslint --max-warnings 0",
  "check-format": "prettier --check .",
  "fix-lint": "eslint --fix",
  "fix-format": "prettier --write ."
}
```

## Making changes

Run `npm install` in this repo to get type hinting, etc. Run `npm run check` before pushing.
