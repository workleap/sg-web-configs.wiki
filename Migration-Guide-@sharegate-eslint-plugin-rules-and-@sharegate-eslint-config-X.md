# Description
We decided to merge all the following packages: 
- `@sharegate/eslint-plugin-rules`
- `@sharegate/eslint-config-lodash`
- `@sharegate/eslint-config-nextjs`
- `@sharegate/eslint-config-react`
- `@sharegate/eslint-config-recommended`
- `@sharegate/eslint-plugin-rules`
- `@sharegate/eslint-config-sort-imports`
- `@sharegate/eslint-config-strict`
- `@sharegate/eslint-config-typescript`

into `@sharegate/eslint-plugin`.

# Reason of the changes
 This greatly reduce the number of dependencies that you need to add to your project, and simplify the usage and maintenance by a lot. 

# Migration Steps for @sharegate/eslint-plugin-rules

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

# Migration Steps for  @sharegate/eslint-config-X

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

2. Modify your eslint config to extends the proper configurations

**In your `.eslintrc.js` file**
```diff
    extends: [
-        "@sharegate/eslint-config-recommended",
-        "@sharegate/eslint-config-typescript"
-        "@sharegate/eslint-config-sort-imports",
-        "@sharegate/eslint-config-lodash",
-        "@sharegate/eslint-config-strict",
-        "@sharegate/eslint-config-nextjs",
+        "plugin:@sharegate/core", /* RECOMMENDED HAS BEEN RENAMED TO CORE */ 
+        "plugin:@sharegate/typescript",
+        "plugin:@sharegate/sort-imports",
+        "plugin:@sharegate/react",
+        "plugin:@sharegate/lodash",
+        "plugin:@sharegate/nextjs"
    ],
```

## ⚠️The strict package no longer exists.⚠️
You need to manually add the `@sharegate/prefer-cx` rule to your configuration instead

```diff
    extends: [
-        "@sharegate/eslint-config-strict",
    ],
+    "plugins": [
+       "@sharegate"
+    ],
    "rules": {
+       "@sharegate/prefer-cx": "warn"
    }
```