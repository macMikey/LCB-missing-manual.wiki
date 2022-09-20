# Contents
* [Documents](https://github.com/macMikey/LCB-missing-manual/wiki/References/_edit#documents)
* [Widgets Course](https://github.com/macMikey/LCB-missing-manual/wiki/References/_edit#widgets-course)
* [LiveCode Global Webinars 2017](https://github.com/macMikey/LCB-missing-manual/wiki/References/_edit#livecode-global-2017) (paywall)
* [LiveCode Global Webinars 2018](https://github.com/macMikey/LCB-missing-manual/wiki/References/_edit#livecode-global-2018) (paywall)
* [Blog Posts](https://github.com/macMikey/LCB-missing-manual/wiki/References#blog-posts)


# Documents
***NOTE: The references below are to versions of the manuals that are on LiveCode's website but...they are not current.  I was able to extract current versions of some docs from the LiveCode binary. They are the versions that are on wiki pages.***
They are located in the binary at `/Contents/Tools/Documentation/guides/`
* [LiveCode Builder Course](https://livecode.com/topic/introduction-2/)
* [Extending LiveCode Guide](https://github.com/macMikey/LCB-missing-manual/wiki/Extending-LiveCode)
* [LiveCode Builder Language Reference](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Language-Reference)
* [LiveCode Builder Style Guide](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Style-Guide)
* [LiveCode Builder Bytecode Reference](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Builder-Bytecode-Reference)
* [LiveCode Documentation Format Reference](https://github.com/macMikey/LCB-missing-manual/wiki/LiveCode-Documentation-Format-Reference)
* [LiveCode Property Data Files](https://github.com/livecode/livecode-ide/blob/develop/Toolset/resources/supporting_files/property_definitions/PROPERTY_DEFINITIONS_README.md)


# Widgets Course
[Widgets Course](https://livecode.com/account/learning/widget-course)
* Hello World Library
* Extended Hello World Library
* Rotated Text Widget
* Extended Rotated Text Widget
* Pie Chart Widget
* Modifying the Line Graph Widget
* Additional Resources


# LiveCode Global Webinars
These are paywalled, and included here for reference for members of the community who have purchased access to them through various bundles or other means.

## LiveCode Global 2017

[Day 1: Building Widgets with Ali Lloyd](https://livecode.com/topic/building-widgets-ali-lloyd-7pm/)
* Math-Minimal Koch snowflake
* Imitate an OS-native checkbox
* Animated checkbox
* Handler variables
* Android-native button
* Other android widgets via Java FFI

[Day 2: Building Widgets with Ali Lloyd](https://livecode.com/topic/building-widgets-ali-lloyd-7pm-3/)
* Vertical Segmented Control
* Developing Android-native widgets in depth: RatingBar
* Infinite LiveCode: Android Native Field
* Return to custom Java resources

[Day 3: Building Widgets with Ali Lloyd](https://livecode.com/topic/building-widgets-day-4-ali-lloyd-7pm/)
* Segmented control toggleHilites property
* Loading custom Java resources
* Palette actions tab navigation
* Infinite LiveCode Objective-C: First Examples

[Day 4: Building Widgets with Ali Lloyd](https://livecode.com/topic/building-widgets-ali-lloyd-3-30pm/)
* iOS native field
* Child Widgets
* Cross-platform native widgets

[Day 5: Building Widgets with Ali Lloyd](https://livecode.com/topic/building-widgets-ali-lloyd-7pm-4/)
* Widget properties and forwards/backwards compatibility
* Native code inclusions
* Compiling java snippets
* Fingerprint Library example
* Android wav recorder

[Day 6: Building Widgets with Ali Lloyd](https://livecode.com/topic/building-widgets-ali-lloyd-7-30pm/)
* `send` / `post` from libraries
* The caller
* Android Speech to Text
* AAR inclusions
* Map widget (including cross-platform structure, Android AAR, and LiveCode Builder Aggregates)


## LiveCode Global 2018
[Day 1: Hacking the IDE with Elanor Buchanan](https://livecode.com/topic/hacking-the-ide-properties-elanor-buchanan-2pm/)
* Property definitions in the IDE (used for configuring the Property inspector)
* Property Editors
* Adding a property to the Property Inspector
* Creating custom property editors

[Day 2: Cross-Platform Widget Structure with Ali Lloyd](https://livecode.com/topic/cross-platform-widget-structure-ali-lloyd-2pm/)
* `NativeView`
* `DestroyView`
* `UpdateView`
* Android Button Implementation
* iOS Button Implementation
* Mac Button Implementation
* Emscripten Button Implementation
* Linux Button Implementation
* Windows Button Implementation
* Shared Module

[Day 3: Writing a Ruler Widget with Elanor Buchanan](https://livecode.com/topic/writing-a-ruler-widget-elanor-buchanan-2pm/)
* Properties
* Modules
* Metadata
* More Properties
* Setter
* Getter
* OnPaint()

[Day 4: TreeView Widget Modifiecation with Elanor Buchanan](https://livecode.com/topic/treeview-widget-modification-elanor-buchanan-2pm/)
* Adding Features
* Adding Libraries
* Adding Properties
* Enhancing Appearance

[Day 6: A Simple Gesture Library in LCB with Elanor Buchanan](https://livecode.com/topic/a-simple-gesture-library-in-lcb-elanor-buchanan-3-30pm/)
* Panning
* Pinch/Zoom
* Rotate
* Recording Touches
* Gestures


# Blog Posts
Some of this information, or the screenshots in the blog post, is dated, and does not exactly reflect the current state of the art. They are included, because there isn't enough learning information as it is.

[Write a Widget in 8 Steps with Georgia Hutchings](https://livecode.com/write-a-widget-in-8-steps/)
* Beginner level
* Creating the file
* Dependencies (`use` clauses)
* Handlers for widget properties
* `OnSave()`, `OnLoad()`, `OnCreate()`, `OnPaint()`
* Creating and drawing the widget
* Custom handlers
* drawing curves, filling paths


[The Evolution of Dragons with Ian Macphail](https://livecode.com/the-evolution-of-dragons/)
* Fractal example
* `OnPaint()`
* Canvas `fill` and `stroke`


[Testing And Building LiveCode Builder With Tests with Peter Brett](https://livecode.com/testing-and-builder-livecode-builder-with-tests/)
* Discussion of unit testing using LiveCode Builder
* uses com.livecode.unittest
* uses `test`, which is an assertion (evaluates to true/false)
* A couple of examples


[Using Infinite LiveCode for Android to Create Native Controls and Wrap OS APIs with Ali Lloyd](https://livecode.com/using-infinite-livecode-for-android-to-create-native-controls-and-wrap-os-apis/)
* Android widget template
* Modifying for different controls
* Adding event listeners
* Background audio library
* Android Print Library


[LiveCode Widgets: Modifying the Line Chart with Monte Goulding](https://livecode.com/livecode-widgets-modifying-the-line-chart/)
* Adding a `showLines` property
* Adding `markerStyle` property


[LiveCode Widgets: More Line Chart Madness with Monte Goulding](https://livecode.com/livecode-widgets-more-line-chart-madness/)
* Implement SVG Icon Line Markers
* Implement markerScale


[Android audio recording library using Java FFI with Ali Lloyd](https://livecode.com/android-audio-recording-library-using-java-ffi/)
* Foreign handler
* Permissions in the manifest
* Building the library and using it