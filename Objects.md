# Object Handling

Objects are what make up the world; they can be assigned sprites and positions.

### Example Object:
```
// Import types.zig to have access to the Object type
const types = @import("../Engine/types.zig");

// Import objectHandler.zig as it is used to create the objects
const objectHandler = @import("../Engine/objectHandler.zig");

// Create a variable for the Object so that it can be accessed after being created
var object: *types.Object = undefined;

//Create the object in the Start function so that it is only created once
pub fn Start() void {
    object = objectHandler.CreateObject();
}
```

# types.Object
### Parameters:
- id
- transform (see Below)
- graphic (see Graphics section)
- collider (see Collisions section)
- physics (see Physics section)
### Functions:
- None

## id
### **DO NOT MODIFY**
A unique identifier of the object.
- Type: u32

# types.Transform
### Parameters:
- pos
- rot
- scale
- layer
### Functions:
- up()
- right()

## pos
The position of the object.
- Type: types.Vec2

## rot
The rotation of the object in degrees, clockwise.
- Type: f32

## scale
The width and height of the object.
- Type: types.Vec2

## layer
The layer that the object will be drawn on. The smaller the number, the closer to the screen.
- Type: i8

## up()
Gets the unit vector of the Object pointing in the up direction.
- Parameters: None
- Return Type: types.Vec2

## up()
Gets the unit vector of the Object pointing in the right direction.
- Parameters: None
- Return Type: types.Vec2

# ObjectHandler
### Parameters:
- None
### Functions:
- CreateObject()
- DeleteObject()

## CreateObject()
Creates an Object and returns a pointer to it.
**Make sure to save the pointer**
- Parameters: None
- Return Type: *types.Object

## DeleteObject()
Takes the pointer to an object and deletes it from the world.
**Make sure to discard the pointer after deletion**
- Parameters: *types.Object
- Return Type: void