metadata that can be defined for properties, that affects how they are treated in the property inspector

## Label
This is the label that will be used in the property inspector if the user prefers to use readable labels instead of the property name.
`metadata myProperty.label is "The Label"`

## Section
This is the section that the property data will appear under. These correspond to the tabs in the property inspector.
Note the default is "Basic", which is the leftmost section
`metadata myProperty.section is "Colors"`

## Editor
This is the editor to be used to edit the property. See the [Extending LiveCode](https://livecode.com/topic/extending-livecode-guide/) guide for more information on property editors.
**NOTE: As of this writing, the Extending Livecode guide does not include any information about the editors)**

User Visible

Controls whether the property appears in the property inspector.

Read Only

Controls whether the property can be modified in the property inspector.

Group

Properties can be grouped in the inspector so that they appear in the same row. If there is more than one property in a group, their editors will be arranged side-by-side if possible.

Default

The default value for the property. When the object is created in the IDE (eg by dragging from the Tools palette), all properties are set to their defaults.

Default values may use the execute: syntax. If they do, the script is executed, and the default value for the property is whatever is in the it variable afterward.

Occurrences of \n in not-executable default values are replaced by return characters.

Options

The options for an enum or set property. These should be comma delimited.

If the display value of an option differs from its actual value, this can be achieved by using colon separation, eg opt1:Option 1,opt2:Option 2,...

Option values may use the execute: syntax. If they do, the script is executed, and the options for the property are whatever is in the it variable afterward.

Subsection

Not currently used, but may be in the future to specify a level of grouping between group and section.

Min

The minimum value of a numeric property.

Max

The maximum value of a numeric property.

Step

The amount by which a numeric property should be incremented/decremented by any numeric twiddle.

### References
[Property data files](https://github.com/livecode/livecode-ide/blob/develop/Toolset/resources/supporting_files/property_definitions/PROPERTY_DEFINITIONS_README.md)