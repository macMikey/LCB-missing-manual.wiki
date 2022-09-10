At the moment, due to the nature of the parser being used, keywords are all case-sensitive and reserved. The result of this is that, using all lower-case identifiers for names of definitions should be avoided. However, identifiers are case-insensitive – so a variable with name pFoo can also be referenced as PFOO, PfOO, pfoO etc.

Aside: The current parser and syntax rules for LiveCode Builder are constructed at build-time of the LiveCode Builder compiler and uses bison (a standard parser generator tool) to build the parser. Unfortunately, this means that any keywords have to be reserved as the parser cannot distinguish the use of an identifier in context (whether it is a keyword at a particular point, or a name of a definition).

It is highly recommended that the following naming conventions be used for identifiers:

* tVar – for local variables
* pVar – for in parameterns
* rVar – for out parameters
* xVar – for inout parameters
* mVar – for global variables in widgets
* sVar – for global variables in libraries
* kConstant – for constants

Use identifiers starting with an uppercase letter for handler and type names.

By following this convention, there will not be any ambiguity between identifiers and keywords. (All keywords are all lower-case).

Note: When we have a better parsing technology we will be evaluating whether to make keywords case-insensitive as well. At the very least, at that point, we expect to be able to make all keywords unreserved.

# References
[LCB Language Reference] (https://livecode.com/topic/livecode-builder-language-reference/)