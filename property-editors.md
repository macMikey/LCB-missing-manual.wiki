* as of this writing, there is no documentation on the property editors.
let's see if we can fix that.
* also, there is a `subeditor`

# Location in the LCBundle 
The property editors are generally located at
`Tools/Toolset/palettes/inspector/editors/com.livecode.pi.*`

**NOTE** there are editors that are not enumerated, above. example. com.livecode.pi.integer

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