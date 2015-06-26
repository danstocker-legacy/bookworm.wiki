## 0.3.0

Version 0.3.0 is essentially a re-write. While most of the functionality remains the same, class APIs and event mechanisms went through extensive change.

This version introduces a number of new concepts:

- First and foremost, removes [flock](https://github.com/danstocker/flock) as a dependency. Events are no longer associated with entity paths, but entity keys, side-stepping the costly and non-forward compatible conversions from event paths to entity keys. Events are triggered on the now `Evented` keys rather than cache paths.
- Appending nodes, a concept that was absent in *flock*, but has been frequently used in the data binding mechanism of applications relying on bookworm. Appending means changing more than one child nodes of a specific entity, most frequently used in updating collections.
- The entity config container (`bookworm.config`) changes its structure to be more descriptive, flexible, and self-consistent.
- *Ad-hoc* entities, primarily for dealing with entity attributes.

Version 0.3.0 also clears up binding terminology. Bindings that are triggered when any child entity changes are prefixed with "Content" ("...ContentAccess", "...ContentChange", "...ContentAppend"). Bindings that trigger *only* when the specified entity was replaced, have no prefix ("...Access", "...Change", "...Append").

### API changes

Added:

- `EntityChangeEvent`
- `EntityKey`
	- `EntityKey` to `Entity` conversion
	- `EntityKey.getAttributeKey()`
	- `String.prototype.toEntityKey()`
	- `Array.prototype.toEntityKey()`
- `AttributeKey`
- `DocumentKey`
	- `DocumentKey.getConfigKey()`
- `FieldKey`
	- `FieldKey.getConfigKey()`
	- `FieldKey.getItemType()`
	- `FieldKey.getItemIdType()`
- `Entity`
	- `Entity.getParentEntity()`
	- `Entity.getAttribute()`
	- `Entity.appendNode()`
	- `Entity.unsetNode()`
- `Document`
	- `Document.getFieldsEntity()`
	- `Entity` to `Document` surrogate
- `Field`
	- `Field.getValueEntity()`
	- `Field.toString()`
	- `Entity` to `Field` surrogate
- `Item`
	- `Entity` to `Item` surrogate
- `EntityBound`
	- `EntityBound.bindToEntityContent()`
	- `EntityBound.unbindFromEntityContent()`
	- `EntityBound.bindToEntityContentChange()`
	- `EntityBound.unbindFromEntityContentChange()`
	- `EntityBound.bindToEntityContentAccess()`
	- `EntityBound.unbindFromEntityContentAccess()`
	- `EntityBound.bindToFieldChange()`
	- `EntityBound.unbindFromFieldChange()`

Removed:

- `EntityKey`
	- `EntityKey.toString()`
- `DocumentKey`
	- `DocumentKey.getAttributePath()`
	- `DocumentKey.getConfigPath()`
	- `EntityKey` to `DocumentKey` surrogate
	- `Path` to `DocumentKey` conversion
- `FieldKey`
	- `FieldKey.getAttributePath()`
	- `FieldKey.getValuePath()`
	- `FieldKey.getConfigPath()`
	- `EntityKey` to `FieldKey` surrogate
	- `Path` to `FieldKey` conversion
- `ItemKey`
	- `ItemKey.getItemType()`
	- `EntityKey` to `ItemKey` surrogate
- `ReferenceItemKey`
	- `EntityKey` to `ReferenceItemKey` surrogate
- `Document`
	- `Document.getDocumentAttribute()`
- `Field`
	- `Field.getAttribute()`
	- `Field.getSilentAttribute()`
	- `Field.setAttribute()`
- `EntityBound`
	- `EntityBound.isBound()`
	- `EntityBound.bindToEntityNode()`
	- `EntityBound.bindToEntityNodeChange()`
	- `EntityBound.bindToEntityBeforeChange()`
	- `EntityBound.bindToEntityNodeBeforeChange()`
	- `EntityBound.bindToEntityNodeAccess()`

Changes:

- `EntityBound.bindToEntity()`
- `EntityBound.bindToEntityChange()`
- `EntityBound.bindToEntityAccess()`
- `EntityBound.unbindFromEntity()`
- `EntityBound.unbindFromEntityChange()`
- `EntityBound.unbindFromEntityAccess()`

### Migrating from version 0.2

#### Renames

Some aspects of the migration process is as simple as renaming methods.

- `bindToEntity` to `bindToEntityContent`
- `bindToEntityChange` to `bindToEntityContentChange`
- `bindToEntityAccess` to `bindToEntityContentAccess`
- `unbindFromEntity` to `bindToEntityContent`
- `unbindFromEntityChange` to `bindToEntityContentChange`
- `unbindFromEntityAccess` to `bindToEntityContentAccess`
- `bindToEntityNode` to `bindToEntity`
- `bindToEntityNodeChange` to `bindToEntityChange`
- `bindToEntityNodeAccess` to `bindToEntityAccess`
- `flock.ChangeEvent` to `bookworm.EntityChangeEvent`
- `flock.ChangeEvent.EVENT_CHACHE_CHANGE` to `bookworm.Entities.EVENT_ENTITY_CHANGE`
- `flock.AccessEvent.EVENT_CHACHE_ACCESS` to `bookworm.Entities.EVENT_ENTITY_ACCESS`
- `.afterValue` to `.afterNode`
- `.beforeValue` to `.beforeNode`
- `bookworm.entities.eventSpace` to `bookworm.entityEventSpace`
- `bookworm.entities.subscribeTo` to `bookworm.entityEventSpace.subscribeTo`
- `bookworm.entities.delegateSubscriptionTo` to `bookworm.entityEventSpace.delegateSubscriptionTo`

#### Refactoring

**Events**

With the departure of flock, `flock.ChangeEvent` and `flock.AccessEvent` events have been replaced by `bookworm.EntityChangeEvent` and `evan.Event` events respectively. `EntityChangeEvent` instances carry `.beforeNode` and `.afterNode` instead of `.beforeValue` and `.afterValue`.

**Key conversion**

- Replace calls to `String.toEntityKey()` with conversion to suitable key type. Eg. `’foo/bar’.toDocumentKey()`.
- Expect to-key conversions to return undefined when the key’s components are invalid (`undefined`). Eg. `[‘foo’, undefined].toDocumentKey() // = undefined`.

**Config**

Document and field attributes are now stored separately. Descriptors for both documents and fields are documents themselves, bringing all the functional and structural implications. Field descriptor documents introduce the (meta-)fields `fieldType`, `itemType`, and `itemIdType`. What previously looked like

    document: {
        document: {
            user: {
                name : ‘string’,
								emails: ‘collection’
            }
				}
		}

will now look like:

    document: {
        field: {
            ‘user/name’: { fieldType : ‘string’ },
						‘user/emails’: {
								fieldType: ‘collection’,
								itemType: ‘string’
            }
				}
		}

## 0.2.6 - 0.2.8

Updates dependencies

## 0.2.5

- Updates evan & sntls
- Makes sure entity paths are made up of strings.

## 0.2.4

- Extends `CollectionField` API
    - `.getItemKeyByValue()`
    - `.getItemByValue()`
- Various improvements & fixes

## 0.2.3

Adds binding methods for `before-change` events.

- `EntityBound.bindToEntityBeforeChange()`
- `EntityBound.bindToEntityNodeBeforeChange()`

## 0.2.2

Adds troop 0.8.0 as optional dependency.

## 0.2.1

- Adds `Field.getSilentAttribute()` and `Field.getSilentValue()`.
- Various improvements and fixes

## 0.2.0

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

## 0.1.1

Fixes NPM build. Identical to version 0.1.0.

## 0.1.0

First release.
