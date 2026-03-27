The ccmjs framework intentionally keeps its core small and flexible.
Instead of introducing additional APIs for many common patterns,
ccmjs relies on **conventions** that define optional meanings for certain
properties in configurations and component API.
These conventions are not strictly required by the framework,
but when followed they enable automatic behavior and interoperability
between components.
Many ccmjs ecosystem components rely on these conventions.

# 🧩 Component Filename

Components follow a strict filename convention to enable
automatic parsing, versioning, and efficient component reuse.

The following format applies to the file name of a ccmjs component:

`ccm.<name>-<major>.<minor>.<patch>[.min].[m]js`

The following rules apply to this format:

- The filename must start with `ccm.`
- `<name>` must:
   - start with a lowercase letter
   - contain only lowercase letters, digits, and underscores
   - not contain hyphens
- `<major>.<minor>.<patch>` follows semantic versioning (three numeric segments)
- `.min` is optional and indicates a minified build
- `.mjs` is the standard file extension (`.js` is also supported for backward compatibility)

Valid:

```
ccm.quiz-1.0.0.mjs
ccm.user_profile-2.3.1.min.mjs
ccm.chat-0.1.0.js
```

Invalid:

```
ccm.quiz.mjs                (missing version)
ccm.my-component-1.0.0.mjs  (hyphen in name)
ccm.Quiz-1.0.0.mjs          (uppercase letter)
```

This convention allows ccmjs to:

- Extract component name and version directly from the filename
- Generate unique component identifiers
- Avoid reloading already registered component versions
- Ensure consistent caching behavior

The filename is therefore considered part of the component's public interface.

# ⚙️ Instance Configuration

Certain properties in instance configurations follow established conventions and are interpreted by ccmjs with specific semantics and processing behavior.
This allows configuration to remain declarative while still enabling structured behavior.

## `ccm`

This property allows overriding the framework version used by the component instance.

Example:

```js
ccm.start("https://ccmjs.github.io/quiz/ccm.quiz.mjs", {
  ccm: "https://ccmjs.github.io/framework/ccm.js",
  feedback: true
});
```

## `config`

A configuration may include a `config` property that references a base configuration.
This base configuration is resolved first and then merged with the local configuration.
Properties defined locally override those from the base configuration.

Example:

```js
{
  config: ["ccm.get", { name: "quiz_configs" }, "default"],  // Referenced base configuration
  feedback: false
}
```

Assume the referenced base configuration resolves to:

```js
{
  feedback: true,
  questions: [
    "2+2?",
    "3+3?"
  ]
}
```

After resolving the base configuration and merging it with the local configuration, the final configuration becomes:

```js
{
  feedback: false,
  questions: [
    "2+2?",
    "3+3?"
  ]
}
```

The local configuration overrides properties from the base configuration (`feedback`),
while all other properties (`questions`) are inherited unchanged.
The merge is performed before dependency resolution and mapper execution.

A base configuration may itself contain another `config` property.
In this case, the resolution process continues recursively until a configuration without a `config` property is reached.

This mechanism enables:

- Configuration inheritance
- Reusable configuration templates
- Shared configuration presets
- Separating configuration data from component code

Because base configurations can be loaded via dependencies, they may originate from:

- Local files
- Remote datastores
- Other components

The `config` property is not part of the final instance configuration, but is only used during configuration resolution.

## `ignore`

This property can be used to exclude parts of a configuration from dependency resolution.
Any value inside the `ignore` object is left unchanged, even if it contains a dependency.

Example:

```js
{
  ignore: {
    hello: ["ccm.start", "https://ccmjs.github.io/hello/ccm.hello.mjs", { name: "Mika" }]
  }
}
```

After instance creation, the value remains unresolved:

```js
this.ignore.hello
// ["ccm.start", "https://ccmjs.github.io/hello/ccm.hello.mjs", { name: "Mika" }]
```

This also applies when the value is a direct dependency and not wrapped in an object.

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

## loading

A component configuration may optionally contain a property `loading`.

This property allows defining a custom loading indicator that is shown
while the component instance is being created and its dependencies are resolved.

If no custom loading indicator is provided, a default loading indicator
from `ccm.helper.loading()` is used.

The loading indicator is rendered immediately when the component is embedded
and remains visible until the component instance is ready.

### Usage

The `loading` property can be defined as a function that returns a DOM element:

```js
ccm.start("./ccm.app.mjs", {
   loading: () => {
      const el = document.createElement("div");
      el.textContent = "Please wait...";
      return el;
   }
});
```

The returned element will be inserted into the component’s web page area.

### Default Behavior

If no `loading` property is defined, the framework uses a minimal built-in loading indicator:

```js
ccm.helper.loading();
```

The default implementation is lightweight, self-contained, and does not rely on external CSS.

### Characteristics

* The loading indicator is shown during instance creation.
* It is removed automatically when the component is ready.
* The loading indicator is optional and can be omitted entirely.
* Custom implementations may return any DOM element.

### Use Cases

The `loading` convention is useful for:

