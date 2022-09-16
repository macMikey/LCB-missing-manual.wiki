* As of this writing, there is no documentation on the property editors.
* Also, there is a `subeditor` - to document

# Property Definition Files
For non-widget LiveCode objects, these can be found in
`Contents/Tools/Toolset/resources/supporting_files/property_definitions`
* .tsv files, one line per property:
* propertyInfo.txt contains base info about object properties
* Each of the files `com.livecode.interface.classic.<objtype>` contain information on object properties in the context of the given object type.

Item Name|Format|Description
--|--|--
Property Name | propertyName : optionalCustomGetter : optionalCustomSetter | If a custom setter is specified, it must be a command with the following parameters: `<objectLongID>`, `<propertyName`, and `<propertyValue>`.<br>If a custom getter is specified, it must be a function with the parameters `<objectLongID>`, and `<propertyName>`.
Label | | If specified, used instead of Property Name
Section | | Corresponds to a tab in the Property Inspector
Editor | | The editor to be used to edit the property
User Visible | boolean | Controls whether the property appears in the Property Inspector
Read Only | boolean | Controls whether the property can be modified in the Property Inspector
Group | | Grouped properties will appear in the same row, if possible. All properties that specify the same group will be affected. The group name will appear in the Property Inspector.
Default | | Default value assigned when the object is created in the IDE (i.e. by dragging from the Tools palette). Default values may use the `execute:` syntax. If they do, the script is executed, and the contents of the *it* variable are becomes the default value for the property.
Options | comma-delimited | for an `enum` (i.e. a list of options) property - selected from a popup menu.<br>To display a different value in the menu than what is assigned to the property after it is selected, use a colon between the assigned value value and the displayed value, e.g. `opt1:Option 1,opt2:Option 2`
Min | numeric | minimum numeric value. If both a minimum and maximum value are specified, a slider will appear next to the property value for users to use, as well as a field.
Max | numeric | maxinum numeric value. If both a minimum and maximum value are specified, a slider will appear next to the property value for users to use, as well as a field.
Step | numeric | The amount by which a numeric property should be changed. Specifying this will show a stepper control next to the property value, as well as a field.


# Location in the LiveCode bundle 
The property editors are generally located at
`Contents/Tools/Toolset/palettes/inspector/editors/com.livecode.pi.*`

**NOTE** There are also editors that are not enumerated, above. example. com.livecode.pi.integer

# Property Editors
* Each editor is a stack with a group called "template", and a script-only-stack to be used as a behavior for the editor.
* Behaviors must implement 4 basic handlers, as well as any custom code for the editor:

Handler Name | Description
--|--
editorInitialize | Handles any initial setup of the editor
editorResize | Called when the Property Inspector is resized. Use this handler to control layout of the elements in the editor.
editorUpdate | Called when the property value is set, including:<br>* Property Inspector Opens<br>* Property is set in script
valueChanged | Called when the value of the property changes

* There are a number of editor properties that can be set and used by both the editor and the Property Inspector.

Editor Property Name | Description
--|--
editorDefault |
editorEffective |
editorEnabled |
editorMinWidth | Minimum width of the editor. Useful for when grouping properties, for example, to ensure they all appear on the same line.
editorMaxWidth |
editorOptions |
editorValue |
editorWidth |

# Property getters and setters
* Implemented in `revIDELibrary`, in case you need to add some novel behavior.


# Notes for building up this wiki page:
In /behaviors/revinspectorgroupbehavior.livecodescript we have
```
   // Some editors are only slight variants of each other. In this case 
   // we allow the editor behavior itself to configure the options
   switch pPropertyInfo["editor"]
      case "com.livecode.pi.integer"
         put "com.livecode.pi.number" into tEditor
         break
      case "com.livecode.pi.nowraptext"
         put "com.livecode.pi.text" into tEditor
         break
      case "com.livecode.pi.styledtext"
         put "com.livecode.pi.textcontents" into tEditor
         break
      default
         put pPropertyInfo["editor"] into tEditor
         break
   end switch
   
   inspectorOpenEditor tEditor
   
   # Create the editor (need to decide if it's a classic editor (clone a group) 
   # or a new widget editor, in which case it's create control.
   if there is not a stack tEditor then
      put "com.livecode.pi.string" into tEditor
      inspectorOpenEditor tEditor
   end if
```

also in /behaviors/com.pi.editorlist.livecodescript we have
```
   if tEditorType is "com.livecode.pi.integer" then
      put "com.livecode.pi.number" into tEditorType
   end if
```

# References
[LiveCode Global 2018 Day 1: Hacking the IDE: properties, with Elanor Buchanan](https://livecode.com/topic/hacking-the-ide-properties-elanor-buchanan-2pm/) - this presentation is paywalled.
[Property Definition Data Files](https://github.com/livecode/livecode-ide/blob/develop/Toolset/resources/supporting_files/property_definitions/PROPERTY_DEFINITIONS_README.md)