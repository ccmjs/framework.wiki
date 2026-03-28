ccmjs deliberately does **not enforce a specific HTML templating system**.
Component developers are free to choose how UI rendering is implemented.

This page introduces a **minimal, optional templating approach** that integrates naturally with ccmjs:

-   lightweight
-   dependency-free
-   fully declarative
-   integrates with `onaction`

# 🧠 Design Goals

The approach follows these principles:

-   **No framework lock-in**
-   **Separation of structure and behavior**
-   **Declarative event binding**
-   **Full compatibility with ccmjs concepts**

# 📦 ccm-ui (Optional Helper Module)

A small helper module can be used:

-   `html()` → create DOM from template literals\
-   `render()` → render content\
-   `bind()` → connect DOM events to `onaction`

# 🧩 Basic Example

``` js
import { html, render, bind } from "./ccm-ui.js";

const view = html`
  <div>
    <h1>Hello ${name}</h1>
    <button data-on-click="next">Next</button>
  </div>
`;

bind(view, instance, instance.events);
render(view, instance.element);
```

# 🧱 Template Syntax

Templates are created using template literals:

``` js
const view = html`
  <h1>Hello ${name}</h1>
`;
```

Supported values:

-   strings
-   numbers
-   DOM nodes
-   arrays

# 🔁 Arrays

``` js
const items = ["A", "B", "C"];

const view = html`
  <ul>
    ${items.map(item => html`<li>${item}</li>`)}
  </ul>
`;
```

# 🧩 DOM Nodes

``` js
const button = document.createElement("button");
button.textContent = "Click";

const view = html`
  <div>
    ${button}
  </div>
`;
```

# 🎯 Declarative Events

``` html
<button data-on-click="next">Next</button>
<input data-on-input="typing">
```

# 🔄 Event Flow

DOM Event → bind() → instance.onaction()

# 🧩 Example: onaction

``` js
onaction: event => {
  switch (event.type) {
    case "next":
      console.log("Next clicked");
      break;
  }
}
```

# 🧩 Event Object

Each event contains:

-   instance
-   type
-   event
-   element

# 🧩 Optional Local Handlers

``` js
events: {
  next: ({ instance }) => {
    instance.step++;
  }
}
```

# 🧩 Templates as Modules

``` js
export function main(instance) {
  return instance.ui.html`
    <button data-on-click="next">Next</button>
  `;
}
```

# 🧩 Usage in Component

``` js
this.start = async () => {

  const view = this.html.main(this);

  this.ui.bind(view, this, this.events);

  this.element.replaceChildren(view);
};
```

# 🔥 Advantages

-   Declarative UI
-   No framework dependency
-   Clean separation of concerns
-   Works with `onaction`

# 🧭 Summary

This approach provides a minimal templating layer that:

-   stays consistent with ccmjs philosophy
-   avoids unnecessary abstraction
-   enables scalable UI composition
