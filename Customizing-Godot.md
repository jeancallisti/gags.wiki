We want to **simplify Godot's interface** as much as possible in order to display only the relevant options to the user who wants to : 1) make an adventure game and 2) use his knowledge of the AGS concepts.
These concepts (character, room, object, hotspot, region) have proven their relevance over the last 15 years, that's why we want our customized Godot to make use of them.

**These are the basic questions that we want to address:**

* a. Hide some arbitrary buttons in the Godot UI
* b. Hide some menu entries in the Godot top-screen menus
* c. switch from 2d view to scene view and vice versa through code
* d. Detect the opening of a file from the "File system" panel, and run a custom action in response (or block the opening of the file in Godot altogether)
* e. Hide some nodes in the Scene hierarchy. Only in the editor (for readability), not in the actual game!

**Solutions:**

_As of Godot 3.1:_

Install the "**Editor debugger**" (from the Godot assets library) to manipulate the Editor scene tree. Then:

* a. find the node in the scene tree, hide it
* b. find the node in the scene tree, hide it
* c. find the button in the scene tree, emit its pressed signal
* d. see editorplugin, editorinterface, and editorfilesystem, chech their signals and how you get from one to the other
* e. This is discussed separately in ["Hiding editor nodes"](Hiding-Nodes)

_As of Godot 3.2:_

* a, b and c could be simplified by disabling some features using the new native options : See https://godotengine.org/article/godot-32-will-allow-disabling-editor-features

