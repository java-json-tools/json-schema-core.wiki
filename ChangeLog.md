### 0.99.6

* Complete reporting refactoring
* Javadoc updates
* Introduce `CachingProcessor`, deprecate `ProcessingCache`

### 0.99.5

* Full javadoc, at last (although not perfect yet).
* Strengthen a lot of parts on the code with additional tests.
* Use jcip-annotations to document thread safety (or not).
* Some internal code rework.


### 0.99.4

* Import `Frozen`, `Thawed`, `Dictionary{,Builder}`.
* Import all tree and reference packages as well.
* Import `JsonSchemaEquivalence`.
* Import some Javadoc.
* Make `Dictionary` more robust to errors.

### 0.99.3

* Strengthen the core processing classes with regards to ill arguments.
* Add `SchemaVersion`.
* Add `ProcessorMap` as a processor selector according to values of keys in a `Map`.
* Add value holder classes.

### 0.99.2

* Migrate some tests from -validator which weren't migrated yet.
* Make `TreePointer` safer to use: make an `ImmutableList.copyOf()` its arguments.
* Add `.isEmpty()` and a new `.of()` static constructor to `JsonPointer`.

### 0.99.1

* Import the core processing and logging infrastructure from <a href="https://github.com/fge/json-schema-validator">json-schema-validator</a>.
* Reimplement `JsonPointer` into a more easily manageable/exportable component.