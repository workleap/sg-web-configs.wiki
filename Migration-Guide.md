# @sharegate/browserslist-config-recommended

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