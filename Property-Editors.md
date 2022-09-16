# Contents
* [Built-in Property Editors](https://github.com/macMikey/LCB-missing-manual/wiki/Property-Editors/_edit#built-in-property-editors)
* [Location in the LiveCode Bundle](https://github.com/macMikey/LCB-missing-manual/wiki/Property-Editors/_edit#property-editors)
* [Creating Custom Property Editors](https://github.com/macMikey/LCB-missing-manual/wiki/Property-Editors/_edit#creating-custom-property-editors)
* [Extending LiveCode's Property Getters and Setters](https://github.com/macMikey/LCB-missing-manual/wiki/Property-Editors/_edit#property-getters-and-setters)
* [References](https://github.com/macMikey/LCB-missing-manual/wiki/Property-Editors/_edit#references)



# Built-in Property Editors

Name | Description | Default Appearance | Optional Appearance
-- | -- | -- | --
com.livecode.pi.script |
com.livecode.pi.stackfiles |
com.livecode.pi.file |
com.livecode.pi.svgicon |
com.livecode.pi.datagrid |
com.livecode.pi.nudge |
com.livecode.pi.color |
com.livecode.pi.pattern |
com.livecode.pi.colorwithalpha |
com.livecode.pi.svgiconfilter |
com.livecode.pi.customprops |
com.livecode.pi.distribute |
com.livecode.pi.gradient |
com.livecode.pi.point |
com.livecode.pi.decorations |
com.livecode.pi.relayer |
com.livecode.pi.textcontents |
com.livecode.pi.geometry |
com.livecode.pi.multiplechoice |
com.livecode.pi.boolean |
com.livecode.pi.dimension |
com.livecode.pi.gradientramp |
com.livecode.pi.imageid |
com.livecode.pi.text |
com.livecode.pi.editorlist |
com.livecode.pi.font |
com.livecode.pi.number |
com.livecode.pi.textalign |
com.livecode.pi.timezone |
com.livecode.pi.align |
com.livecode.pi.navbar |
com.livecode.pi.datagridcolumns |
com.livecode.pi.dgcolumnbehavior |
com.livecode.pi.filelist |
com.livecode.pi.graphiceffect |
com.livecode.pi.equalize |
com.livecode.pi.aligncenter |
com.livecode.pi.array |
com.livecode.pi.textstyle |
com.livecode.pi.radiogroup |
com.livecode.pi.action |
com.livecode.pi.string |
com.livecode.pi.enum |
com.livecode.pi.set |







# Location in the LiveCode Bundle 
The property editors are generally located at
`Contents/Tools/Toolset/palettes/inspector/editors/com.livecode.pi.*`

**NOTE** There are also editors that are not enumerated, above. example. com.livecode.pi.integer




# Creating Custom Property Editors
If you want to either have a separate panel (tab) for the properties for your widget or you want to implement a property type that the other editors cannot support, you are going to be creating a custom editor.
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



# Extending LiveCode's Property getters and setters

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

* [LiveCode Global 2018 Day 1: Hacking the IDE: properties, with Elanor Buchanan](https://livecode.com/topic/hacking-the-ide-properties-elanor-buchanan-2pm/) - this presentation is paywalled.
* [Property Definition Data Files](https://github.com/livecode/livecode-ide/blob/develop/Toolset/resources/supporting_files/property_definitions/PROPERTY_DEFINITIONS_README.md)