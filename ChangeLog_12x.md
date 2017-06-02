### 1.2.8
* Rhino on Dalvik/ART
* Add ability to configure cache sizes in json-schema-core

### 1.2.5

* Fix issue #15: URNs were incorrectly normalized

### 1.2.4

* Introduce `SchemaKey`; allows to cure [issue #102 of -validator](https://github.com/fge/json-schema-validator/issues/102).

### 1.2.3

* Fix bug with resource loading using `JsonLoader`; sometimes `JsonLoader.class.getResource()` doesn't work, fall back to the current context classloader in this case.
* Add missing message key in syntax messages.

### 1.2.1

* Fix bug with Rhino context: sealing the context can conflict with other
  packages which also do this, such as, for instance, WebLogic.

### 1.2.0

* New major version.
