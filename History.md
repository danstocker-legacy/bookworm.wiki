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