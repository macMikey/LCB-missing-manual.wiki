widget or libarary metadata is not the same as [property metadata](https://github.com/macMikey/LCB-missing-manual/wiki/property-metadata)
```
Metadata
 : 'metadata' <Name: Identifier> 'is' <Value: String>
```

The metadata clauses allow a set of key-values to be encoded in the compiled module. These are not used in compilation or execution, but may be used by the system loading and using the module.

At the moment, the following keys are understood:

* `title`: a human-readable name for the module
* `description`: a simple description of the module’s purpose
* `version`: a string in the form X.Y.Z (with X, Y and Z integers) describing the modules version
* `author`: the name of the author of the module

Note: The current metadata mechanism is unlikely to remain part of the language. It is intended that it will be replaced by a package description file, which will allow modules to be grouped together with other resources.
