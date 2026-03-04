# Overview

CCM provides a unified abstraction for storing and retrieving application data.

Data is accessed through two closely related API functions:
- ccm.store() – creates a datastore accessor
- ccm.get() – retrieves datasets directly

A datastore accessor represents a collection of datasets and provides a consistent API for reading, writing, and querying data.

Depending on the configuration, data may be stored:
- only in memory
- persistently in the browser
- on a remote server

All datastore types share the same interface.
Components therefore remain independent of the underlying storage mechanism.