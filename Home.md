**ccmjs** is a browser framework for loading reusable components, configuring them, and composing them into web apps at runtime.

👉 For a quick start, see the [README](https://github.com/ccmjs/framework).

# 🧠 Basic Principle

Loading ccmjs on a web page makes its core API available through `window.ccm`.
The central operation is:

```js
ccm.start(component, config, area);
```

`ccm.start()` creates an instance of `component` with the supplied `config` and starts it in the chosen page element (`area`). It returns a Promise that resolves to the started instance.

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

Each component defines its own configuration options and can provide default values in its `config` object.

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

Inside `start()`, the component renders into `this.element`. Configuration values such as `name` in the Hello example below are available on the instance as `this.name`. The framework handles reserved properties separately and resolves declarative dependencies before the instance starts.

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

The page displays `Hello Mika`.

# ⚙️ Services

ccmjs offers the following services:

* [[📦 Loading Resources]]: `ccm.load()`
* [[🧩 Embedding Components]] covers `ccm.component()`, `ccm.instance()`, and `ccm.start()`. You can also embed a component directly in HTML with the `<ccm-app>` element.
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

ccmjs keeps its core focused on runtime composition. Applications can add [[Routing]], [🔐 User Authentication](https://github.com/ccmjs/user), or [[Internationalization]] through optional components.

To ensure interoperability between independently developed components, ccmjs relies on a set of established conventions. 
These conventions define common patterns for configuration structures, naming, and interaction between components. 
Following these [[📏 ccmjs Conventions]] enables seamless composition and reuse across different projects and developers.

ccmjs does not prescribe how HTML is created or rendered. Components can use any approach, from direct DOM manipulation to template literals or external libraries. This flexibility reflects the framework’s minimal and unopinionated design. For a lightweight, declarative solution, the optional companion module [🎨 ccm-ui](https://github.com/ccmjs/ccm-ui) can be used.

[[Versioning and Isolation]] allow multiple framework versions to run on one page. Each framework version keeps its own component registry. A component can declare a `version` to distinguish it from other versions of the same component in that registry. If omitted, the framework registers the component under its name alone.

ccmjs follows a [[Security by Design]] approach.
Registered components can be retrieved by index. Registering the same index again preserves the original definition. Calling methods on a running instance requires an instance reference. The framework exposes no global lookup for running instances.

When an expected hash is supplied for a script, stylesheet, or module, Subresource Integrity (SRI) verifies that the downloaded content matches that hash. By default, each instance renders in an open Shadow DOM to isolate its markup and styles. Components can also use a closed Shadow DOM or render directly into the host element.

ccmjs supports [[Code Transparency]] by letting developers write and run readable component modules directly in the browser without a build step. The optional release workflow produces a readable versioned module, a minified copy, and a source map for debugging the minified code.
