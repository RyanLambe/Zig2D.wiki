# Input

### Parameters:
- For each key on the keyboard, there is a constant value that represents it, denoted as "Key_<KeyNameHere>"
- For each mouse button, there is a constant value that represents it, denoted as "Mouse_Button_<KeyNameHere>"

### Functions:
- GetKey()
- GetMouseButton()
- GetRawMousePos()
- GetMousePos()
- DeltaMousePos()
- lockCursor()
- hideCursor()

## GetKey()
Checks if the input key is being pressed.
- Parameters: c_int (use one of the key constant parameters)
- Return Type: bool

## GetMouseButton()
Checks if the input mouse button is being pressed.
- Parameters: c_int (use one of the mouse button constant parameters)
- Return Type: bool

## GetRawMousePos()
Returns the position of the mouse from the top left corner of the window.
The value will range from (0, 0) at the top left to the windows resolution at the bottom right corner.
- Parameters: None
- Return Type: types.Vec2

## GetMousePos()
Returns the position of the mouse in world space, with the origin in the center of the window.
- Parameters: None
- Return Type: types.Vec2

## DeltaMousePos()
Returns the position of the mouse in world space, with the origin as the position of the mouse on the previous frame.
- Parameters: None
- Return Type: types.Vec2

## lockCursor()
Sets the locked state of the cursor to the input value; therefore, if true, the cursor will be locked.
- Parameters: bool
- Return Type: void

## hideCursor()
Sets the hidden state of the cursor to the input value; therefore, if true, the cursor will be hidden.
- Parameters: bool
- Return Type: void