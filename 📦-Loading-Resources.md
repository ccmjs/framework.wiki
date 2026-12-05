In ccmjs, resources are treated as [declarative dependencies](Home#-declarative-dependencies) that are resolved at runtime.
Resource loading follows the same dependency model that is used for [components](🧩-Embedding-Components) and [datasets](🗄️-Data-Management).

`ccm.load()` is the low-level service that powers this mechanism and can also be used directly.

Examples:

```js
const data = await ccm.load('./data.json'); // {"foo":"bar"}
```

Load multiple resources:

```js
const results = await ccm.load('./data.json', './hello.html'); // [{"foo":"bar"}, "Hello, world!"]
```

# 🧾 Syntax

```js
ccm.load( ...resources ) → Promise<any>
```

Parameters:

* `...resources` — One or more resources to load (URLs or [resource objects](#-resource-objects)).  
Resources can be provided individually or nested in arrays to control [parallel and sequential loading](#-parallelsequential-loading).

Returns:

A Promise that
* resolves when all resources load successfully
* rejects when at least one resource fails
* resolves/rejects with either a single value or an array of values/errors

# ⚠️ Error Handling

If a resource fails, `ccm.load()` continues loading the remaining resources, including later entries in a sequential group. Once all loads have finished, the promise rejects.

* **Single URL or resource object** — `catch` receives the `Error` directly.
* **Multiple arguments or an array** — `catch` receives the collected results, with successful values and an `Error` for each failed resource. Nested groups keep their results together.

Within each group, results appear in the order the resources were specified. A `null` result keeps its position in the array. If a module loads successfully but the requested export is missing, its entry is `undefined`. Both values keep their positions even if another resource fails.

For stylesheet, image, and classic script load failures, `error.message` includes the resource URL and `error.cause` holds the original browser event. If an HTTP data request returns an error status, `error.status` contains the HTTP status code.

# 🔀 Parallel/Sequential Loading

The parallel and sequential loading can be flexibly controlled as deep as desired.
Each array level alternates between parallel and sequential execution.
Top-level entries are loaded in parallel.
Each nested array switches the execution mode.

Example:

```js
ccm.load(
  './hello.html',     // Array Level 0: Parallel
  [
    './style.css',    // Array Level 1: Sequential
    './image.png',
    [
      './data.json',  // Array Level 2: Parallel
      './script.js'
    ],
    './logo.gif'
  ],
  './picture.jpg'
);
```

The example loads the resources in the following timeline:

Resource        | Timeline
----------------|-------------------------
`./hello.html`  | ******------------------
`./style.css`   | ******------------------
`./image.png`   | ------******------------
`./data.json`   | ------------******------
`./script.js`   | ------------******------
`./logo.gif`    | ------------------******
`./picture.jpg` | ******------------------

# 🧩 Resource Objects

Instead of a string, a resource may also be passed as an object.

Example:

```js
ccm.load({ url: './script.js', type: 'module' });
```

Configurable Properties:

Property | Type    | Description | Applies to resource types
---------|---------|-------------|--------------------------
`url` | `string` | Required. URL of the resource. | All resource types
`type` | `string` | Explicit resource type (`'css'`, `'image'`, `'js'`, `'module'`, `'json'`, `'xml'`). If omitted, the type is inferred from the file extension. Unknown extensions default to `'json'`. | All resource types
`context` | [`Element`](https://developer.mozilla.org/en-US/docs/Web/API/Element), [`ShadowRoot`](https://developer.mozilla.org/en-US/docs/Web/API/ShadowRoot), or [`ccmjs instance`](🧩-Embedding-Components#return-value-1) | Where to insert the stylesheet or script. Defaults to `document.head`. For a `ccmjs instance`, the framework uses its shadow root, or its host element if Shadow DOM is disabled. | `css`, `js`
`attr` | `object` | HTML attributes for the generated `<link>` or `<script>` element. For modules, [`attr.integrity`](#-loading-with-sri) specifies the hash used to verify the module source. | `css` and `js` (HTML attributes), `module` ([`attr.integrity`](#-loading-with-sri) only)
`params` | `object` | Request parameters. With `method: 'POST'`, they are sent as a JSON body. Otherwise, they are appended to the URL as query parameters. | `json`, `xml`
`method` | `string` | HTTP request method. Defaults to `'GET'`. Use `'POST'` to send `params` in the request body. | `json`, `xml`
`headers` | [`HeadersInit`](https://developer.mozilla.org/en-US/docs/Web/API/Headers/Headers#parameters) | Request headers, for example `{ 'Accept': 'application/json' }`. When sending `params` as a JSON body, ccmjs sets `Content-Type` to `application/json` unless you supply it. | `json`, `xml`

For `json` and `xml` resources, you can also use [standard Fetch options](https://developer.mozilla.org/en-US/docs/Web/API/RequestInit) such as `body`, `signal`, `credentials`, and `cache`. If you supply both `body` and `params` with `method: 'POST'`, ccmjs uses `params` to build the request body.

# 🌑 Shadow DOM Support

`ccm.load()` can load resources directly into a [Shadow DOM](https://en.wikipedia.org/wiki/Web_Components#Shadow_DOM).
To do so, pass the _shadow root_ as the `context` property of the resource object.

Example:

```js
const host = document.createElement('div');
const root = host.attachShadow({ mode: 'open' });
document.body.append(host);

await ccm.load({
  url: './styles.css',
  context: root        // the <link> element will be appended here
});
```

With `context: instance`, `ccm.load()` appends the stylesheet’s `<link>` element to the instance’s shadow root by default. If the instance was created with `root: false`, it appends the link to the host element (`instance.host`).

```js
const instance = await ccm.instance( './ccm.quiz.mjs' );
document.body.append(instance.host);

await ccm.load({
  url: './styles.css',
  context: instance
});
```

# 🖼️ Image Preloading

`ccm.load()` can be used to preload image files.
This helps ensure that images can be displayed without delay when they are needed.
All common web image formats are supported, including PNG, JPEG, SVG, WebP, and AVIF.

# 🔐 Loading with SRI

`ccm.load()` supports loading CSS and JavaScript files with [Subresource Integrity (SRI)](https://en.wikipedia.org/wiki/Subresource_Integrity).

This example assumes that `./script.js` is an empty file (0 bytes). Even a single newline changes its SHA-384 hash.

```js
ccm.load({
  url: './script.js',
  attr: {
    integrity: 'sha384-OLBgp1GsljhM2TJ+sbHjaiH9txEUvgdDTAzHv2P24donTt6/529l+9Ua0vFImLlb',
    crossorigin: 'anonymous'
  }
});
```

To load `./script.js`, `ccm.load()` adds the following `<script>` element to the document head.

```html
<script src="./script.js"
        integrity="sha384-OLBgp1GsljhM2TJ+sbHjaiH9txEUvgdDTAzHv2P24donTt6/529l+9Ua0vFImLlb"
        crossorigin="anonymous"></script>
```

`ccm.load()` also supports SRI for JavaScript modules. Here, `./module.mjs` is also empty (0 bytes), so its SHA-384 hash is the same as for `./script.js`.

```js
await ccm.load({
  url: './module.mjs',
  attr: {
    integrity: 'sha384-OLBgp1GsljhM2TJ+sbHjaiH9txEUvgdDTAzHv2P24donTt6/529l+9Ua0vFImLlb'
  }
});
```

`ccm.load()` fetches the module once, verifies its hash, and imports the verified source from a Blob URL. The browser uses that Blob URL as the module’s base URL. It has no directory against which the browser can resolve a relative import such as `import './helper.mjs'`.

# 📦 Loading Module Exports

When loading ES modules with `ccm.load()`, it is possible to request specific exports instead of the entire module object.
This is done by appending one or more hash fragments (`#`) to the module URL.

Example:

```js
const data = await ccm.load('./profile.mjs#data');
```

Note: When loading specific module exports (e.g. `./profile.mjs#data`), the browser still downloads the entire module file. The export selection happens client-side after the module has been imported. This mechanism improves dependency clarity and configuration expressiveness, but it does not reduce the network transfer size.

You can also access nested properties using dot notation:

```js
const value = await ccm.load('./profile.mjs#data.foo');
```

This returns the property `foo` of the exported object `data`.

Multiple exports can be requested by adding additional hash fragments:

```js
const result = await ccm.load('./profile.mjs#data#name');
```

Result:

```js
{
  data: { ... },
  name: "John"
}
```

This mechanism is particularly useful for declaring dependencies on specific functions:

```js
{
  transform: [ "ccm.load", "./mapper.mjs#json2json" ]
}
```

When ccmjs resolves this configuration, the exported function `json2json` becomes available to the component instance as `this.transform`.
This enables **fine-grained declarative dependencies** inside ccmjs configurations.

In ccmjs, dependencies are not limited to resources, components, or data — functions can also be injected declaratively.

# 📡 Loading Data

When loading data, `ccm.load()` internally calls the browser’s [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch).
The value of `resource.url` becomes the fetch URL, and the remaining fields of the resource object are passed to `fetch()` as the `init` object.
For a successful response, `ccm.load()` reads the body as text and attempts to parse it as JSON regardless of the response’s `Content-Type` header. If parsing succeeds, the promise resolves with the parsed value, including `null`. If parsing fails, it resolves with the original text.

Example transformation:

```js
ccm.load({
  url: 'https://example.com/api/user',
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  params: { name: 'Mika' }
});
```

becomes:

```js
fetch('https://example.com/api/user', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: '{"name":"Mika"}'
});
```

# 🗂️ Loading XML

`ccm.load()` supports loading XML files.
When the resource type is `'xml'` (either detected from the file extension or set explicitly), the result is parsed as XML and returned as a [DOM Document object](https://en.wikipedia.org/wiki/Document_Object_Model).

Example:

```js
const xml = await ccm.load( './config.xml' );

console.log( xml instanceof Document );   // true
console.log( xml.querySelector('title')?.textContent );
```

`ccm.load()` reads the response as text and passes it to the browser’s XML parser. If the request succeeds but the XML is malformed, the promise still resolves with a `Document` containing a `<parsererror>` element. You can check for it with `xml.querySelector('parsererror')`. [DOMParser](https://developer.mozilla.org/en-US/docs/Web/API/DOMParser)

# ⚖️ Differentiation

`fetch()` supports Subresource Integrity (SRI) through its `integrity` option and returns a `Response`. With `ccm.load()`, a single call can verify a module against its expected hash, import it, and return a named export.

```js
// integrity is the expected SRI hash of the entire settings.mjs file.
const theme = await ccm.load({ url: './settings.mjs#theme', attr: { integrity } });
```

`ccm.load()` also integrates with ccmjs declarative dependencies, loads groups of resources in parallel or in sequence, inserts stylesheets and scripts into a document or shadow root, and parses XML into a `Document`.
