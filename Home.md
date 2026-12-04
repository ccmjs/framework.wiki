This wiki provides detailed documentation for the **ccmjs framework**.

👉 **New to ccmjs?** Start with the [README](https://github.com/ccmjs/framework).

# 🧠 Basic Principle

Once the ccmjs framework is included in a web page, the global `ccm` namespace becomes available.
This creates a global object (`window.ccm`) that provides access to the core API.
The central operation is:

```js
ccm.start(component, config, area);
```

The specified component (`component`) is instantiated with the given configuration (`config`) and rendered into the provided web page area (`area`). A component combined with a configuration results in a running app.

In this example, `ccm.start()` loads the Quiz component from its CDN URL and starts an instance with the supplied configuration. The configuration defines a single-choice question, its answer choices, and which answer is correct. The instance renders the quiz in `document.body`.

```html
<!doctype html>
<script src="https://ccmjs.github.io/framework/ccm.js"></script>
<script type="module">
  const component = "https://cdn.jsdelivr.net/gh/ccmjs/quiz@v1.0.0/ccm.quiz-1.0.0.mjs";
  const config = {
    questions: [
      {
        text: "Does this example work?",
        type: "radio",
        answers: [
          { text: "Yes", correct: true },
          { text: "No" }
        ]
      }
    ]
  };
  const area = document.body;
  ccm.start(component, config, area);
</script>
<body></body>
```

Each component defines its own configuration options and provides their default values in its `config` object.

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
      this.element.textContent = "Hello " + this.name;
    };
  }
};
```

Save the module above as `ccm.hello.mjs` next to the following HTML file and serve both over HTTP:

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
Common concerns such as [[Routing]], [🔐 User Authentication](https://github.com/ccmjs/user), or [[Internationalization]] are not built into the framework itself.
Instead, they are provided as optional ccmjs components that can be added via configuration when needed.

To ensure interoperability between independently developed components, ccmjs relies on a set of established conventions. 
These conventions define common patterns for configuration structures, naming, and interaction between components. 
Following these [[📏 ccmjs Conventions]] enables seamless composition and reuse across different projects and developers.

ccmjs does not prescribe how HTML is created or rendered. Components can use any approach, from direct DOM manipulation to template literals or external libraries. This flexibility reflects the framework’s minimal and unopinionated design. For a lightweight, declarative solution, the optional companion module [🎨 ccm-ui](https://github.com/ccmjs/ccm-ui) can be used.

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
