# Overview

CCM provides a unified abstraction for managing application data.
Data is accessed through **datastore accessors**, which provide a consistent API for reading, writing, and querying datasets.
The main entry point for data management is:

~~~
ccm.store()
~~~

A datastore accessor encapsulates the underlying storage mechanism and exposes a uniform interface for working with datasets.

This separation ensures that component logic remains independent of how and where data is stored.

---

# Accessing Data with `ccm.store()`

A datastore accessor is created using `ccm.store()`.

~~~javascript
const store = await ccm.store({
  name: "tasks",
  url: "/api"
});
~~~

The returned object provides methods for interacting with datasets.

~~~javascript
const task = await store.get("task1");

await store.set({
  key: "task1",
  done: true
});
~~~

The actual datastore implementation is selected automatically based on the provided configuration.

---

# Dataset Structure

A **dataset** is a plain JavaScript object with a unique `key`.

Example:

~~~json
{
  "key": "task1",
  "title": "Buy milk",
  "done": false
}
~~~

The `key` uniquely identifies a dataset within a datastore.

Apart from the key, datasets may contain arbitrary properties.  
CCM does not enforce a predefined schema.

---

# Datastore API

All datastore implementations expose the same asynchronous API.

| Method | Description |
|------|-------------|
| `get()` | Retrieves a dataset by key or multiple datasets via query |
| `set()` | Creates or updates a dataset |
| `del()` | Deletes a dataset |
| `count()` | Returns the number of datasets matching a query |
| `clear()` | Removes all datasets |

All methods return Promises.

---

## Reading Data

~~~javascript
const dataset = await store.get("task1");
~~~

If the dataset does not exist, the result is:

~~~
null
~~~

Queries return arrays of datasets:

~~~javascript
const openTasks = await store.get({ done: false });
~~~

---

## Writing Data

Datasets are created or updated using `set()`.

~~~javascript
await store.set({
  key: "task1",
  title: "Buy milk"
});
~~~

If no key is provided, a key is generated automatically.

---

## Deleting Data

~~~javascript
await store.del("task1");
~~~

The operation resolves to the deleted dataset or `null`.

---

## Counting Datasets

~~~javascript
const total = await store.count({ done: false });
~~~

---

## Clearing a Datastore

~~~javascript
await store.clear();
~~~

---

# Storage Layers

The datastore implementation depends on the configuration provided to `ccm.store()`.

CCM supports three storage layers.

| Storage Layer | Implementation | Description |
|---------------|---------------|-------------|
| Runtime Memory | InMemoryStore | Data stored in a JavaScript object. Lost when the page reloads. |
| Browser Storage | OfflineStore | Data stored in IndexedDB inside the browser. Persistent locally. |
| Server Storage | RemoteStore | Data stored on a server and shared across clients. |

Because all datastore implementations share the same API, components can operate with any storage layer without code changes.

---

## InMemoryStore

Datasets are stored in a JavaScript object within the current runtime.

Typical use cases:

- temporary application state
- development and testing
- default datasets

---

## OfflineStore

Datasets are stored persistently in the browser using **IndexedDB**.

Typical use cases:

- offline-capable applications
- local user data
- client-side caching

---

## RemoteStore

Datasets are stored on a remote server.

Typical use cases:

- multi-user applications
- shared application data
- realtime collaboration

---

# Direct Data Access with `ccm.get()`

For simple read operations, CCM provides the convenience function `ccm.get()`.

~~~javascript
const tasks = await ccm.get(
  { name: "tasks", url: "/api" },
  { done: false }
);
~~~

Internally this performs:

~~~
ccm.store(config)
      ↓
store.get(query)
~~~

---

# Data Dependencies in Configurations

`ccm.get()` can also be used to declare **data dependencies inside component configurations**.

Example:

~~~javascript
config: {
  tasks: [ "ccm.get", { name: "tasks", url: "/api" }, { done: false } ]
}
~~~

During instance creation, CCM automatically resolves the dependency and injects the loaded datasets into the component configuration.

This allows components to declare required data **declaratively** without manual loading logic.

---

# Storage Independence

A central design goal of CCM is **storage independence**.

Components interact only with the datastore API and do not depend on a specific storage implementation.

~~~
InMemoryStore   → development
OfflineStore    → offline applications
RemoteStore     → production server
~~~

Switching between storage layers does not require changes to component logic.