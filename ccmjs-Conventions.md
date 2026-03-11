# Overview

The ccmjs framework intentionally keeps its core small and flexible.

Instead of introducing additional APIs for many common patterns,
ccmjs relies on **conventions** that define optional meanings for certain
configuration properties.

These conventions are not strictly required by the framework,
but when followed they enable automatic behavior and interoperability
between components.

Many ccmjs ecosystem components rely on these conventions.

# Configuration Conventions

Several configuration properties have commonly accepted meanings
within the ccmjs ecosystem.

## user

The property `user` is conventionally used to reference a **user component instance**.

Example:

```js
{
  user: ["ccm.start", "./ccm.user.mjs"]
}
```

When multiple components in a dependency tree require authentication,
only the **highest user instance in the tree** typically renders a login UI.

Lower instances detect the parent user instance and reuse its authentication state.

This avoids rendering multiple login interfaces in nested components.

## lang

The property `lang` is conventionally used to reference a **language component instance**
that provides internationalization support.

Example:

```js
{
  lang: ["ccm.start", "./ccm.lang.mjs"]
}
```

Similar to the `user` convention, only the highest language instance in a component tree
usually renders a language selection UI.

Child components inherit the language context automatically.

## mapper

The property `mapper` allows **declarative configuration transformation**.

The mapper is applied automatically during instance creation
after dependency resolution but before instance initialization.

Example:

```js
{
  result: ["ccm.get", { name: "quiz_results" }, "quiz1"],

  mapper: {
    "result.score": "points",
    "result.max": "total"
  }
}
```

The mapping adapts configuration structures between independent components.

The mapper can be:

* a mapping object
* a mapping function
* a dependency resolving to an object or function

Internally this feature uses `ccm.helper.mapObject()`.

## Lifecycle Callback Conventions

Certain configuration properties are commonly used for lifecycle callbacks.

### onstart

Executed after the component instance has started.

Example:

```js
{
  onstart: instance => {
    console.log("Component started", instance);
  }
}
```

### onchange

Executed when component state changes.

### onfinish

Executed when a component finishes its main task.

Example:

```js
{
  onfinish: result => {
    console.log("Result:", result);
  }
}
```

These callback conventions allow components to integrate easily
into larger application workflows.

# Convention Philosophy

Conventions in ccmjs follow three principles:

1. **Optional**  
   Components may ignore them completely.

2. **Composable**  
   Conventions allow independent components to interoperate.

3. **Minimal**  
   The core framework does not enforce application architecture.

Instead, conventions provide lightweight coordination mechanisms
for component ecosystems.