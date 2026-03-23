This wiki provides detailed documentation for the **ccmjs framework**.

👉 **New to ccmjs?** Start with the [README](https://github.com/ccmjs/framework).

# 🧠 Core Idea

Once the ccmjs framework is included in a web page, the global `ccm` namespace becomes available.
This creates a global object (window.ccm) that provides access to the core API.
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
      text: "Does this example work immediately without setup?",
      input: "radio",
      answers: [
        { text: "Yes — no installation, no build step required", correct: true },
        { text: "No — it requires bundling first" },
        { text: "No — it needs a server-side runtime" }
      ]
    }
  ]
};

ccm.start(component, config, document.body);
</script>
```

This loads the component, creates an instance, and renders it into the page.

# Differentiation

While [W3C Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components) focus on extending HTML,
ccmjs focuses on [JavaScript](https://en.wikipedia.org/wiki/JavaScript)-based composition and [JSON](https://en.wikipedia.org/wiki/JavaScript_Object_Notation)-driven configuration.

Unlike frameworks such as [Angular](https://angular.io/), [React](https://react.dev/), or [Vue](https://vuejs.org/), ccmjs composes components at runtime.
Components are loaded, configured, and instantiated dynamically in the browser — without a build step or bundler.

ccmjs components are configured via declarative data and resolve their dependencies on demand. This enables highly dynamic applications where structure and behavior can change at runtime.

# Prerequisites

CCM is designed as a lightweight, runtime-based model.
To work productively with CCM, basic knowledge of standard web technologies is expected:

- [HTML](https://en.wikipedia.org/wiki/HTML) and [CSS](https://en.wikipedia.org/wiki/CSS)
- JavaScript (ES6+)
- [DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) selection and manipulation
- Asynchronous programming using `async` / `await`
- [JSON](https://en.wikipedia.org/wiki/JSON) as a configuration format
- [ES6 modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) (`import` / `export`)
- Basic understanding of the [Shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM) (conceptually)

No build tools, bundlers, or framework-specific knowledge are required.

# Basic Principle

With the JavaScript command `ccm.start(component, config, area)`, a component (`component`) with a specific configuration (`config`) can be embedded in a web page area (`area`).
The combination of a component definition and a configuration results in a concrete component instance whose lifecycle is executed and which is then rendered into the specified area.

In CCM there is no strict separation between a *component* and an *application*.
A component instantiated with a specific configuration already represents a complete application.
In other words:

```
component + configuration → instance → application
```

As soon as ccmjs is integrated into a web page, `ccm.start()` is available.
Here is an example of embedding a quiz app:

```html
<!DOCTYPE html>
<meta charset="UTF-8">
<body>
<script src="https://ccmjs.github.io/framework/ccm.js"></script>
<script>
  ccm.start("https://ccmjs.github.io/quiz/ccm.quiz.mjs", {
    feedback: true,
    questions: [
      {
        text: "Does this example work?",
        input: "radio",
        answers: [
          {text: "Yes", correct: true},
          {text: "No"}
        ]
      }
    ]
  }, document.body);
</script>
```

# Structure of a Component

A component is a file whose name starts with `ccm.`, followed by the component's unique name and ends with `.mjs`. Example: `ccm.quiz.mjs`.

The content of a component has the following structure:

```js
export const component = {
  name: "quiz",                                    // unique name
  ccm: "https://ccmjs.github.io/framework/ccm.js", // URL to ccmjs
  config: {/*...*/},                               // contains the default configuration
  Instance: function () {
    this.start = async () => {/*...*/};            // the web page area of ​​the component is designed here
  }
};
```

Within the `start()` the web page area to be designed can be accessed with `this.element`.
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
    name: "Mika"                 // overrides "World" in the default configuration
  }, document.body);
</script>
```

The `<body>` of the web page then contains `Hello Mika`.

# Services

ccmjs offers the following services:

* [[Loading Resources]]: `ccm.load()`
* [[Embedding Components]]: `ccm.component()`, `ccm.instance()`, `ccm.start()`
* [[Data Management]]: `ccm.store()`, `ccm.get()`

In addition, ccmjs also offers useful [[Helper Functions]] for component developers under `ccm.helper`.

# Integration of Resources

Additional dependent resources can be dynamically integrated at runtime via the `config` of a component.
Dependencies to other resources are specified as an array in the form of `[functionName, ...params]`.
Examples:

```js
const config = {
  html: ["ccm.load", "./templates.html"],                       // HTML templates
  css: ["ccm.load", "./styles.css"],                            // CSS
  store: ["ccm.store", {name: "mycollection"}],                 // datastore
  dataset: ["ccm.get", {name: "mycollection"}, "mykey"],        // single dataset
  comp: ["ccm.component", "./ccm.component.mjs", {/*config*/}], // component object
  inst: ["ccm.instance", "./ccm.component.mjs", {/*config*/}],  // instance of a component
  app: ["ccm.start", "./ccm.component.mjs", {/*config*/}]       // directly started instance
};
```

Dependencies in CCM are expressed declaratively and resolved automatically at runtime.

# Design Philosophy

ccmjs intentionally keeps its core minimal and focused on runtime composition.
Common concerns such as Routing, User Authentication, or Internationalization are not built into the framework itself.
Instead, they are provided as optional ccmjs components that can be added via configuration when needed.
Similarly, ccmjs does not prescribe any specific HTML Templating system.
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
The primary and recommended interaction model of CCM remains explicit embedding via JavaScript (`ccm.start()`),
which enables dynamic composition, runtime configuration, and full programmatic control.

[[Versioning and Isolation]] are core design principles of ccmjs.
Both the framework and CCM components are explicitly versioned, allowing multiple framework versions and multiple versions of the same component to safely coexist on the same web page. Each component is bound to a specific ccmjs version and executes within its own namespace, preventing global conflicts and enabling independent evolution.

CCM follows a [[Security by Design]] approach.
Components and instances are encapsulated and accessible only via explicit references.
Immutable component registration prevents later modification.
Subresource Integrity (SRI) ensures trusted resource loading.
Shadow DOM isolation (open by default, configurable to closed or none) provides structural encapsulation.

## 🔍 Code Transparency

Each ccmjs component is a standalone file that can be inspected at runtime.

There is no build step, bundling, or hidden abstraction layer.

You can always:

- read the original source code
- understand how the component works
- inspect it directly in the browser (via source maps)

This makes ccmjs especially suitable for:

- learning
- teaching
- long-term maintainability