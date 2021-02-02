### Area2D
`Area2D` nodes provide **detection** and **influence**. They can detect when objects overlap and can emit signals when bodies enter or exit. An `Area2D` can also be used to override physics properties, such as gravity or damping, in a defined area.

### KinematicBody2D
A body that provides collision detection, but no physics. All movement and collision response must be implemented in code.

This node is for what is sometimes called “arcade physics” (hence the little Space Invaders icon). It is not affected by physics (gravity, etc.) but will collide with other bodies. This is good for player controlled bodies that need collision - for example, a platform character that doesn’t fall through the ground.

### RigidBody2D
This is the node that implements simulated 2D physics. You do not control a `RigidBody2D` directly, but instead you apply forces to it (gravity, impulses, etc.) and the physics engine calculates the resulting movement. [More Info](https://docs.godotengine.org/en/stable/tutorials/physics/rigid_body.html#doc-rigid-body)

### StaticBody2D
A static body is one that is not moved by the physics engine. It participates in collision detection, but does not move in response to the collision. They are most often used for objects that are part of the environment or that do not need to have any dynamic behavior.

## parents vs owners
- A node's **parent** is a node that is one level up the node's hierarchy.
- A node's **owner** is one that the node will be saved along with. Eg: If you make a node from script in the editor, it will have a default owner of null. Therefore it won't be saved with the currently edited scene.

## Drawing order
- The standard way to ensuring that a node is correctly drawn 'in front' or 'behind' others is to manipulate the order of the nodes in the scene panel. Perhaps counterintuitively, the topmost nodes in the scene panel are drawn on behind lower ones in the viewport. 
- 2D nodes also have a property for controlling their drawing order called [z_index](https://docs.godotengine.org/en/stable/classes/class_node2d.html#class-node2d-property-z-index).
- You can also use [CanvasLayers](https://docs.godotengine.org/en/stable/tutorials/2d/canvas_layers.html) to control the drawing order of nodes. They are specially useful to draw parallax backgrounds, UIs and transitions.