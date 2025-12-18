ccmjs is designed to support long-lived, modular web applications without version conflicts.
To achieve this, framework versions and component versions are **strictly isolated at runtime**.


## Component Binding

Each CCM component explicitly references the ccmjs version it depends on.
As a result a component is always instantiated by its own framework version.

## Automatic Version Resolution

If a component reuses another component that depends on a different ccmjs version, then the required framework version is automatically loaded and the reused component is instantiated in its own namespace.

Multiple framework and component versions can coexist on the same web page without interference.

## Declarative Entry Point

The `<ccm>` custom element is defined once and acts as a version-agnostic entry point for declarative embedding.
Internally, embedding is delegated to the appropriate framework version.


***


## Overview

Versioning and dependency management are a fundamental challenge in large-scale web applications.
Traditional JavaScript frameworks typically rely on a single global runtime and a shared dependency graph,
which often leads to version conflicts, tight coupling, and complex build pipelines.

CCM addresses these issues by treating framework versions and component versions as isolated, first-class entities.
This enables multiple versions of the framework and multiple versions of the same component to coexist on the same web page without conflict.

## Framework Versioning

The ccmjs framework itself is fully versioned.
The currently active framework version can be queried programmatically:

```html
<!DOCTYPE html>
<meta charset="UTF-8">
<body>
<script src="https://ccmjs.github.io/framework/versions/ccm-28.0.0.js"></script>
<script>
  console.log(ccm.version());  // '28.0.0'
</script>
```

Each version of ccmjs is a self-contained framework instance.
There is no global singleton that forces all components to share the same runtime.

As a result, different parts of a web page may operate on different ccmjs versions simultaneously.

## Global Namespace

ccmjs uses a single global object, `window.ccm`, as a version registry.

The first ccmjs version loaded on a web page initializes this object.
Each additional framework version registers itself under its own version key.

Example:

```js
window.ccm = {
  "27.5.0": { /* ccmjs v27.5.0 */ },
  "28.0.0": { /* ccmjs v28.0.0 */ }
};
```

Each entry represents a fully independent framework instance.
Every ccmjs version operates exclusively within its own namespace.

## Component Versioning

Each CCM component is uniquely identified by its name and may optionally declare a version:

```js
export const component = {
  name: 'quiz',
  version: [2, 1, 0],
  ccm: 'https://ccmjs.github.io/framework/ccm.js',
  config: {/*...*/},
  Instance: function () {
    this.start = async () => {/*...*/};
  }
};
```

If the `version` is omitted, the component is treated as the _latest_ version.

Component versions are not merely informational.
They are part of the component’s identity and affect loading, instantiation, and dependency resolution.

## Binding Between Components and Framework Versions

Every CCM component explicitly references the ccmjs framework version it is built for.
This reference establishes a permanent binding between the component and a specific framework version.
Each component instance is permanently bound to the exact ccmjs version it was instantiated with.

## Namespace and Isolation

A central design principle of CCM is strict isolation.

Each unique combination of `ccmjs version`, `component name` and `component version` forms its own isolated namespace.

There is no shared global state between versions, no accidental overwriting of components and no accidental overwriting of components.