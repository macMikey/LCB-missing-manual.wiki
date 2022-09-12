There are several `USE` headers that allow [LCB to load various support modules (dependencies/libraries)](https://github.com/macMikey/LCB-missing-manual/wiki/Extending-LiveCode,-9.6.5#importing-libraries)
* `use` these to add their functionality
* `use` lines should go above other at the top of other definitions in your .lcb file

name | description
-- | --
com.livecode.canvas | Provides the syntax and types for 2D drawing allowing developers to draw to a canvas. Required if creating a widget.
com.livecode.engine | Contains syntax for all extension building such as "dispatch" and "log".
com.livecode.widget | Contains syntax specific to widget building such as "my width" and "the mouse position".
com.livecode.library.iconsvg |
com.livecode.library.widgetutils |

