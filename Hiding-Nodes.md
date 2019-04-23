For readbility, we might want to hide or lock some scene nodes in the Editor (but we still want them to exist and run normally in the game at runtime). 

This would be useful for components that we know will be here in every room without letting the user completely edit them (imagine the room's background: you only want the user to change the image but not mess with the node itself).

_As of Godot 3.1:_

Install the "**Editor debugger**" from the Godot assets library. Then manipulate the Editor scene tree as needed.

_As of Godot 3.2:_

Some new native options might help : See https://godotengine.org/article/godot-32-will-allow-disabling-editor-features
