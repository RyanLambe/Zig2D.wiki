# Types
The file "types.zig" contains all the types to be used.
### Types:
- Colour
- Vec2
- ColliderScale (See Colliders section)
- Object (See Objects section)
- Transform (See Objects section)
- Graphic (See Graphics section)
- Collider (See Colliders section)
- Physics (See Physics section)

# Colour
All of the parameters are of type f32 and represent the amount of red, green, blue, or alpha to be displayed on a scale from 0 to 1.
### Parameters:
- r
- g
- b
- a
### Functions:
- None

# Vec2
The parameters x and y represent the vector [x, y] and are both of type f32.
### Parameters:
- x
- y
### Functions:
- Length()
- Normalize()
- Dot()
- Add(), AddX(), AddXY()
- Sub(), SubX(), SubXY()
- Mul(), MulX(), MulXY()
- Div(), DivX(), DivXY()

## Length()
Gets the length between (0, 0) and the input vector.
- Parameters: Vec2
- Return Type: f32

## Normalize()
Returns a normalized version of the input vector.
- Parameters: Vec2
- Return Type: Vec2

## Dot()
Returns the dot product of the input vectors
- Parameters: Vec2, Vec2
- Return Type: f32

## Add, Sub, Mul, Div
Will add(Add), subtract(Sub), multiply(Mul), or divide(Div) based on the first three letters of the function.
- Parameters:
> - No Ending: Vec2, Vec2
> - X: Vec2, f32
> - XY: Vec2, f32, f32
- Return Type: Vec2