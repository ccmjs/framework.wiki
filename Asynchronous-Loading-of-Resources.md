> content is up-to-date for *ccmjs* v28.0.0

The [ccmjs framework]() provides a service for asynchronous loading of resources that can be used with `ccm.load()`.

### Examples

```js
const data = await ccm.load("data.json"); // {"foo":"bar"}
```

Load multiple resources:

```js
const results = await ccm.load("data.json", "hello.html"); // [{"foo","bar"}, "Hello, world!"]
```

### Syntax

```js
ccm.load( ...resources ) → Promise<any>
```

#### Parameters

* `...resources` — One or more resources to load (URL's or resource objects).<br>
Resources may be individual entries or nested arrays to control parallel and sequential loading.

#### Returns

A Promise that
* resolves when all resources load successfully
* rejects when at least one resource fails
* resolves/rejects with either a single value or an array of values/errors

### Error Handling

If at least one resource fails, the Promise is rejected — but all resources are still attempted to be loaded.
This means:

* Successful resources appear normally in the result array.
* Failed resources appear at their corresponding index as an Error object.
* The Promise rejects with the entire result array, allowing detailed inspection.

### Parallel and Sequential Loading

The parallel and sequential loading can be flexibly controlled as deep as desired.
With each deeper array level you switch between parallel and sequential loading:

```js
ccm.load(
  'hello.html',     // Array Level 0: Parallel
  [
    'style.css',    // Array Level 1: Sequential
    'image.png',
    [
      'data.json',  // Array Level 2: Parallel
      'script.js'
    ],
    'logo.gif'
  ],
  'picture.jpg'
);
```

The example loads the resources in the following timeline:

Resource      | Timeline
--------------|-------------------------
`hello.html`  | ******------------------
`style.css`   | ******------------------
`image.png`   | ------******------------
`data.json`   | ------------******------
`script.js`   | ------------******------
`logo.gif`    | ------------------******
`picture.jpg` | ******------------------

### Resource Objects

Instead of a string, an object can also be passed for a resource.

#### Example

```js
await ccm.load({url: "script.js", type: "module"});
```

#### Configurable Properties

Property | <span style="white-space: nowrap;">Relevant to</span>     | Description
---------|-----------------|------------
url      |                 | Required. URL of the resource.
type     |                 | Resource is loaded as `'css'`, `'data'`, `'html'`, `'image'`, `'js'`, `'module'` or `'xml'`. If not specified, the type is automatically recognized by the file extension. If the file extension is unknown, `'data'` is used by default.
context  | css, js, module | Context in which the resource should be loaded (default is `<head>`).
attr     | css, js, module | HTML attributes to be set for the HTML tag that loads the resource.
import   | module          | Name of the exported property to be imported. Only relevant when loading an ES6 module. If not specified, all exported things of the module are imported.
method   | data            | HTTP method to use (default is `'POST'`).
params   | data            | HTTP parameters to send.
headers  | data            | HTTP headers to be set.
init     | data            | A [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/RequestInit) object, passed directly to the internal fetch() call.

### Differentiation

Unlike `fetch()`, `ccm.load()` can be used as a CCM dependency. To load data, `ccm.load()` internally uses the [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch).