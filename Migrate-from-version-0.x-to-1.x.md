1. (Suggestion) Commit any current changes. Would also recommend creating a new branch.
2. Update packages to the latest supported version
  * `@typescript-eslint/eslint-plugin` from `5.x` to `6.x`
  * `@typescript-eslint/parser` from `5.x` to `6.x`
  * `eslint` to `8.x`
  * `eslint-config-ghu` to `1.x`
  * `eslint-plugin-eslint-comments` to `3.x`
  * `eslint-plugin-import` to `2.x`
  * `prettier` from `2.x` to `3.x`
3. Add `env` config to your `.eslintrc.js` (top level) if not already present. Configure to the environment your are developing for
```js
module.exports = {
  env: {
    node: true,
    browser: true,
  },
  ...
}
```
4. Change `parserOptions.project` to `true`.
5. Remove any `eslint:recommended` or `typescript-eslint:x` configs from `extends`. They are redundant and may cause conflicts with this configuration. If you to extend any configuration, place the `ghu` configuration last.
6. If you have overridden/disabled any of the rules in this configuration, consider removing the override and see if it is still causing issues. Many of the most annyoing/less useful rules have been disabled in this update and a few rules have had their configuration updated.
7. (Suggestion) Commit changes before performing lint fixes.
8. Run the `eslint` command (or `npm run lint` if you have configured it) to see the impact of this updated configuration on your codebase. You can also run with the `--fix` flag to auto-fix rules where possible. Keep in mind that this will likely result in large diffs in your codebase.

[See the list of changes in the changelog](https://github.com/goransh/eslint-config-ghu/blob/master/changelog.md)