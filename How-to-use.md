# Building your player

This part of the wiki will cover how to create your player for IArena-2.  
You can either create a new player from scratch or edit it from the original IArena.

## New player

📆 Not done yet

## From the original IArena

In the original IArena game, your player should have at least 3 scripts (one for each kind of unit), and possibly more scripts for communication classes, state management, or anything else.  
IArena-2 use only one script per player, in which the first class including the unit type's name will be used for theses units. The first class with `control` in its name will be used for Control.  

So, to make your player work in IArena-2, you will have to structure it like this :
```cs
namespace IArena.YourNameHere {
    class ControlYourNameHere : ControlBase {
        // Your control code here
    }

    class DestructorYourNameHere : DestructorBase {
        // Your destructor code here
    }

    class InterceptorYourNameHere : InterceptorBase {
        // Your interceptor code here
    }

    // Here, add all the other classes you used
    class Message { ... }
    class State { ... }
}
```

📢 It is very important that your classes still extends their respective base (your Control class must extends ControlBase).  
⚠️ The `ArenaHelper` class is replaced by `ArenaManager`. If you used it in your code, for example to get the Hardcore status, you must update your code accordingly.

# Using the player editor

# Launching a game