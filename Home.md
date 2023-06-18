# Your First Zig2D Game

In the src folder, you will find "main.zig" and 2 more folders, "Engine" and "Game" you will write your game in the "Game" folder using the tool provided by the "Engine" folder.

The Game folder starts you off with the file "gameMain.zig"; this is where you will create all the functionality of the project.

### gameMain.zig:
```
pub fn Start() void {
    // This function will be executed immediately after the window has been setup
}

pub fn Update() void {
    // This function will be executed once every frame
}

pub fn Stop() void {
    // This function will be executed after the game has ended
}

```

# Objects

Objects are what make up the scene; they can be assigned sprites and positions.

### Example Object:
```
// Import types.zig to have access to the Object type
const types = @import("../Engine/types.zig");

// Import objectHandler.zig as it is used to create the objects
const objectHandler = @import("../Engine/objectHandler.zig");

// Create a variable for the Object so that it can be accessed after being created
var object: *types.Object = undefined;

// Create the object in the Start function so that it is only created once
pub fn Start() void {
    object = objectHandler.CreateObject();
}
```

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

# Learn More

- [Types](https://github.com/RyanLambe/Zig2D/wiki/Types)
- [Objects](https://github.com/RyanLambe/Zig2D/wiki/Objects)
- [Camera](https://github.com/RyanLambe/Zig2D/wiki/Camera)
- [Input](https://github.com/RyanLambe/Zig2D/wiki/Input)
- [Time](https://github.com/RyanLambe/Zig2D/wiki/Time)
- [Graphics](https://github.com/RyanLambe/Zig2D/wiki/Graphics)
- [Collisions](https://github.com/RyanLambe/Zig2D/wiki/Collisions)
- [Physics](https://github.com/RyanLambe/Zig2D/wiki/Physics)
