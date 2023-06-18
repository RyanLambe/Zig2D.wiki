# Importing Images
To use images, you will first need to embed the file into the project.

### Example Image:
```
// Embed the image
const exampleImage = @embedFile("assets/exampleImage.png");

// Set the graphic of the object to use the image
pub fn Start() void {
    // To use an image you must provide a pointer to the beginning and the length of the file
    object.graphic.LoadStaticTexture(&exampleImage[0], exampleImage.len);
}
```

# Animated Graphics
To create animated graphics, you need to embed and set each of the frames of the animation.

### Example Animation:
```
// Embed the frames of the animation
const frame1 = @embedFile("assets/frame1.png");
const frame2 = @embedFile("assets/frame2.png");
const frame3 = @embedFile("assets/frame3.png");

// Set the graphic of the object to use the image
pub fn Start() void {
    
    // First the number of frames in the animation must be set
    object.graphic.SetAnimationLength(3);
    
    // Second the frames need to be set
    object.graphic.LoadAnimationFrame(0, &frame1[0], frame1.len);
    object.graphic.LoadAnimationFrame(1, &frame2[0], frame2.len);
    object.graphic.LoadAnimationFrame(2, &frame3[0], frame3.len);

    // Then the frame rate of the animation must be set
    object.graphic.SetFPS(10);

    // Finally the animation can be played
    object.graphic.PlayAnimation();
}
```

# types.Graphic
### Parameters:
- colour
- fps
- playing

### Functions:
- LoadStaticTexture()
- SetAnimationLength()
- LoadAnimationFrame()
- PlayAnimation()
- PauseAnimation()
- SetFPS()

## colour
The colour of the graphic.
- Type: types.Colour

## fps
### **DO NOT MODIFY**
Can be used to check the fps of the animation
- Type: i32

## playing
### **DO NOT MODIFY**
Can be used to check if the animation is playing.
- Type: bool

## LoadStaticTexture()
Sets the Graphic to a static texture. It must be a .png file.
- Parameters: *const u8 (pointer to the start of the file), c_ulonglong (the length of the file)
- Return Type: void

## SetAnimationLength()
Sets the length of the animation.  
You must set the length before any frames.
- Parameters: usize
- Return Type: void

## LoadAnimationFrame()
Sets one frame of the animation.  
You must set the length before any frames.
- Parameters: usize(the index of the frame), *const u8 (pointer to the start of the file), c_ulonglong (the length of the file)
- Return Type: void

## PlayAnimation()
Plays the animation that has been set.
- Parameters: None
- Return Type: void

## PauseAnimation()
Pauses the animation that is playing.
- Parameters: None
- Return Type: void

## SetFPS()
Sets the frame rate for the set animation to be played at.
- Parameters: i32
- Return Type: void