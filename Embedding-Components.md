# Overview

Embedding in CCM is based on a strict separation between component definitions and component instances.
A component describes what can be instantiated, while an instance represents a concrete, running app created from a component and a specific configuration.

The ccmjs framework provides three closely related API functions for embedding:

* `ccm.component()` - Registering a Component Definition
* `ccm.instance()` - Creating an Instance
* `ccm.start()` - Creating and Running an Instance

They build upon each other and differ mainly in how much control they give over instantiation and execution.

# Registering a Component Definition

`ccm.component()` is the lowest-level entry point for embedding.
It loads a component definition (by object, index, or URL), validates it, and registers it in the framework.

During this process, ccmjs determines the framework version required by the component.
If that version is not yet present on the page, it is loaded automatically and the registration is delegated to the correct framework instance. As a result, every component is always bound to its own compatible ccmjs version.

The function does not create an instance.
Instead, it returns a clone of the registered component object.
The original component definition remains encapsulated inside the framework and cannot be modified from the outside.
This ensures that once a component version is registered, it cannot be modified by other components or application code.

The returned component object provides convenience methods such as `component.instance()` and `component.start()`, which can be used to create instances manually.

# Creating an Instance

`ccm.instance()` creates a concrete instance from a registered component and a specific configuration.
If the component is not yet registered, it is registered implicitly using `ccm.component()`.

Instance creation is more than simple object construction.
The configuration is fully prepared and merged, all declarative dependencies are resolved at runtime, and a DOM structure is created for the instance. Each instance receives its own host element (`instance.host`), an optional Shadow DOM (`instance.root`), and a dedicated content element (`instance.element`) that the component can render into.

If a component reuses other components or instances via declarative dependencies, a dependency tree emerges at runtime.
Each instance knows its parent (`instance.parent`) and its children (`instance.children`), and the created instance becomes the root of this tree.

After creation, all involved instances are initialized in a well-defined lifecycle order.
First, optional `init()` methods are called top-down.
After that, optional `ready()` methods are executed bottom-up.
At this point, the instance is fully prepared but **not yet running**.

The instance is returned to the caller, who retains the only external reference to it.

# Creating and Running an Instance

`ccm.start()` is the most convenient and commonly used embedding function.
It combines component registration and instance creation and immediately starts the instance.

Internally, it performs the same steps as `ccm.instance()`, including dependency resolution and lifecycle initialization.
Once the instance is ready, its `start()` method is invoked automatically.

This is the moment when the component renders its UI into `this.element` and activates its application logic.
The returned value of `ccm.start()` is the created instance, already running and embedded in the specified web page area.

The following applies to all this functions:
If the component depends on a different ccmjs version, the call is delegated to the appropriate framework instance, and the result is forwarded back to the caller.

# Instance Lifecycle and Rendering

Every CCM instance follows the same lifecycle.
After creation, `init()` is called (if defined), followed by `ready()`.
Only after the entire dependency tree is ready does start() run.

Rendering is always performed inside instance.element.
The surrounding structure — including the host element, optional Shadow DOM, and Light DOM access when embedded via <ccm> — is managed by the framework.

The configuration option root allows explicit control over Shadow DOM usage (`"open"`, `"closed"`, or `"none"`), enabling both strict encapsulation and seamless DOM integration.

# Choosing the Right Entry Point

Use `ccm.component()` when you want explicit control over component registration and instance creation.
Use `ccm.instance()` when you need full lifecycle control and want to decide yourself when an instance should start.
Use `ccm.start()` when embedding a standalone app and you want the simplest and most direct approach.

All three functions are fully compatible and interoperable, differing only in their level of abstraction and control.
