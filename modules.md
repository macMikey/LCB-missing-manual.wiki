```
Module
 : 'module' <Name: Identifier> SEPARATOR
 { ( Definition | Metadata | Import ) SEPARATOR }
 'end' 'module'
```
The smallest compilable unit of LiveCode Builder is the module. Each module is uniquely named using reverse DNS notation, and the names of modules are considered to live in a global namespace.

A module is a collection of public and private definitions, including constants, variables, types and handlers.

A module may depend on another module through import. An imported modules public definitions become accessible to the importing module.

Note: For integration with the existing LiveCode system, there are two module variants which may be used. Widgets (use ‘widget’ instead of ‘module’) and Libraries (use ‘library’ instead of ‘module’). A widget appears in LiveCode as a control, whilst a library adds all its public handlers to the bottom of the message path.

# References
[LCB Language Reference] (https://livecode.com/topic/livecode-builder-language-reference/)