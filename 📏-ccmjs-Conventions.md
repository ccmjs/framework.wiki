The ccmjs framework intentionally keeps its core small and flexible.
Instead of introducing additional APIs for many common patterns,
ccmjs relies on **conventions** that define optional meanings for certain
properties in configurations and instance API.

These conventions are not strictly required by the framework,
but when followed they enable automatic behavior and interoperability
between components.
Many ccmjs ecosystem components rely on these conventions.

# 🧩 Component Filename

Components follow a strict filename convention to enable
automatic parsing, versioning, and efficient component reuse.

The following format applies to component filenames:

`ccm.<name>[-<major>.<minor>.<patch>][.min].[m]js`

The following rules apply to this format:

* The filename must start with `ccm.`
* `<name>` must:
   * start with a lowercase letter
   * contain only lowercase letters, digits, and underscores
   * not contain hyphens
* `<major>.<minor>.<patch>` follows semantic versioning (three numeric segments)
* `.min` is optional and indicates a minified build
* `.mjs` is the standard file extension (`.js` is also supported for backward compatibility)

Valid:

```
ccm.quiz-1.0.0.mjs
ccm.user_profile-2.3.1.min.mjs
ccm.chat.js
```

Invalid:

```
ccm.my-component-1.0.0.mjs  (hyphen in name)
ccm.Quiz-1.0.0.mjs          (uppercase letter)
```

This convention allows ccmjs to:

* Extract component name and version directly from the filename
* Generate unique component identifiers
* Avoid reloading already registered component versions
* Ensure consistent caching behavior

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

This mechanism enables reusable and composable configurations, including:

* Inheritance
* Shared templates
* External configuration sources

Because base configurations can be loaded via dependencies, they may originate from:

* Local files
* Remote datastores
* Other components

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

This also applies when the value itself is a dependency (not wrapped in an object).

## `mapper`

A configuration may include a `mapper` that transforms the configuration
before it is applied to the instance.

This enables declarative adaptation of configuration structures,
for example when connecting components with different schemas.

The mapper is applied after dependency resolution and before instance initialization.
A mapper can be defined as an object that maps source paths to target paths:

```js
ccm.start("ccm.statistics.mjs", {
  result: ["ccm.get", { name: "quiz_results" }, "quiz1"],
  mapper: {
    "result.score": "points",
    "result.max": "total"
  }
});
```

Resulting configuration:

```js
{
  result: {...},
  points: 8,
  total: 10
}
```

Alternatively, the mapper can be a function:

```js
mapper: config => ({
  ...config,
  percentage: Math.round(
    config.result.score / config.result.max * 100
  )
})
```

The mapper itself may also be provided via a dependency:

```js
mapper: ["ccm.load", "./mapper.mjs#transform"]
```

## `extensions`

A configuration may include `extensions` to extend component behavior at defined
lifecycle phases, actions or state transitions. The property accepts a single
function or an array of functions; an empty array disables extensions.

Each extension receives an event object with two properties:

* `app` — Reference to the component instance
* `type` — Name of the event (e.g. `"start"`, `"render"`, `"finish"`)

Extensions access application state through `app.state`, where provided by the
component, and the rendered DOM through `app.element`. They can use the component's
public API to extend behavior without modifying its implementation.

Example configuration:

```js
extensions: [
  ({ app, type }) => {
    if (type === "start") console.log("Started", app);
  },
  async ({ app, type }) => {
    if (type === "finish") console.log("Result:", app.state);
  }
]
```

Reusable extensions may also be loaded as module dependencies:

```js
extensions: [
  ["ccm.load", "./extensions.mjs#logEvents"],
  ["ccm.load", "./extensions.mjs#saveResult"]
]
```

The module exports functions with the same signature, for example:

```js
export function logEvents({ app, type }) {
  console.log(type, app.state);
}
```

