# Welcome to the Godot wiki!

## Clickeable Area2D

When left clicking in an Area2D, the message "Object has been clicked" will appear in the debug window. Create the following script to an Area2D node:
```
func _input_event(viewport, event, shape_idx):
  if (event is InputEventMouseButton and event.button_index == BUTTON_LEFT and event.pressed):
    print("Object has been clicked") #debugging      
```

Note that if we don't add `event.pressed`, the event will detect both the press and the release. If you only want to detect the first click, add `event.pressed`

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