* providing visual feedback while dependencies are loaded
* displaying progress indicators for remote data access
* customizing the initial user experience of a component

## mapper

When creating a component instance, the configuration may optionally contain a `mapper` property.

A mapper allows transforming the configuration before it is applied to the created component instance.
This is useful when connecting components that use different configuration structures.
Configuration structures can therefore be adapted **purely declaratively**, without modifying component code.
Independent components can be integrated even if their configuration schemas do not match.

The mapper is executed **after dependency resolution** and **before the instance initialization phase**.
Internally this feature uses `ccm.helper.mapObject()`.

### Mapping Object

A mapper can be defined as an object that maps source paths to target paths using dot notation.

Example:

```js
ccm.start("ccm.statistics.mjs", {

  result: ["ccm.get", { name: "quiz_results" }, "quiz1"],

  mapper: {
    "result.score": "points",
    "result.max": "total"
  }

});
```

The mapping uses `ccm.helper.deepValue()` internally.

The example above results in the following configuration before the component instance is initialized:

```js
{
  result: {...},
  points: 8,
  total: 10
}
```

### Mapping Function

Instead of a mapping object, the mapper can also be a function.

The function receives the resolved configuration and must return the transformed configuration.

Example:

```js
mapper: config => ({
  ...config,
  percentage: Math.round(
    config.result.score / config.result.max * 100
  )
})
```

### Mapper Dependencies

Like any other configuration property, the mapper itself can be provided via a dependency.

Example:

```js
mapper: ["ccm.load", "./mapper.mjs#transform"]
```

The dependency is resolved during configuration processing.

### Execution Order

The mapper is applied in the following order during instance creation:

```
resolve dependencies
        ↓
apply mapper
        ↓
integrate configuration into instance
        ↓
instance initialization
```

### Use Cases

Declarative configuration mapping is particularly useful when:

- connecting components with different configuration schemas
- adapting data structures returned by a datastore
- building reusable adapters between independent components

## Lifecycle Callbacks

Lifecycle callbacks are optional configuration properties.
The exact behavior and invocation timing depend on the component implementation.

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
into larger app workflows.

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

## shadow

The property `shadow` controls how the component's DOM is encapsulated.

Possible values:

| Value | Behavior |
|------|---------|
| `"open"` | creates an open Shadow DOM |
| `"closed"` | creates a closed Shadow DOM |
| `false` | disables Shadow DOM |

Example:

```js
{
  shadow: "open"
}
```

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

# 🔌 Instance API

## config

Every ccmjs instance exposes the configuration used for its creation via the property `this.config`.
The value is stored as a JSON string representing the resolved configuration that was applied to the instance.

Example:

```js
console.log(this.config);
```

Example output:

```js
'{"feedback":true,"questions":[...]}'
```

### Characteristics

- The configuration is stored after dependency resolution.
- The value represents the final configuration used to create the instance.
- It is stored as a JSON string to ensure that the configuration can be easily serialized.

### Use Cases

The configuration snapshot can be useful for:

- debugging component instances
- reproducing app states
- exporting app setups
- logging instance configurations
- extracting apps from complex compositions
- share app via bookmarklet

## getAppState()

Interactive components typically expose a method `getAppState()`.

This method returns the current app state produced by
user interaction with the component.

The returned object contains all user-dependent data that represents
the current state of the app.

In addition to app state, there is also UI state in apps.
UI state is typically managed internally by the component.

Depending on the app requirements it may optionally be:

- kept in memory (default)
- included in the app state (`getAppState()`)
- stored in a datastore (`ccm.store()`)
- persisted in browser storage (localStorage / sessionStorage)
- encoded in routing state

ccmjs deliberately does not specify how UI state is managed.

## meta

A ccmjs component instance may optionally expose app metadata via the property `instance.meta`.
Metadata describes the app itself and is independent of both the component configuration and the runtime app state.
Typical metadata may include information such as:

- title
- description
- icon
- author
- categories
- tags

Example metadata object:

```js
{
  title: "Math Quiz",
  description: "A simple quiz for practicing basic arithmetic.",
  icon: "quiz.png",
  categories: ["education", "math"]
}
```

Metadata is typically provided by platforms such as the Digital Makerspace.
It should not contain runtime app data.

# 🔒 Reserved Properties

The following property names are reserved by the framework and should not be used
in component configurations because they are used internally by ccmjs instances.

- `children`
- `component`
- `element`
- `host`
- `inner`
- `init`
- `instance`
- `meta`
- `parent`
- `ready`
- `root`
- `start`

Using these names in configurations may overwrite internal instance properties.

# 🧭 Convention Philosophy

Conventions in ccmjs follow three principles:

1. **Optional**  
   Components may ignore them completely.

2. **Composable**  
   Conventions allow independent components to interoperate.

3. **Minimal**  
   The core framework does not enforce app architecture.

Instead, conventions provide lightweight coordination mechanisms
for component ecosystems.

ccmjs apps are composed by orchestrating independent components through shared datastores, lifecycle callbacks, and runtime DOM composition.