### 0.99.2

* Migrate some tests from -validator which weren't migrated yet.
* Make `TreePointer` safer to use: make an `ImmutableList.copyOf()` its arguments.
* Add `.isEmpty()` and a new `.of()` static constructor to `JsonPointer`.

### 0.99.1

* Import the core processing and logging infrastructure from <a href="https://github.com/fge/json-schema-validator">json-schema-validator</a>.
* Reimplement `JsonPointer` into a more easily manageable/exportable component.
