# Helper Functions

The `ccm.helper` namespace provides a set of utility functions for
working with configurations, dependencies, data structures, and
ccmjs-specific concepts.

------------------------------------------------------------------------

## 🧰 Object & Data Utilities

  -----------------------------------------------------------------------
  Helper                      Description
  --------------------------- -------------------------------------------
  `clone`                     Deep copy of arrays and plain objects
                              (cycle-safe, preserves special objects).

  `deepValue`                 Get, set, or delete nested values via dot
                              notation.

  `integrate`                 Merge priority data into a dataset using
                              dot notation (**mutates target**).

  `mapObject`                 Transform object structure using mapping
                              rules or a function.

  `stringify`                 Serialize to strict JSON (removes
                              functions, DOM, instances, etc.).
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 🔍 Type Checks

  -----------------------------------------------------------------------
  Helper                      Description
  --------------------------- -------------------------------------------
  `isObject`                  Checks for object (excluding arrays and
                              `null`).

  `isKey`                     Validates ccmjs keys and compound keys.

  `isDataset`                 Checks for valid dataset (`{ key: ... }`).

  `isDependency`              Detects declarative ccmjs dependencies.

  `isComponent`               Validates component structure.

  `isInstance`                Checks for ccmjs instance.

  `isFramework`               Checks for ccmjs core instance.

  `isStore`                   Checks for datastore API.

  `isNonCloneable`            Detects values that must not be cloned
                              (DOM, instances, etc.).
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## ⚙️ Configuration Handling

  -----------------------------------------------------------------------
  Helper                      Description
  --------------------------- -------------------------------------------
  `prepareConfig`             Resolves config dependencies, base configs,
                              and applies priority merging.

  -----------------------------------------------------------------------

Priority order:

defaults \< base \< local

------------------------------------------------------------------------

## 🔗 Dependency Resolution

  -----------------------------------------------------------------------
  Helper                      Description
  --------------------------- -------------------------------------------
  `solveDependency`           Resolves a single ccmjs dependency.

  `solveDependencies`         Recursively resolves all dependencies in a
                              structure.
  -----------------------------------------------------------------------

Errors are collected, warnings logged, and partial results preserved.

------------------------------------------------------------------------

## 🔎 Querying & Filtering

  Helper       Description
  ------------ -------------------------------------------------
  `isSubset`   Checks if an object matches a query definition.
  `runQuery`   Filters objects using `isSubset`.

Supports dot notation, truthy checks, undefined checks, and RegExp
strings.

------------------------------------------------------------------------

## 🗄️ Datastore Utilities

  Helper              Description
  ------------------- ------------------------------------------------
  `datasetsToStore`   Converts dataset arrays into datastore format.
  `generateKey`       Generates a unique, URL-safe key.

------------------------------------------------------------------------

## 🌳 Instance Utilities

  Helper              Description
  ------------------- ---------------------------------------------
  `findInAncestors`   Finds a property in the instance hierarchy.
  `findRoot`          Returns the root instance.

------------------------------------------------------------------------

## 🧱 DOM & UI Utilities

  Helper      Description
  ----------- -------------------------------------------------------
  `loading`   Creates a default loading indicator element.
  `embed`     Parses `<ccm-app>` and starts the component instance.

------------------------------------------------------------------------

## 📦 Component Utilities

  -----------------------------------------------------------------------
  Helper                      Description
  --------------------------- -------------------------------------------
  `parseComponentURL`         Extracts name, version, index, and metadata
                              from a component URL.

  -----------------------------------------------------------------------

------------------------------------------------------------------------

## ⭐ Most Commonly Used Helpers

  Helper                Typical Use Case
  --------------------- -------------------------------------------------
  `clone`               Avoid side effects when working with configs
  `prepareConfig`       Merge configuration layers before instantiation
  `solveDependencies`   Resolve runtime dependencies in configs
  `stringify`           Persist or share app configurations
  `deepValue`           Access or modify nested configuration values

------------------------------------------------------------------------

## 💡 Notes

All helpers are available via:

ccm.helper.`<function>`{=html}

Mutating helpers are explicitly documented. Prefer helpers over custom
implementations.

------------------------------------------------------------------------

## 🧠 Summary

The `ccm.helper` namespace provides a compact and powerful toolkit for
configuration processing, dependency resolution, data transformation,
and framework-aware utilities.
