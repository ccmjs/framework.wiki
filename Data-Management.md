# Overview

CCM provides a unified abstraction for storing and retrieving application data.

Data access is handled through two closely related API functions:

- `ccm.store()` – creates a datastore accessor  
- `ccm.get()` – retrieves datasets directly

A **datastore accessor** represents an interface to a datastore and provides a consistent API for reading, writing, and querying datasets.

Depending on the configuration, data may be stored:

- in memory
- persistently in the browser
- on a remote server

All datastore implementations share the same interface. Components therefore remain independent of the underlying storage mechanism.

---

# Dataset Structure

A **dataset** is a plain JavaScript object that contains a unique `key`.

Example:

~~~json
{
  "key": "task1",
  "title": "Buy milk",
  "done": false
}
~~~

The `key` uniquely identifies a dataset within a datastore.

Apart from the key, datasets may contain arbitrary properties and do not require a predefined schema. This schema-free model allows CCM components to operate on a wide range of data structures.

---

# Datastore Concept

A datastore represents a logical collection of datasets.

Conceptually:

```
Datastore
├─ Dataset
├─ Dataset
└─ Dataset
```

Components do not interact directly with storage systems. Instead they use a **datastore accessor** that encapsulates all data operations.

```
Component
     │
     │ uses
     ▼
Datastore Accessor
     │
     ▼
Datastore Implementation
(InMemory / Offline / Remote)
```

This abstraction ensures that component logic remains independent of specific persistence technologies.

---

# Datastore API

All datastore implementations provide the same asynchronous API.

| Method | Description |
|------|-------------|
| `get()` | Retrieves a dataset by key or multiple datasets via query |
| `set()` | Creates or updates a dataset |
| `del()` | Deletes a dataset |
| `count()` | Returns the number of datasets matching a query |
| `clear()` | Removes all datasets from the datastore |

All methods return Promises.

---

# Storage Layers

CCM datastores can operate on different storage layers. These layers differ mainly in persistence and scope.

| Storage Layer | Implementation | Description |
|---------------|---------------|-------------|
| Runtime Memory | InMemoryStore | Data stored in a JavaScript object. Lost when the page reloads. |
| Browser Storage | OfflineStore | Data stored in IndexedDB inside the browser. Persistent locally. |
| Server Storage | RemoteStore | Data stored in a server-side database and shared across clients. |

Because the same datastore API is used for all layers, components can operate with any of them without code changes.

---

# Datastore Types

The datastore implementation is selected automatically based on the configuration passed to `ccm.store()`.

## InMemoryStore

Stores datasets in a JavaScript object inside the current runtime.

Characteristics:

- volatile storage
- fastest access
- data is lost when the page reloads

Typical use cases:

- temporary application state
- development and testing
- default datasets in component configurations

---

## OfflineStore

Stores datasets persistently in the browser using **IndexedDB**.

Characteristics:

- persistent across page reloads
- operates entirely client-side
- no server required

Typical use cases:

- offline-capable applications
- local user data
- client-side caching

---

## RemoteStore

Stores datasets on a remote server via HTTP requests.

Characteristics:

- persistent server-side storage
- shared across multiple clients
- optional authentication
- optional realtime updates via WebSockets

Typical use cases:

- multi-user applications
- shared application data
- collaborative tools

---

# Creating a Datastore

A datastore accessor is created using `ccm.store()`.

```javascript
const store = await ccm.store({
  name: "tasks",
  url: "/api"
});
```

Depending on the configuration, CCM automatically selects the appropriate datastore implementation.

### In-memory datastore

```javascript
ccm.store({
  datasets: [
    { key: "a", value: 1 },
    { key: "b", value: 2 }
  ]
});
```

### Browser persistence

```javascript
ccm.store({
  name: "local_tasks"
});
```

### Remote datastore

```javascript
ccm.store({
  name: "tasks",
  url: "/api"
});
```

---

# Reading Data

Datasets are retrieved using `get()`.

```javascript
const task = await store.get("task1");
```

If the dataset exists, the dataset object is returned.  
If no dataset exists, the result is:

```
null
```

---

# Querying Datasets

Queries allow retrieving multiple datasets.

```javascript
const tasks = await store.get({ done: false });
```

Example result:

```javascript
[
  { key: "task1", done: false },
  { key: "task2", done: false }
]
```

Queries match datasets whose properties satisfy the given conditions.

---

# Writing Data

Datasets are created or updated using `set()`.

```javascript
await store.set({
  key: "task1",
  title: "Buy milk"
});
```

If the dataset already exists, it is updated.  
If it does not exist, a new dataset is created.

If no key is provided, a key is generated automatically.

---

# Deleting Data

Datasets can be removed using `del()`.

```javascript
await store.del("task1");
```

The operation resolves to the deleted dataset or `null` if the dataset did not exist.

---

# Counting Datasets

The number of datasets matching a query can be determined using `count()`.

```javascript
const total = await store.count({ done: false });
```

---

# Clearing a Datastore

All datasets can be removed using `clear()`.

```javascript
await store.clear();
```

---

# Direct Data Access with `ccm.get()`

For simple read operations, CCM provides the convenience function `ccm.get()`.

```javascript
const tasks = await ccm.get(
  { name: "tasks", url: "/api" },
  { done: false }
);
```

Internally this performs:

```
ccm.store(config)
      ↓
store.get(query)
```

This function is particularly useful when declaring **data dependencies in component configurations**.

Example:

```javascript
config: {
  tasks: [ "ccm.get", { name: "tasks", url: "/api" }, { done: false } ]
}
```

---

# Realtime Updates

Remote datastores may observe dataset changes.

```javascript
const store = await ccm.store({
  name: "tasks",
  url: "/api",
  observe: { project: "demo" },
  onchange: updateUI
});
```

When datasets matching the observation query change, the server sends notifications via WebSocket and the `onchange` callback is executed.

This enables realtime applications such as collaborative tools or dashboards.

---

# Storage Independence

A central design goal of CCM is **storage independence**.

Components interact only with the datastore API and do not depend on a specific storage implementation.

```
InMemoryStore   → development
OfflineStore    → offline applications
RemoteStore     → production server
```

No component code needs to change when switching between these storage layers.

---

# Architectural Principle

CCM separates application logic from data storage.

```
Component
     │
     │ uses
     ▼
Datastore Accessor
     │
     ▼
Storage Implementation
(InMemory / Offline / Remote)
```

Components define **how data is used**, while datastore implementations define **where data is stored**.

This separation improves modularity, reuse, and long-term maintainability of CCM-based applications.