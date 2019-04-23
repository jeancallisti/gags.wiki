# Welcome screen

* **AGS welcomes you with a list of previsouly-edited games.** An unknown game can be opened by clciking on "Open previously-created game"; This adds the game to the list but instantly opens it.
* **Godot welcomes you with a list of previously-edited projects.** If you need to open a project that you never opened before, you need to click on "import". The project is now in the list. _Then _you still need to click on Open to actually open it.

# AGS single game tree versus Godot's double tree

Godot works with a double tree structure:
1. On disk : the resources panel (**file system panel**)
1. In memory : the viewport tree (i.e. the **scene tree** in most cases)

**When double-clicking on a file in the resources/filesystem panel** , Godot tries to **open** it for _editing_, as a default editor:
* If it's a text or code file, then Godot acts as a text editor. 
* If it's an image file, then Godot opens it as an image viewer.
* If it's a scene file (.tscn), then Godot loads the scene into the "scene tree" panel.
Each time it opens a new tab and the view switches to either "2D -View", or "script" or an relevant view.

In AGS there is no direct equivalent action, because:
* A game (scene) can only be loaded at editor startup
* A sprite can only be imported into the game (you browse the file system only once, to import the sprite)
* A script file can only be edited as part of the game. It can also be edited with an external editor, though. This is the closest situation to Godot allowing you to view and edit game resources outside of the scene tree.

**The AGS action of "importing" a resource into the game is replaced with the action of adding a node to the scene,** and _then _binding this node with a physical file. For example, a Sprite2D node is bound to the image file through the cirresponding path property in the node properties panel.

Global variables

