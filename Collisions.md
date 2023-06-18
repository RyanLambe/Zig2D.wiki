# types.Collider
### Parameters:
- object
### Functions:
- SetRectCollision()
- SetCircleCollision()
- RemoveCollision()
- SetCollisionCallback()
- RemoveCollisionCallback()

## object
### **DO NOT MODIFY**
a Pointer to the object that this physics component is contained in.
- Type: *types.Object

## SetRectCollision()
Sets the collider to use AABB collision and is used to enable Physics (see Physics section)
- Parameters: types.Vec2(the scale of the collider), types.Vec2(the offset of the collider), bool(if physics should be enabled)
- Return Type: void

## SetCircleCollision()
Sets the collider to use circle collision and is used to enable Physics (see Physics section)
- Parameters: f32(the radius of the collider), types.Vec2(the offset of the collider), bool(if physics should be enabled)
- Return Type: void

## RemoveCollision()
Removes the collider.
- Parameters: None
- Return Type: void

## SetCollisionCallback()
Calls the input function whenever a collision occurs.  
The passed-in function should return void and accept an object pointer (the other object in the collision).
- Parameters: *const fn (other: *types.Object) void
- Return Type: void

## RemoveCollisionCallback()
Removes the collision callback.
- Parameters: None
- Return Type: void
