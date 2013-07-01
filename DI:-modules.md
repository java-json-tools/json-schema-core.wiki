# What that is

This highlights all injection points in the architecture.

This supposes that -core has all the base classes, some of which are currently in -validator, such as `Keyword`, `Digester`, `FormatAttribute`, `KeywordValidator`.

# Modules

## ReaderModule

### Role

Describes how to load schema instances.

### Dependencies

None.

### Contents

* Parsing options.
* In the future: `JsonParser` implementation.
* Addressing mode.

## ResolverModule

### Role

Describes how to resolve JSON References.

### Dependencies

ReaderModule (for parsing input streams and generating `SchemaTree` instances).

### Contents

* Preloaded schemas.
* List of `URIDownloaders`.
* Namespace, URI redirections.


## SyntaxModule

### Role

* Checks a schema syntax. Version dependent.

### Dependencies

None.

### Contents

* List of `SyntaxChecker`s.
* List of messages. (FIXME: split?)
* In the future? List of `PointerCollector`s if syntax checking can be split in two.
