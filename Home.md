Welcome to the sg-web-configs wiki!

# Why we merged all our configs into a single repo

Before the merge, we had: 

- Repository `gsoft-inc/sg-browserslist` that publishes the NPM package named `@sharegate/sg-browserslist-recommended`
- Repository`gsoft-inc/sg-stylelint` that publishes the NPM package named `@sharegate/sg-stylelint-config`
- Repository `gsoft-inc/sg-eslint` that publishes the following NPM packages: 
    - `@sharegate/eslint-config-lodash`
    - `@sharegate/eslint-config-nextjs`
    - `@sharegate/eslint-config-react`
    - `@sharegate/eslint-config-recommended`
    - `@sharegate/eslint-plugin-rules`
    - `@sharegate/eslint-config-sort-imports`
    - `@sharegate/eslint-config-strict`
    - `@sharegate/eslint-config-typescript`

That is already 10 packages that we need to add to every single project we create. 

- I wanted to add 4 new eslint configs (Storybook, Jest, React Testing Library and  MDX). That would of been 4 new NPM package
- I also wanted to add configuration for postcss, which would of created 1 repo and 1 new package
- I wanted to add shared typescript configurations, which would of created 1 repo and 1 new package

In order to simplify the maintenance, i've created a monorepo with all our shared configurations, and reduced the number of NPM package exposed. 

# Migrating old Configuration packages

If you want to migrate old packages to the new one and are looking for the Migration Guide, they are right here: 
- [@sharegate/eslint-plugin-rules and @sharegate/eslint-config-X](https://github.com/gsoft-inc/sg-web-configs/wiki/Migration-Guide-@sharegate-eslint-plugin-rules-and-@sharegate-eslint-config-X)
- [@sharegate/stylelint-config-recommended](https://github.com/gsoft-inc/sg-web-configs/wiki/Migration-Guide---@sharegate-stylelint-config-recommended)
- [@sharegate/browserslist-config-recommended](https://github.com/gsoft-inc/sg-web-configs/wiki/Migration-Guide---@sharegate-browserslist-config-recommended)

# Improvement done while creating this new repo
- Every configuration is now in TypeScript
- The mono repo is linted by it's own eslint configuration package
- Added some unit tests to the eslint plugin
- Added a CI to validate that the linting and the tests are OK
- Added the dependency `changeset` which allow anyone to trigger a release of the packages via a pull request. This will also let the contributor decide the release notes as well.
