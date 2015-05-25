0.3.0
-----

Version 0.3.0 is essentially a re-write. While most of the functionality remains the same, class APIs and event mechanisms do change.

This version introduces a number of new concepts:

- *Ad-hoc* entities, primarily for dealing with entity attributes.
- Appending nodes, a concept that was absent in *flock*, but has been frequently used in the data binding mechanism of applications relying on bookworm. Appending means changing more than one child nodes of a specific entity, most frequently used in updating collections.
- Events are no longer associated with entity paths, but entity keys, side-stepping the costly and non-forward compatible conversions from event paths to entity keys. As a result of this, [flock]() is no longer a dependency. Events are triggered on the now `Evented` keys rather than cache paths.

Version 0.3.0 also clears up binding terminology. Bindings that are triggered when any child entity changes are prefixed with "Content" ("...ContentAccess", "...ContentChange", "...ContentAppend"). Bindings that trigger *only* when the specified entity was replaced, have no prefix ("...Access", "...Change", "...Append").

### API changes

- Removed:
    - `String`
        - `.toEntity()`
    - `Array`
        - `.toEntity()`
    - `Document`
        - `.getDocumentAttribute()`
    - `DocumentKey`
        - `.getAttributePath()`
        - `.getConfigPath()`
    - `Entity`
        - `.unsetKey()`
    - `EntityBound`
        - `.isBound()`
        - `.bindToEntity()`
        - `.bindToEntityNode()`
        - `.unbindFromEntity()`
        - `.bindToEntityNodeChange()`
        - `.bindToEntityBeforeChange()`
        - `.bindToEntityNodeBeforeChange()`
        - `.unbindFromEntityChange()`
        - `.bindToEntityNodeAccess()`
- Added:
    - `Document`
        - `.getFieldsEntity()`
    - `Entity`
        - `.getAttribute()`
        - `.appendNode()`
        - `.unsetNode()`
    - `EntityKey`
        - `.getConfigKey()`
        - `.toEntity()`
    - `EntityBound`
        - `.bindToEntityContentAccess()`
        - `.unbindFromEntityContentAccess()`
        - `.bindToEntityContentChange()`
        - `.unbindFromEntityContentChange()`
        - `.bindToFieldChange()`
        - `.unbindFromFieldChange()`
        - `.bindToEntityContentAppend()`
        - `.unbindFromEntityContentAppend()`
        - `.bindToEntityAppend()`
        - `.unbindFromEntityAppend()`

### Migrating from version 0.2

Some aspects of the migration process is as simple as renaming method names, in other places some refactoring is needed.

**Renames**

- `.bindToEntityAccess()` -> `.bindToEntityContentAccess()`
- `.bindToEntityNodeAccess()` -> `.bindToEntityAccess()`
- `.bindToEntityChange()` -> `.bindToEntityContentChange()`
- `.bindToEntityNodeChange()` -> `.bindToEntityChange()`

**Refactoring**

- `.bindToEntityBeforeChange()` & `.bindToEntityAfterChange()`:
    - `.bindToEntityContentChange()` when a *single node* changes
    - `.bindToEntityContentAppend()` when *multiple children of a single node* changes
    - `.bindToFieldChange()` when a field or whole parent document changes
- `.bindToEntityNodeBeforeChange()` & `.bindToEntityNodeAfterChange()`:
    - `.bindToEntityChange()` when a *single node* changes
    - `.bindToEntityAppend()` when *multiple children of a single node* changes
    - `.bindToFieldChange()` when a field or whole parent document changes
- `.isBound()`:
    Re-binding to the same key / method / event combination has no effect, therefore testing whether the instance is bound to anything is pointless.
- `.bindToEntity()` & `.bindToEntityNode()` & `.unbindFromEntity()`:
    Binding to custom events is no longer supported by `EntityBound`. To subscribe to custom entity events, use the subscription API on `bookworm.entityEventSpace`.
- `.unbindFromEntityAccess()`:
    Unbinding from all access events is no longer supported. Use `.unbindAll()` or unbind from the specific event / key / method combination.
- `.unbindFromEntityChange()`:
    Unbinding from all change events is no longer supported. Use `.unbindAll()` or unbind from the specific event / key / method combination.

0.2.6 - 0.2.8
-------------

Updates dependencies

0.2.5
-----

- Updates evan & sntls
- Makes sure entity paths are made up of strings.

0.2.4
-----

- Extends `CollectionField` API
    - `.getItemKeyByValue()`
    - `.getItemByValue()`
- Various improvements & fixes

0.2.3
-----

Adds binding methods for `before-change` events.

- `EntityBound.bindToEntityBeforeChange()`
- `EntityBound.bindToEntityNodeBeforeChange()`

0.2.2
-----

Adds troop 0.8.0 as optional dependency.

0.2.1
-----

- Adds `Field.getSilentAttribute()` and `Field.getSilentValue()`.
- Various improvements and fixes

0.2.0
-----

Breaking changes:

- Renames `bookworm.documents` container to `bookworm.entities` to reflect that it's not restricted to documents.
- Prepends default document paths with 'document'. Document keys now look like `document>documentType>documentId`, fields `document>documentType>documentId>fieldName`, etc.
- Changes `bookworm.config` structure. Having document keys prepended, the config container, which is essentially a non-evented entity container (similar to `bookworm.entities`).
- Removes redundant properties from entity classes. Use `.entityKey` instead of:
    - `Document.documentKey`
    - `Field.fieldKey`
    - `Item.itemKey`

Other changes:

- Adds entity key removal.
    - Eg. `'user/1234'.toDocument().unsetKey()` removes document node from the cache.
- Adds documentation including reference and readme.
- Various fixes and improvements.

0.1.1
-----

Fixes NPM build. Identical to version 0.1.0.

0.1.0
-----

First release.