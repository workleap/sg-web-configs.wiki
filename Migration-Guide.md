# @sharegate/browserslist-config-recommended

## Description/Reason of the changes
We renamed `@sharegate/browserslist-config-recommended` to `@sharegate/browserslist-config`

The browserlist config had the "recommended" word in the package name. Therefore, if we wanted to do a new configuration for admin app where we support less browser, we would need a new package. Having only one generic package allow us to add configurations without adding new npm packages. However, at the moment, there is still only one configuration

## Migration Steps
1. Start by changing the dev dependencies in your package json. Then, run your install command `npm i` or `yarn`.
```diff
-"@sharegate/browserslist-config-recommended": "3.0.0"
+"@sharegate/browserslist-config": "[CURRENT_VERSION]"
```

2. Modify your browserslist config to extends the proper package

**In your `package.json` file**
```diff
"browserslist": [
-    "extends @sharegate/browserslist-config-recommended"
+    "extends @sharegate/browserslist-config"
]
```

**Or in your `.browserlistrc` file**
```diff
-extends @sharegate/browserslist-config-recommended
+extends @sharegate/browserslist-config
```


# @sharegate/stylelint-config-recommended

1. Start by changing the dev dependencies in your package json. Then, run your install command `npm i` or `yarn`.
```diff
-"@sharegate/stylelint-config-recommended": "6.0.0"
+"@sharegate/stylelint-plugin": "[CURRENT_VERSION]"
```

2. Modify your stylelint config to extends the proper package

**In your `.stylelintrc.js` file**
```diff
/** @type {import('stylelint').Config} */
module.exports = {
-    extends: "@sharegate/stylelint-config-recommended",
+    extends: "@sharegate/stylelint-config",
    defaultSeverity: "warning",
};
```

# @sharegate/eslint-plugin-rules

1. Start by changing the dev dependencies in your package json. Then, run your install command `npm i` or `yarn`.
```diff
-"@sharegate/eslint-plugin-rules": "1.4.0"
+"@sharegate/eslint-plugin": "[CURRENT_VERSION]"
```

2. Modify your eslint config to extends the proper plugin

**In your `.eslintrc.js` file**
```diff
/** @type {import('eslint').Linter.Config} */
module.exports = {
-    plugins: ["@sharegate/rules"],
+    plugins: ["@sharegate"],
     rules: {
-        "@sharegate/rules/prefer-cx": "warn",
+        "@sharegate/prefer-cx": "warn",
     }

};
```

# @sharegate/eslint-config-X

We decided to merge all the following packages: 
- `@sharegate/eslint-config-lodash`
- `@sharegate/eslint-config-nextjs`
- `@sharegate/eslint-config-react`
- `@sharegate/eslint-config-recommended`
- `@sharegate/eslint-plugin-rules`
- `@sharegate/eslint-config-sort-imports`
- `@sharegate/eslint-config-strict`
- `@sharegate/eslint-config-typescript`

into `@sharegate/eslint-plugin`. This greatly reduce the number of dependencies that you need to add to your project, and simplifie the usage and maintenance by a lot. 

1. Start by changing the dev dependencies in your package json. Then, run your install command `npm i` or `yarn`.
```diff
- "@sharegate/eslint-config-lodash": "1.1.0",
- "@sharegate/eslint-config-nextjs": "3.0.1",
- "@sharegate/eslint-config-react": "3.0.1",
- "@sharegate/eslint-config-recommended": "3.0.1",
- "@sharegate/eslint-config-sort-imports": "1.1.0",
- "@sharegate/eslint-config-strict": "1.1.0",
- "@sharegate/eslint-config-typescript": "4.0.1",
+ "@sharegate/eslint-plugin": "[CURRENT_VERSION]"
```

2. Then, in your
