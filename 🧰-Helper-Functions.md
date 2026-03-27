The `ccm.helper` namespace provides utility functions used internally by the framework and available to component developers.
They simplify common tasks such as configuration handling, dependency resolution, data processing, and instance interaction.
These functions are not part of the core API but support common implementation tasks.

All helpers are available via:

```js
ccm.helper.<function>
```

# clone

Creates a deep copy of a value.

## Syntax

```js
ccm.helper.clone(value)
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| value | * | Value to clone |

## Return Value

Deep copy of the provided value.

## Notes

- Cyclic references are handled safely.
- Some special objects (e.g. DOM elements, functions) are not cloned.

# datasetsToStore

Converts an array of datasets into a datastore-compatible object.

## Syntax

```js
ccm.helper.datasetsToStore(arr)
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| arr | Array | Array of datasets |

## Return Value

Object keyed by dataset keys.

# deepValue

Gets, sets, or deletes nested values via dot notation.

## Syntax

```js
ccm.helper.deepValue(obj, path [, value])
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| obj | Object | Target object |
| path | string | Dot path |
| value | * | Optional value |

## Return Value

Retrieved or set value.

## Notes

- If `value` is provided, the value is set.
- If `value` is `undefined`, the property is deleted.

# embed

Embeds a component via `<ccm-app>`.

## Syntax

```js
ccm.helper.embed(element)
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| element | HTMLElement | Host element |

## Return Value

Promise resolving to instance.

# findInAncestors

Finds a property in the instance hierarchy.

## Syntax

```js
ccm.helper.findInAncestors(instance, prop)
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| instance | Object | Starting instance |
| prop | string | Property name |

## Return Value

First matching value or `null`.

# findRoot

Returns the root instance.

## Syntax

```js
ccm.helper.findRoot(instance)
```

## Return Value

Root instance.

# generateKey

Generates a unique key.

## Syntax

```js
ccm.helper.generateKey()
```

## Return Value

Unique key string.

# integrate

Merges priority data into a dataset.

## Syntax

```js
ccm.helper.integrate(priodata, dataset)
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| priodata | Object | Priority data |
| dataset | Object | Target dataset |

## Return Value

Modified dataset.

## Notes

- Mutates dataset.

# isComponent

Checks whether a value is a valid ccmjs component object.

## Syntax

```js
ccm.helper.isComponent(value)
```

## Return Value

Boolean.

# isDataset

Checks whether a value is a valid dataset.

## Syntax

```js
ccm.helper.isDataset(value)
```

## Return Value

Boolean.

# isDependency

Checks whether a value is a ccmjs dependency.

## Syntax

```js
ccm.helper.isDependency(value)
```

## Return Value

Boolean.

# isFramework

Checks whether a value is a ccmjs framework instance.

## Syntax

```js
ccm.helper.isFramework(value)
```

## Return Value

Boolean.

# isInstance

Checks whether a value is a ccmjs component instance.

## Syntax

```js
ccm.helper.isInstance(value)
```

## Return Value

Boolean.

# isKey

Checks whether a value is a valid ccmjs key.

## Syntax

```js
ccm.helper.isKey(value)
```

## Return Value

Boolean.

# isNonCloneable

Checks whether a value should not be cloned.

## Syntax

```js
ccm.helper.isNonCloneable(value)
```

## Return Value

Boolean.

# isObject

Checks whether a value is an object.

## Syntax

```js
ccm.helper.isObject(value)
```

## Return Value

Boolean.

# isStore

Checks whether a value is a datastore accessor.

## Syntax

```js
ccm.helper.isStore(value)
```

## Return Value

Boolean.

# isSubset

Checks whether an object is a subset of another object.

## Syntax

```js
ccm.helper.isSubset(query, target)
```

## Return Value

Boolean.

# loading

Creates a loading indicator element.

## Syntax

```js
ccm.helper.loading()
```

## Return Value

HTMLElement.

# mapObject

Maps values from one object structure to another.

## Syntax

```js
ccm.helper.mapObject(source, mapper)
```

## Return Value

Mapped object.

# parseComponentURL

Parses a component URL and extracts metadata.

## Syntax

```js
ccm.helper.parseComponentURL(url)
```

## Return Value

Metadata object.

# prepareConfig

Prepares a configuration before dependency resolution.

## Syntax

```js
ccm.helper.prepareConfig(config [, defaults])
```

## Return Value

Promise resolving to configuration.

# runQuery

Filters a collection of objects using a query.

## Syntax

```js
ccm.helper.runQuery(query, objects)
```

## Return Value

Array of matching objects.

# solveDependencies

Resolves all dependencies in a structure.

## Syntax

```js
ccm.helper.solveDependencies(obj [, instance])
```

## Return Value

Promise resolving to processed structure.

# solveDependency

Resolves a single dependency.

## Syntax

```js
ccm.helper.solveDependency(dependency [, instance])
```

## Return Value

Promise resolving to result.

# stringify

Serializes a value into valid JSON.

## Syntax

```js
ccm.helper.stringify(value [, replacer, space])
```

## Return Value

JSON string.