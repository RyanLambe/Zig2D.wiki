# Physics
### Parameters:
- gravity
### Functions:
- None

## gravity
The force of gravity to be applied to all non-static physical objects.
- Type: types.Vec2

# types.Physics
### Parameters:
- object
- static
- mass
- elasticity
- velocity
- acceleration
### Functions:
- None

## object
### **DO NOT MODIFY**
a Pointer to the object that this physics component is contained in.
- Type: *types.Object

## static
If true, forces won't apply to the object.
- Type: bool

## mass
The mass of the object.
- Type: f32

## elasticity
The amount of force that will be transferred between objects during a collision.
- Type: f32

## velocity
The velocity of the object.
- Type: types.Vec2

## acceleration
the acceleration of the object.
- Type: types.Vec2