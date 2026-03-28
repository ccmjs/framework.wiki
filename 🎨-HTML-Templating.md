ccmjs does not prescribe any specific templating system.

Components are free to generate and manipulate DOM using plain JavaScript.
However, for convenience, a minimal optional utility can be used to create
DOM structures declaratively using template literals.

This approach:

* requires no build step
* works entirely at runtime
* integrates naturally with standard JavaScript

Example:

```js
import { html, render } from "./ccm-ui.js";

const view = html`
  <div>
    <h1>Hello ${name}</h1>
    ${button}
  </div>
`;

render(view, this.element);
```

The `html()` function converts template literals into DOM nodes,
while `render()` replaces the content of a target element.

Note:

* No automatic event binding is performed
* No HTML escaping is applied
* Developers retain full control over DOM behavior
