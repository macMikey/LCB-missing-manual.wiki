# Type of extension
 The first word of your .lcb file will determine what you are doing with it
keyword | description
-- | --
widget | interface object
library | code that can be called from LCS. The main reason to create a library is to be able to access OS API's

# Modules
There are several `USE` headers that allow LCB to load various support modules
* `use` these to add their functionality
* `use` lines should go above other at the top of other definitions in your .lcb file

name | description
-- | --
com.livecode.canvas |
com.livecode.engine |
com.livecode.widget |
com.livecode.foreign |
com.livecode.library.iconsvg |
com.livecode.library.widgetutils |
