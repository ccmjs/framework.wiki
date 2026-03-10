# Overview

This page describes the conceptual Client-side Component Model (CCM).
Implementation details of the JavaScript reference implementation (ccmjs)
are documented in the other wiki pages.

The Client-side Component Model (CCM) is a conceptual framework for structuring modular, reusable, and dynamically composable web apps. It defines a runtime-oriented model for building software systems from isolated, versioned, and explicitly connected components.

CCM is not tied to a specific programming language or implementation. It describes an architectural and conceptual approach to client-side software engineering. The [[ccmjs framework]] provides the official JavaScript reference implementation of this model.

Unlike traditional client-side frameworks that assume a single shared runtime and centralized application state, CCM treats components, configurations, and framework versions as independent and explicitly connected entities. This enables long-term compatibility, runtime flexibility, and a high degree of modularity.

In CCM, application structure emerges from declarative dependencies that are resolved automatically at runtime.

# Core Concepts

## Component Definition

A component definition is a reusable blueprint that describes how an application behaves.
The actual application emerges only when an instance is created from that definition.
Instantiation establishes state, lifecycle participation, and a concrete DOM presence.

A definition typically includes:
- a unique identity (name and optionally version),
- a default configuration,
- lifecycle logic,
- instantiation logic.

Definitions are immutable once registered. They serve as stable building blocks from which independent instances can be created.

## Instance

An instance is a concrete runtime realization of a component definition. It is created dynamically by combining a component definition with a configuration object.

Instances encapsulate their internal state and behavior. They are accessed exclusively through explicit JavaScript references returned during instantiation. There is no implicit global access to running instances.

This strict reference-based interaction model strengthens modularity and reduces unintended coupling between parts of an app.

## Configuration

All variability in CCM is expressed declaratively through configuration data. Instead of modifying component code, behavior is customized by providing structured configuration objects.

Configuration is:
- JSON-based,
- composable,
- resolved at runtime.

This approach separates stable component logic from application-specific behavior and encourages reuse across different contexts.

Configuration is the primary mechanism through which applications are assembled in CCM.
Component definitions provide reusable behavior, while configuration determines how these behaviors are combined into concrete applications.

## Declarative Dependencies

Dependencies between components or resources are declared explicitly within configuration data.
These dependencies may refer to components, external resources, functions or datasets provided by a datastore.
They are not resolved through implicit imports or hidden global variables.

Because dependencies are explicit and declarative, the resulting runtime structure is deterministic and transparent.

## Data Management

CCM does not prescribe a specific data persistence mechanism. 
Instead, data sources are treated as external dependencies that can be injected declaratively through configuration.

Components interact with data through a **datastore accessor**, which represents an abstract interface to a datastore. 
The accessor provides operations for reading, writing, and querying datasets while hiding the details of the underlying storage implementation.

This approach allows the same component logic to operate with different persistence strategies, such as in-memory data, browser-based storage, or remote services.

Because data management is configured declaratively, datasets can participate in the same dependency resolution process as components and  other resources. During instantiation, data dependencies may therefore be resolved automatically alongside component and resource dependencies.

The concrete mechanisms for datastore access depend on the chosen framework implementation. In the ccmjs reference implementation, this abstraction is realized through the datastore API (`ccm.store()` and `ccm.get()`), which create and use datastore accessor objects.

# Universal Dependency Model

In CCM, dependencies are not limited to components or external resources.
Functions and application data can also be declared as a dependency.

Different dependency types are expressed using the same structured dependency format: `["ccm.<operation>", ...]`

| Dependency Type | Example |
|-----------------|--------|
| Resource dependency | `["ccm.load", "./templates.html"]` |
| Component instance | `["ccm.instance", "./ccm.chart.js"]` |
| Embedded application | `["ccm.start", "./ccm.quiz.js"]` |
| Mapper function | `["ccm.load", "./mapper.mjs#json2json"]` |
| Data dependency | `["ccm.get", { name: "tasks" }, { done: false }]` |

