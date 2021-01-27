# Welcome to the Godot wiki!

## Clickeable Area2D

When left clicking in an Area2D, the message "Object has been clicked" will appear in the debug window. Create the following script to an Area2D node:
```
func _input_event(viewport, event, shape_idx):
  if (event is InputEventMouseButton and event.button_index == BUTTON_LEFT and event.pressed):
    print("Object has been clicked") #debugging      
```

Note that if we don't add `event.pressed`, the event will detect both the press and the release. If you only want to detect the first click, add `event.pressed`

## Input
The most common input types are:

- [Input](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fes%2Fstable%2Fclasses%2Fclass_input.html&sa=D&sntz=1&usg=AFQjCNF4wQoKx-9P6DFUw35--sDs8GG-Tw)
  - [is_action_just_pressed](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fes%2Fstable%2Fclasses%2Fclass_input.html%23class-input-method-is-action-just-pressed&sa=D&sntz=1&usg=AFQjCNFCVLkt9SOFb4_P33sMaj1ERn-g7g) *
  - [is_action_just_released](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fes%2Fstable%2Fclasses%2Fclass_input.html%23class-input-method-is-action-just-released&sa=D&sntz=1&usg=AFQjCNFIrRg4lg7VuAAQVzJDJ3l0fChE7w) *
  - [is_action_pressed](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fes%2Fstable%2Fclasses%2Fclass_input.html%23class-input-method-is-action-pressed&sa=D&sntz=1&usg=AFQjCNE9GzqPQaACvCMbSWxIQtNfWoajuA) *
  - [is_key_pressed](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fes%2Fstable%2Fclasses%2Fclass_input.html%23class-input-method-is-key-pressed&sa=D&sntz=1&usg=AFQjCNGVlKl9Z9XFni6o6WMFTRrmqTocSw)
  - [is_mouse_button_pressed](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fes%2Fstable%2Fclasses%2Fclass_input.html%23class-input-method-is-mouse-button-pressed&sa=D&sntz=1&usg=AFQjCNHZWPnv4-sGORMhWv5bvsWEf1zTvQ)
  - [get_mouse_button_mask](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fes%2Fstable%2Fclasses%2Fclass_input.html%23class-input-method-get-mouse-button-mask&sa=D&sntz=1&usg=AFQjCNHKft2svKvQSydyTANw1HSUv0pUkQ)
- [InputEvent](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fen%2Fstable%2Fclasses%2Fclass_inputevent.html&sa=D&sntz=1&usg=AFQjCNHOi__yKL5VnwYfR4MNdsK96pMWcA) (better used when a single event is needed, like showing the inventory, pausing the game, etc)
  - [is_action_pressed](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fen%2Fstable%2Fclasses%2Fclass_inputevent.html%23class-inputevent-method-is-action-pressed&sa=D&sntz=1&usg=AFQjCNGmr-lNH7UMbGSkqhctDHRtmjSlyg) *
  - [is_action_released](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fen%2Fstable%2Fclasses%2Fclass_inputevent.html%23class-inputevent-method-is-action-released&sa=D&sntz=1&usg=AFQjCNFB2TwzpOp4a3vLRX5HvCfZ5rGnMQ) *
  - [is_pressed](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fen%2Fstable%2Fclasses%2Fclass_inputevent.html%23class-inputevent-method-is-pressed&sa=D&sntz=1&usg=AFQjCNGJiGxCZJ-gwNg11mZ2Qrg7I7Stkw)

\* **is_action** is specified by a name (such as "ui_right") defined in the **Project**->**Project Settings**->**Input Map** panel of the Editor. As well as the default actions, we may redefine them and add more of our own.

Inputs and InputEvents run in the following event/processes:

- [_input](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fen%2Fstable%2Fclasses%2Fclass_node.html%23class-node-method-input&sa=D&sntz=1&usg=AFQjCNG2FPQ4a_spnCauxb5xgIpHCpg5BA): This is the first input method that gets called
- [_gui_input](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fes%2Fstable%2Fclasses%2Fclass_control.html%23class-control-method-gui-input&sa=D&sntz=1&usg=AFQjCNFY61HXI65iOq_9xdGZlKg3NAWt_Q): Second input method to be called. It can only be used by Control nodes
- [_unhandled_input](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fen%2Fstable%2Fclasses%2Fclass_node.html%23class-node-method-unhandled-input&sa=D&sntz=1&usg=AFQjCNGpyrElBmKu4wtTS_oLkg5u1bxYrA): Best input method to use for player controls. This way does not interfere with Control node input handlers.
- [_unhandled_key_input](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fen%2Fstable%2Fclasses%2Fclass_node.html%23class-node-method-unhandled-key-input&sa=D&sntz=1&usg=AFQjCNGxpRxivMA_7P__L0a7KMdjZ-GiaQ): The same as above, but mouse movements do not activate this function
- [_process](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fen%2Fstable%2Fclasses%2Fclass_node.html%23class-node-method-process&sa=D&sntz=1&usg=AFQjCNEdSl9ltb1FvQmndbnnnn4hoIlP5g)
-[ _physics_process](https://www.google.com/url?q=https%3A%2F%2Fdocs.godotengine.org%2Fen%2Fstable%2Fclasses%2Fclass_node.html%23class-node-method-physics-process&sa=D&sntz=1&usg=AFQjCNH4ShJ1xFEDZz6xtKW1r5_iYVAraw)

## func _input(event)

For `func _input(event)` to work, `set_process_input(true)` must be included in `func _ready()`. Example:

```
var clicked=false

func _draw():
  var r = Rect2(Vector2(), get_size())

  if (clicked):
    draw_rect(r, Color(1,0,0))
  else:
    draw_rect(r, Color(0,0,1))

func _ready():
  set_process_input(true)

func _input(event):
  if (event.is_action_pressed("mouse_left_button")):
    clicked=!clicked
    update()
```

In the above example, a square will  switch colors between blue and red when the left mouse button in clicked.

## Boolean switch
We can use a bool variable as a switch. Check the example above and see how bool variable 'clicked' is used.

## Position a node in the center of the screen
```
position = get_viewport_rect().size / 2
```

## Change window size
```
func _ready():
  OS.set_window_size(Vector2(1024, 780))
```

## Add a node to a Group
```
func _ready():
  add_to_group("players")
```

[http://docs.godotengine.org/en/latest/getting_started/step_by_step/scripting_continued.html#groups](http://docs.godotengine.org/en/latest/getting_started/step_by_step/scripting_continued.html#groups)