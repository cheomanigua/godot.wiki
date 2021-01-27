Signals are Godot's version of the observer pattern. They allow a node to send out a message that other nodes can listen for and respond to. For example, rather than continuously checking a button to see if it's being pressed, the button can emit a signal when it's pressed.

There are to types of signals in Godot:

1. **Built-in**. These signals comes with Godot and you don't need to create them. They emit the signal by default and you can connect to them in two ways:
    - From the editor: *Scene/Node* -> *Node/Signal* -> *<signal\>* -> *Connect*
    - From code: `<source_node>.connect(<signal_name>, <target_node>, <target_function_name>)`

    Example of connecting to the body_entered signal from a Kinematic Body scene node called Zone:
    ```
    connect("body_entered",self,"_on_Zone_body_entered")
    ```

    If you are connecting from a different scene:
    ```
    get_parent().get_node("Zone").connect("body_entered",self,"_on_Zone_body_entered")
    get_tree().get_root().get_node("Zone", true, false).connect("body_entered",self,"_on_Zone_body_entered")
    ```
    You can use either `get_node()` or `find_node()`

2. **Custom**. You can create your own signals. They need the following:
    - Name: `signal my_signal`
    - Emitter: `emit_signal("my_signal")`

    Example:
    ```
    signal my_signal

    func _ready():
    emit_signal("my_signal")
    ```
    You can connect to your custom signal as you will do with a built in signal:
    ```
    connect.("my_signal",self,"_on_my_signal_function")
    ```

### Passing arguments
```
signal my_signal
emit_signal("my_signal", arg1)
connect("my_signal",self,"_on_my_signal")
func _on_my_signal(arg1):
```

### Connecting from a different scene
1. Preferred:
```
onready var my_script = load("res://scripts/my_script.gd").new()

func _ready():
    add_child(my_script)
    my_script.connect("my_signal",self,"_on_my_signal_function")
```

2. Less preferred:
```
get_parent().get_node("Zone").connect("body_entered",self,"_on_Zone_body_entered")
```
or
```
get_tree().get_root().get_find("Zone", true, false).connect("body_entered",self,"_on_Zone_body_entered")
```
You can use either `get_node()` or `find_node()`. Note that `get_node()` doesn't need the three arguments that get_find needs.


### Example of a connected function:
```
func _on_Zone_body_entered():
    if body.is_in_group("players"):
        print("Hello World")
```
You can also use either of these:
```
if body.get_name() == "Player":
if body.has_method("player_spotted"):
```
References:

- [https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html)
- [https://docs.godotengine.org/en/stable/tutorials/misc/instancing_with_signals.html](https://docs.godotengine.org/en/stable/tutorials/misc/instancing_with_signals.html)
- [https://godot-es-docs.readthedocs.io/en/latest/getting_started/step_by_step/signals.html](https://godot-es-docs.readthedocs.io/en/latest/getting_started/step_by_step/signals.html)
- [https://gdscript.com/signals-godot](https://gdscript.com/signals-godot)
- [https://www.gdquest.com/docs/guidelines/best-practices/godot-gdscript/event-bus/](https://www.gdquest.com/docs/guidelines/best-practices/godot-gdscript/event-bus/)


## Signals tutorial

This example creates a **Zone** that can be traversed by **Player** and **Objeto**. When this happens, **Panel** logs each trespass in two counters, one for **Player** and one for **Objeto**.

**Zone** creates the Godot's built-in signal `body_entered` via code, instead of creating it in the editor. **Zone** listen to its own `body_entered` signal with the function `_on_Zone_body_entered` that alerts when an object enters in the zone.

**Player** can move using the WASD keys. **Player** also listen to **Zone**'s `body_entered` signal and creates his own reaction function `player_spotted` to alert of their own intrusion in the zone.

**Objeto** can move by point and click with the mouse. **Objeto** is not interested in listening to the **Zone**'s `body_entered` signal, so it is not aware that is being monitored when entering in the zone.

**Panel** listen to **Zone**'s `body_entered` signal and updates the trespass counter accordingly by using the function `increase_counter`.

### Zone.gd

```
extends Area2D

func _ready():
    # We create the built-in signal body_entered via code instead of using the editor
    connect("body_entered",self,"_on_Zone_body_entered")

func _on_Zone_body_entered(body):
    if body.is_in_group("players"):
	print("Zone's message: Player entered the ZONE")
    else:
	print("Zone's message: Unknown object entered the ZONE")
```

### Player.gd

```
extends KinematicBody2D

export (int) var speed = 200
var velocity = Vector2()

func _ready():
    add_to_group("players")
    get_parent().get_node("Zone").connect("body_entered",self,"player_spotted")

func player_spotted(body):
    if body.is_in_group("players"):
	print("Player's message: The Zone knows that I entered the ZONE")

func get_input():
    velocity = Vector2()

    if Input.is_action_pressed('right'):
	velocity.x += 1
    if Input.is_action_pressed('left'):
	velocity.x -= 1
    if Input.is_action_pressed('down'):
	velocity.y += 1
    if Input.is_action_pressed('up'):
	velocity.y -= 1

    velocity = velocity.normalized() * speed

func _physics_process(_delta):
    get_input()
    velocity = move_and_slide(velocity)
```

### Objeto.gd

```
extends KinematicBody2D

var target = Vector2()
const FOLLOW_SPEED = 4.0

func _input(event):
    if event.is_action_pressed('click'):
	target = get_global_mouse_position()

func _physics_process(delta):
    self.position = self.position.linear_interpolate(target, delta * FOLLOW_SPEED)
```

### Panel.gd

```
extends Control

var pcount = 0
var ocount = 0

func _ready():
    get_parent().get_node("Zone").connect("body_entered",self,"increase_counter")
    get_node("LPlayer").text = str(pcount)
    get_node("LOther").text = str(ocount)
	
func increase_counter(body):
    if body.is_in_group("players"):
	pcount += 1
	get_node("LPlayer").text = str(pcount)
    else:
	ocount += 1
 	get_node("LOther").text = str(ocount)
```