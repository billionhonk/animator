# CS61A Fall 2026: Animator
This project is about building an animator application for the CS 61A course. Students implement the core functionality of evaluator.gleam themselves without assistance from a coding agent.

## Project Structure
The main source files include:
- `src/app.gleam` - Main application entry point
- `src/evaluator.gleam` - Core evaluator logic (students implement this)

## Extension: Nodes
This extension adds a new feature to Animator: nodes. A node is a small 
dot that is selected from a menu and placed on the canvas. When a line 
from the drawing intersects the node, it "activates", executing its own
drawing controlled by shape_slider and speed_slider. It will remain 
"activated" until it is no longer in contact with a drawing, after which 
it will "deactivate" and reverse its drawing in time with speed_slider. 
Node drawings can activate each other, meaning they can also stay mutually 
activated, even after the main animation rewinds.

Nodes are tracked in a menu in the code editor. Their position and radius 
can be modified, as well as their drawing code. They can be placed,
dragged, and deleted. Hovering the node in the menu or canvas highlights
the other for easy identification. Each drawing has its own nodes list.

The new drawing is a flower field inspired by these nodes. A bee flies 
through the field of seeds and pollinates them, causing them to bloom. 
When the bee's path recedes, some flowers remain in bloom. Changing 
shape_slider modifies the path's aggressiveness and flowers' petal count.

Other quality-of-life changes: new drawings can be created and deleted, 
while drawing presets can be reset to their factory state.