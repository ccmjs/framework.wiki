The `ccm.helper` namespace provides utility functions used internally by the framework and available to component developers.

This page gives an overview of available helper functions and their purpose.

👉 For detailed behavior, parameters, and edge cases, refer to the actual implementation in the source code:  
https://github.com/ccmjs/framework/blob/main/ccm.js

All helpers are available via:

```js
ccm.helper.<function>
```

# 🧱 Data & Object Utilities

| Function | Description |
|----------|-------------|
| `clone` | Creates a deep copy of a value |
| `integrate` | Merges priority data into a dataset |
| `mapObject` | Maps values from one object structure to another |
| `stringify` | Serializes a value into JSON |

# 🔍 Validation

| Function | Description |
|----------|-------------|
| `isComponent` | Checks if a value is a ccmjs component |
| `isDataset` | Checks if a value is a dataset |
| `isInstance` | Checks if a value is a component instance |
| `isDependency` | Checks if a value is a dependency |
| `isStore` | Checks if a value is a datastore accessor |
| `isKey` | Checks if a value is a valid key |
| `isObject` | Checks if a value is an object |
| `isNonCloneable` | Checks if a value should not be cloned |

# 🔗 Dependency System

| Function | Description |
|----------|-------------|
| `solveDependency` | Resolves a single dependency |
| `solveDependencies` | Resolves dependencies in a structure |
| `prepareConfig` | Prepares configuration before dependency resolution |

# 🧭 Instance Navigation

| Function | Description |
|----------|-------------|
| `findRoot` | Returns the root instance |
| `findInAncestors` | Searches for a property in the instance hierarchy |

# 📦 Data Handling

| Function | Description |
|----------|-------------|
| `datasetsToStore` | Converts datasets into store-compatible format |
| `runQuery` | Filters objects using a query |

# ⚙️ Framework Integration & Misc

| Function | Description |
|----------|-------------|
| `embed` | Embeds a component via `<ccm-app>` |
| `generateKey` | Generates a unique key |
| `parseComponentURL` | Extracts metadata from a component URL |
| `loading` | Creates a loading indicator element |
| `deepValue` | Gets, sets, or deletes nested values via dot notation |
