the following token types exist in lcb:
* Identifier: `[A-Za-z][A-Za-z0-9.]*`
* Integer: `[0-9]+`
* Real: `[0-9]+”.”[0-9]+([eE][-+]?[0-9]+)?`
* String: `“[^nr”]*”`
* Separator: Any whitespace containing at least one newline
Strings use backslash (\\) as an escape – the following are understood:

* n: LF (ASCII 10)
* r: CR (ASCII 13)
* t: TAB (ASCII 9)
* q: quote `‘”‘`
* `**u{X…X}`: character with unicode codepoint U+X…X – any number of nibbles may be specified, but any values greater than 0x10FFFF will be replaced by U+FFFD.
* \\: backslash ”

**Note:** The presence of ‘.’ in identifiers are used as a namespace scope delimiter.

Note: Source files are presumed to be in UTF-8 encoding.
# References
[LCB Language Reference] (https://livecode.com/topic/livecode-builder-language-reference/)