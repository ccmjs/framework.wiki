> This documentation is up to date for ccm.js v28.0.0.

## Overview

The [Client-side Component Model (CCM)](Client‐side-Component-Model-(CCM)) defines a conceptual framework for developing modular and reusable web components.
The [[ccmjs framework]] provides the official JavaScript reference implementation of this model.

## Differentiation

While [W3C Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components) focus on extending HTML,
CCM focuses on [JavaScript](https://en.wikipedia.org/wiki/JavaScript)-based composition and [JSON](https://en.wikipedia.org/wiki/JavaScript_Object_Notation)-driven configuration.

Unlike frameworks such as [Angular](https://angular.io/), [React](https://react.dev/), or [Vue](https://vuejs.org/), ccmjs composes components at runtime.
Components are loaded, configured, and instantiated dynamically in the browser — without a build step or bundler, and without prior compilation.

ccmjs components are configured via declarative data and resolve their dependencies on demand. This enables highly dynamic applications where structure and behavior can change at runtime.

## Basic Principle

With the JavaScript command `ccm.start(component, config, area)`, a component (`component`) with a specific configuration (`config`) can be embedded in a web page area (`area`). The combination of the component and its configuration results in a concrete application instance, which is then rendered into the specified area of the web page.

As soon as ccmjs is integrated into a web page, `ccm.start()` is available.
Here is an example of embedding a quiz app:

```html
<!DOCTYPE html>
<meta charset="UTF-8">
<body>
<script src="https://ccmjs.github.io/framework/ccm.js"></script>
<script>
  ccm.start("https://ccmjs.github.io/quiz/ccm.quiz.js", {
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

## Structure of a Component

A component is a file whose name starts with `ccm.`, followed by the component's unique name and ends with `.js`. Example: `ccm.quiz.js`.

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
  ccm.start("./ccm.hello.js", {
    name: "Mika"                 // overrides "World" in the default configuration
  }, document.body);
</script>
```

The `<body>` of the web page then contains `Hello Mika`.

## Services

ccmjs offers the following services:

* [[Embedding Components]]: `ccm.start()`, `ccm.component()`, `ccm.instance()`
* [[Loading Resources]]: `ccm.load()`
* [[Data Management]]: `ccm.store()`, `ccm.get()`

In addition, ccmjs also offers useful [[Helper Functions]] for component developers under `ccm.helper`.

ccmjs itself deliberately remains minimal and does not include built-in solutions for cross-cutting concerns such as [[Routing]], [[User Authentication]], or [[Multilingualism]].
Instead, these concerns are addressed by dedicated ccmjs components that can be optionally integrated via a component’s config as dependencies. This keeps the core framework lightweight while allowing applications to be extended modularly when needed.

ccmjs does not enforce a specific [[HTML Templating]] approach.
Instead, it offers optional utilities such as `<ccm-template>` and `ccm.helper.html()` without restricting developers to them.

## Integration of Resources

Additional dependent resources can be dynamically integrated at runtime via the `config` of a component.
Dependencies to other resources are specified as an array in the form of `[functionName, ...params]`.
Examples:

```js
const config = {
  html: ["ccm.load", "./templates.html"],                       // HTML templates
  css: ["ccm.load", "./styles.css"],                            // CSS
  store: ["ccm.store", {name: "mycollection"}],                 // datastore
  dataset: ["ccm.get", {name: "mycollection"}, "mykey"],        // single dataset
  comp: ["ccm.component", "./ccm.component.js", {/*config*/}],  // component object
  inst: ["ccm.instance", "./ccm.component.js", {/*config*/}],   // instance from a component
  app: ["ccm.start", "./ccm.component.js", {/*config*/}]        // directly started instance
};
```

Dependencies in CCM are expressed declaratively and resolved automatically at runtime.
