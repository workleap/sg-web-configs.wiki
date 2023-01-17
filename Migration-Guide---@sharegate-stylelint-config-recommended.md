# Description 
We renamed @sharegate/stylelint-config-recommended to @sharegate/stylelint-plugin

# Reason of the changes

The stylelintconfig had the "recommended" word in the package name. Therefore, if we wanted to do a new configuration, we would need a new package. Having only one generic package allow us to add configurations without adding new npm packages. However, at the moment, there is still only one configuration. Changing the config to plugin also allows us to create new stylelint rules and deploy them in the app in the same stylelint package

# Migration Steps 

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
+    extends: "@sharegate/stylelint-plugin",
    defaultSeverity: "warning",
};
```
