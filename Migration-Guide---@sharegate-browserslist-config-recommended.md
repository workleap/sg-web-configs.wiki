# Description
We renamed `@sharegate/browserslist-config-recommended` to `@sharegate/browserslist-config`

# Reason of the changes
The browserlist config had the "recommended" word in the package name. Therefore, if we wanted to do a new configuration for admin app where we support less browser, we would need a new package. Having only one generic package allow us to add configurations without adding new npm packages. However, at the moment, there is still only one configuration

# Migration Steps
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