During instantiation, the framework automatically resolves these dependencies and replaces them with the resulting component objects, instances, functions, or data.
Because the same declarative mechanism is used for resources, components, functions and data, entire application structures can be expressed within configuration objects.
This enables a highly dynamic runtime composition model where applications are assembled from reusable parts without requiring explicit wiring code.

# Runtime Composition

CCM follows a runtime composition model. Components are:
- loaded dynamically,
- instantiated dynamically,
- composed dynamically.

There is no requirement for a build step, bundler, or precompiled dependency graph.
Applications can be assembled, modified, or extended at runtime.
This includes not only component composition but also the dynamic resolution of external resources and data dependencies.

This makes CCM particularly suitable for:
- dynamic learning environments,
- plugin-based systems,
- microfrontend architectures,
- long-lived platforms with evolving requirements.

# Lifecycle Model

Each instance participates in a structured lifecycle that ensures predictable initialization and execution.

Conceptually, the lifecycle consists of two coordinated phases:

## Initialization Phase (Top-Down)

During initialization, configuration is prepared and dependencies are instantiated. This phase propagates from parent components to their declared child dependencies.

## Ready Phase (Bottom-Up)

Once dependencies are initialized, the ready phase ensures that all required subcomponents are available and prepared. This phase propagates upward through the instance tree.

After lifecycle completion, the component’s execution phase can begin explicitly.
This separation guarantees that components start only when their entire dependency structure is resolved.

# Versioning and Isolation

Versioning is a first-class concept in CCM.
Framework versions and component versions are explicitly represented and enforced by the runtime model rather than treated as external metadata or build-time concerns.

Each framework version operates as an independent runtime instance.
Each component version is part of the component’s identity and is bound to a specific framework version.

Multiple versions of the same component and multiple framework versions can therefore coexist within a single web page without interfering with one another. There is no shared mutable global state between versions, and no implicit cross-version interaction.

This strict isolation prevents dependency conflicts, accidental overrides, and unintended coupling between unrelated parts of an application. It allows components and framework implementations to evolve independently while maintaining long-term compatibility.

# Encapsulation and Interaction Model

CCM enforces strict encapsulation:
- Instances are accessible only through explicit references.
- Component definitions cannot be modified after registration.
- There is no global registry of running instances.
- Dependencies must be declared explicitly.

Interaction between components happens only via:
- configuration,
- explicit references,
- declared interfaces.

This approach aligns with capability-based design principles and reduces the architectural attack surface.

# Architectural Positioning

CCM shares conceptual similarities with several architectural paradigms, while maintaining its own distinct identity.

It aligns with:
- Component-Based Software Engineering (CBSE),
- Dependency Injection principles,
- Hexagonal Architecture (Ports & Adapters),
- Capability-based system design,
- Microfrontend concepts.

In particular, CCM supports a hexagonal interpretation in which:
- the component definition contains core application logic,
- external resources and services are injected declaratively,
- infrastructure concerns remain replaceable and loosely coupled.

However, CCM does not prescribe a specific domain architecture. It defines a composition and instantiation model that can host various architectural styles.

# Conceptual Execution Model

Abstractly, instantiation in CCM can be described as:
1. Load component definition
2. Merge configuration
3. Resolve declared dependencies
4. Construct instance tree
5. Execute lifecycle phases
6. Start instance

The exact syntax depends on the chosen implementation. The conceptual sequence, however, remains consistent across implementations.

# Design Goals

The Client-side Component Model was designed to achieve:
- strong modularity,
- runtime flexibility,
- explicit dependency management,
- strict encapsulation,
- version isolation,
- minimal conceptual core complexity.

By separating definitions, configuration, and runtime instances, CCM enables highly dynamic and composable client-side apps without requiring centralized control structures or build-time dependency resolution.

# Implementation

The [[ccmjs framework]] is the official JavaScript reference implementation of CCM.
It realizes the model’s concepts in a practical, production-ready runtime system.

Alternative implementations in other programming languages or execution environments are conceptually possible, as the model itself is implementation-independent.