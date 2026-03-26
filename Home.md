This wiki provides detailed documentation for the **ccmjs framework**.

👉 **New to ccmjs?** Start with the [README](https://github.com/ccmjs/framework).

# 🧠 Basic Principle

Once the ccmjs framework is included in a web page, the global `ccm` namespace becomes available.
This creates a global object (`window.ccm`) that provides access to the core API.
The central operation is:

```js
ccm.start(component, config, area);
```

The specified component (`component`) is instantiated with the given configuration (`config`) and rendered into the provided web page area (`area`). A component combined with a configuration results in a running application.

Example:

```html
<!DOCTYPE html>
<meta charset="UTF-8">
<body>

<script src="https://ccmjs.github.io/framework/ccm.js"></script>

<script>
const component = "https://ccmjs.github.io/quiz/ccm.quiz.mjs";

const config = {
  feedback: true,
  questions: [
    {
      text: "Does this example work?",
      input: "radio",
      answers: [
        { text: "Yes", correct: true },
        { text: "No" }
      ]
    }
  ]
};

ccm.start(component, config, document.body);
</script>
```

# 🏗️ Structure of a Component

A component is a file whose name starts with `ccm.`, followed by the component's unique name and ends with `.mjs`. Example: `ccm.quiz.mjs`.

The content of a component has the following structure:

```js
export const component = {
  name: "quiz",                                    // Unique name
  ccm: "https://ccmjs.github.io/framework/ccm.js", // URL to ccmjs
  config: {/*...*/},                               // Contains the default configuration
  Instance: function () {                // Defines the blueprint for creating component instances
    this.start = async () => {/*...*/};  // The web page area of ​​the component is designed here.
  }
};
```

Within the `start()` method, the web page area to be designed can be accessed via `this.element`.
Every entry in the `config` can be accessed via `this`.

Example of a `hello` component:

```js
export const component = {
  name: "hello",
  ccm: "https://ccmjs.github.io/framework/ccm.js",
  config: {
    name: "World"
  },
  Instance: function () {
    this.start = async () => {
      this.element.innerHTML = "Hello " + this.name;
    };
  }
};
```

Usage of the `hello` component:

```html
<!DOCTYPE html>
<meta charset="UTF-8">
<body>
<script src="https://ccmjs.github.io/framework/ccm.js"></script>
<script>
  ccm.start("./ccm.hello.mjs", {
    name: "Mika"                 // Overrides "World" in the default configuration
  }, document.body);
</script>
```

The `<body>` of the web page then contains `Hello Mika`.

# ⚙️ Services

ccmjs offers the following services:

* [[📦 Loading Resources]]: `ccm.load()`
* [[🧩 Embedding Components]]: `ccm.component()`, `ccm.instance()`, `ccm.start()`
* [[🗄️ Data Management]]: `ccm.store()`, `ccm.get()`

In addition, ccmjs also offers useful [[🧰 Helper Functions]] for component developers under `ccm.helper`.

# 🔗 Declarative Dependencies

Additional dependent resources can be dynamically integrated at runtime via the `config` of a component.
Dependencies to other resources are specified as an array in the form of `[functionName, ...params]`.

Example:

```js
const config = {
  html: ["ccm.load", "./templates.mjs"],                        // HTML templates
  css: ["ccm.load", "./styles.css"],                            // CSS
  store: ["ccm.store", {name: "mycollection"}],                 // Datastore
  dataset: ["ccm.get", {name: "mycollection"}, "mykey"],        // Single dataset
  comp: ["ccm.component", "./ccm.component.mjs", {/*config*/}], // Component object
  inst: ["ccm.instance", "./ccm.component.mjs", {/*config*/}],  // Instance of a component
  app: ["ccm.start", "./ccm.component.mjs", {/*config*/}]       // Directly started instance
};
```

Dependencies in ccmjs are expressed declaratively and resolved automatically at runtime.

# 🧭 Design Philosophy

ccmjs intentionally keeps its core minimal and focused on runtime composition.
Common concerns such as Routing, User Authentication, or Internationalization are not built into the framework itself.
Instead, they are provided as optional ccmjs components that can be added via configuration when needed.

Similarly, ccmjs does not prescribe any specific HTML templating system.
Component developers are free to choose how rendering is implemented.

In addition to JavaScript-based embedding, ccmjs also supports declarative component embedding via HTML:

```html
<!DOCTYPE html>
<meta charset="UTF-8">
<body>
<script src="https://ccmjs.github.io/framework/ccm.js"></script>
<ccm-app component="./ccm.hello.mjs" config='{"name":"Mika"}'></ccm-app>
```

This feature is optional and intended as a convenience mechanism.
The primary and recommended interaction model of ccmjs remains explicit embedding via JavaScript (`ccm.start()`),
which enables dynamic composition, runtime configuration, and full programmatic control.

[[Versioning and Isolation]] are core design principles of ccmjs.
Both the framework and ccmjs components are explicitly versioned, allowing multiple framework versions and multiple versions of the same component to safely coexist on the same web page.
Each component is bound to a specific ccmjs version and executes within its own namespace, preventing global conflicts and enabling independent evolution.

ccmjs follows a [[Security by Design]] approach.
Components and instances are encapsulated and accessible only via explicit references.
Immutable component registration prevents later modification.
Subresource Integrity (SRI) ensures trusted resource loading.
Shadow DOM isolation (open by default, configurable to closed or none) provides structural encapsulation.

ccmjs emphasizes [[Code Transparency]] as a first-class design principle.
Each component is a standalone, human-readable file that can be inspected at runtime.
There is no build step, bundling, or hidden abstraction layer.
Developers can always access the original source code, understand how a component works, and debug it directly in the browser using source maps.
This makes ccmjs particularly suitable for learning, teaching, and long-term maintainability.

ccmjs follows a set of conventions that define how components are structured, configured, and composed.
These conventions are intentionally lightweight but provide a consistent foundation for interoperability and reuse.
They cover aspects such as configuration structure, dependency declarations, naming patterns, and component behavior.
See [[ccmjs Conventions]] for a complete overview.