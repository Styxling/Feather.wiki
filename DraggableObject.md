This module enables dragging for GUI elements using both mouse and touch inputs. It provides a simple way to add draggable functionality to any GuiObject.

## Overview

- **Draggable Functionality:**  
  Allows any GuiObject to be dragged by the user.

- **Event Callbacks:**  
  Optional events that can be set:
  - `DragStarted`: Called when dragging begins.
  - `Dragged`: Called continuously as the object is dragged, providing the updated position.
  - `DragEnded`: Called when dragging stops.

 **Usage:**  
  1. Create a draggable object:
     ```lua
     local DraggableObject = require(Directory("_replicated", "DraggableGUI"))
     local myDraggable = DraggableObject.new(myGuiObject)
     ```
  2. Enable dragging:
     ```lua
     myDraggable:Enable()
     ```
  3. Optionally, set up your callback functions:
     ```lua
     myDraggable.DragStarted = function()
         print("Drag started")
     end

     myDraggable.Dragged = function(newPosition)
         print("Dragging at position:", newPosition)
     end

     myDraggable.DragEnded = function()
         print("Drag ended")
     end
     ```
  4. To disable dragging, call:
     ```lua
     myDraggable:Disable()
     ```

## Additional Information

For more detailed instructions, visit the original documentation on the [Roblox DevForum](https://devforum.roblox.com/t/simple-module-for-creating-draggable-gui-elements/230678).

**Credit:** Original implementation by Spynaz.