The component dispatches events through [`emit(type)`](#emittype), awaiting
extensions sequentially in configuration order. Place extensions that prepare
state before those that consume it. An extension should return or await its
asynchronous work so that later extensions see the completed changes.

Available event types, their timing and the accessible state depend on the
component and must be documented by it. The framework does not automatically
invoke extensions; supporting components implement `emit()` and call it at the
appropriate points.

## `root`

The `root` property controls how the component's DOM is encapsulated and isolated.

Possible values:

| Value | Behavior |
|-------|----------|
| `"open"` *(default)* | Creates an open Shadow DOM |
| `"closed"` | Creates a closed Shadow DOM |
| `false` | Disables Shadow DOM |

If Shadow DOM is disabled, `this.host` directly contains `this.element`, without an intermediate Shadow Root.

## `user`

The `user` property is a convention used for authentication in remote datastores.

If a component instance provides a `user` property, it is automatically discovered by child instances via the component hierarchy.
This is used by `ccm.store()` when working with a remote datastore to attach authentication information to server requests.
The `user` instance is resolved using:

```js
ccm.helper.findInAncestors(this, "user")
```

This allows authentication to be defined once at a higher level and reused by all nested components.

A user instance is expected to provide the following methods:

* `isLoggedIn()` — Returns whether a user is currently authenticated
* `login()` — Initiates a login process
* `logout()` — Logs out the current user
* `getToken()` — Returns the authentication token, or `null` when signed out

The token is automatically attached to remote datastore requests:

```js
params.token = this.user.getToken()
```

If authentication fails (e.g. HTTP 401/403), the datastore may attempt to re-authenticate automatically.

Note:

* The user property is optional and only relevant when using remote datastores.
* Authentication logic is fully encapsulated in the user component.
* Other components remain independent of authentication details.

# 🔌 Instance API

Certain properties and methods on component instances follow established conventions and are provided by ccmjs with defined semantics and behavior.
This ensures a consistent and predictable interaction model across all components.

## `config`

Every ccmjs instance exposes the configuration used for its creation via the property `this.config`.
It contains the fully resolved configuration as a JSON string.

```js
console.log(this.config);
```

Example:

```js
'{"feedback":true,"questions":[...]}'
```

The configuration is stored after dependency resolution and represents the exact state that was used to create the instance.

Since the value is serialized as JSON, JavaScript functions are not preserved.
If function behavior should survive serialization (e.g. for sharing or restoring an app),
it is recommended to include functions via declarative dependencies instead.

This snapshot can be used for debugging, reproducing application states, exporting configurations,
or even sharing complete apps (e.g. via bookmarklets), since both the component and its configuration are known.

## `emit(type)`

Components supporting the `extensions` convention expose an asynchronous
`emit(type)` method. It calls each configured extension with `{ app: this, type }`
and resolves after all extensions have completed. This method is implemented by
the component, not injected by the framework.

Example (inside the component's `Instance` function):

```js
this.emit = async type => {
  for (const extension of [].concat(this.extensions || []))
    if (extension) await extension({ app: this, type });
};

this.init = async () => this.emit("init");
this.ready = async () => this.emit("ready");
```

Component methods call `emit()` at meaningful points and await its completion:

```js
this.finish = async () => {
  // Complete the component's state updates before notifying extensions.
  this.state.finished = true;
  await this.emit("finish");
};
```

Consumers and extensions can also dispatch component-specific events through
`await app.emit("custom")`. Calling `emit()` only dispatches the event; it does not
automatically perform the action named by `type` or update the UI.

If an extension throws or rejects, `emit()` rejects and the remaining extensions
for that dispatch are skipped. Completed state changes are not rolled back.
Callers must handle this rejection or propagate it to their caller.

## `state`

Interactive components may expose their logical application state directly through
`instance.state`, including user answers, results or the current reading position.
The property is a live reference, not a snapshot. Consumers needing an independent
copy can use `structuredClone(instance.state)` when the state is cloneable.

Components document their state shape and supported methods for changing it.
Direct mutation does not automatically update the UI or emit extension events.
Transient UI state may be kept separately, for example in `instance.gui`.

This convention does not require sensitive session data to be public. Authentication
components can expose metadata through `getState()` and tokens through `getToken()`.

Depending on the component, state may remain in memory, be stored in a datastore,
be persisted in browser storage, or be encoded in routing state. ccmjs does not
prescribe a persistence mechanism.

# 🔒 Reserved Properties

The following property names are reserved by the framework and should not be used
in component configurations because they are used internally by ccmjs instances.

* `children`
* `component`
* `element`
* `host`
* `init`
* `instance`
* `parent`
* `ready`
* `root`
* `start`

If these properties are present in a configuration, they are automatically removed by ccmjs to prevent conflicts with internal instance properties.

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