# Welcome screen

* **AGS welcomes you with a list of previsouly-edited games.** An unknown game can be opened by clciking on "Open previously-created game"; This adds the game to the list but instantly opens it.
* **Godot welcomes you with a list of previously-edited projects.** If you need to open a project that you never opened before, you need to click on "import". The project is now in the list. _Then_ you still need to click on Open to actually open it.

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

# Global variables

Godot forbids global variables by design (because it works like a pure OOP language), but... it allows to instantiate as many Singleton objects as wanted. In other words, you may create your own MyGlobalVariables class and put all your global variables into it ;)
You just need to tell Godot to instantiate that class when the game runs. To do so, add it into Godot's "Autoload" dialog box (see Godot help). It will appear as a _new node_ in your game, even _before _the scene nodes.

# What happens in other rooms

This design choice has not been made yet. In AGS, rooms don't really have an existence when the user is not in them. You can move characters in and out of "inactive" rooms but you may not manipulate their state or run their scripts.
In Godot it is very well possible, by instantiating as many rooms as wanted at the same time, and letting them run simultaneously while displaying only one at a time on screen.
