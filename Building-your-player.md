This part of the wiki will cover how to create your player for IArena-2.  
You can either create a new player from scratch or edit it from the original IArena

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

## New player

### General

- Your player is programmed in the same way a standard Unity script is programmed, which means :
    - It must be in C#
    - Use fonctionnalities available in C# 4 (for the standalone version)
    - You can (and must) declare multiple classes in a single script
- You must have at least 3 classes :
    - One for your Control, which must extends ControlBase
    - One for your Interceptor, which must extends InterceptorBase
    - One for your Destructor, which must extends DestructorBase
- You can add optionnal classes for communication or state management purposes

### Create your classes

For the next parts, we will presents method and attributs made available by classes that some of your own classes will extends, following this graph :  
![Heritage](https://github.com/NeoOniX/IArena-2/blob/main/Docs/img/wiki/player_creation/heritage.png)

#### Entity

| Method / Attribute | Parameters | Returns | Description |
| :---: | :--- | :---: | :--- |
| Kind || EntityKind | The entity kind (Control = EntityKind.Control, etc) |
| Life || float | How much HP does the unit have left |
| ReactivityTime || float | Time between unit actions |
| ViewRadius || float | Unit view distance |
| ViewAngle || float | Unit view angle |
| Team || int | Unit team number |
| IsAlive || bool | Checks if unit is alive |
| GetTargets || List\<TargetInformations\> | List of other units in view |
| GetClosestTarget || TargetInformations | Closest target in view |
| CanView | - position : Vector3 | bool | Check if the position is in view |
| OnHit | - direction : Vector3 | void | **To redefine :** called when you get hit and gives you the direction the shot came from |
| OnInformationsReceived | - data : string | void | **To redefine :** called when an other unit sends you informations |

#### AIStateAgent

| Method / Attribute | Parameters | Returns | Description |
| :---: | :--- | :---: | :--- |
| State || string | Get or set the state of your unit |
| OnExitState | - state : string | void | **To redefine :** called when the State value has changed, with the older value of State |
| OnEnterState | - state : string | void | **To redefine :** called when the State value has changed, with the new value of State |
| OnStateUpdate || void | **To redefine :** called in loop (with a rythme of ReactivityTime) to manage your actions using the State value |

#### Agent

| Method / Attribute | Parameters | Returns | Description |
| :---: | :--- | :---: | :--- |
| Control || ControlBase | Your Control unit |
| DamageOutput || float | The amount of damage you deal |
| GoTo | - position : Vector3 | bool | Send the instruction to go to `position` and returns `true` if a path to the `position` exists |
| GoTowards | - direction : Vector3<br> - distance : float | bool | Send the instruction to move a specified `distance` in the desired `direction`, returns `true` if a path to the destination exists |
| GetRandomPositionOnNavMesh | - origin : Vector3<br> - distance : float | Vector3 | Returns a point of the NavMesh, with a specified `distance` from the `origin` |
| Shoot | - direction : Vector3 | bool | Send the instruction to shoot in a particular `direction`, returns `true` is the shot is possible |
| InitializeAgent || void | **To redefine :** called when the Agent is made available |

#### ControlBase

| Method / Attribute | Parameters | Returns | Description |
| :---: | :--- | :---: | :--- |
| Agents || List\<Agent\> | List of all Agents in your team |
| GetAgentsOfType<T> (T : Agent) || List\<T\> | List of all Agents in your team of Type T (T must extends Agent) |

### TargetInformations

In `IArena-2`, your unit can only see enemies through the `TargetInformations` class.
Here is a table of available informations :
| Attribute | Returns | Description |
| :---: | :---: | :--- |
| kind | EntityKind | The kind of the target |
| team | int | The team of the target |
| life | float | The life of the target |
| position | Vector3 | The position of the target |