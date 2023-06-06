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

//Create the object in the Start function so that it is only created once
pub fn Start() void {
    object = objectHandler.CreateObject();
}
```

# Learn More

- [Objects](https://github.com/RyanLambe/Zig2D/wiki/Objects)
- [Camera](https://github.com/RyanLambe/Zig2D/wiki/Camera)
- [Input](https://github.com/RyanLambe/Zig2D/wiki/Input)
- [Time](https://github.com/RyanLambe/Zig2D/wiki/Time)
- [Graphics](https://github.com/RyanLambe/Zig2D/wiki/Graphics)
- [Collisions](https://github.com/RyanLambe/Zig2D/wiki/Collisions)
- [Physics](https://github.com/RyanLambe/Zig2D/wiki/Physics)
