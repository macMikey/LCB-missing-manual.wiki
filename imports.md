```
Import
 : 'use' <Name: Identifier>
```

The `use` clauses allow a module to refer to another module by importing all the target module’s public definitions into its namespace.

The name of the module specified must be its full name, e.g. com.livecode.canvas.

A module may use any other module, as long as doing so does not cause a cycle in the dependency graph.

Note: The current IDE and extension installation system does not yet implement arbitrary dependencies – the only dependencies it understands are those which are builtin to the system (e.g. com.livecode.canvas). However, you can still write and test out modules with dependencies locally – they just cannot be uploaded to the extensions portal.

# References
[LCB Language Reference] (https://livecode.com/topic/livecode-builder-language-reference/)