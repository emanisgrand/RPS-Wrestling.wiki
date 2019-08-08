## Game Flowchart

### Win / Lose coniditons
- Win takes 1 health away from opponent
- Lose takes 1 health away from you
- Draw does nothing.
- If anyone's health is lower than 0, they lose

#### Win/Lose screen
When you lose:
- Controls are removed
- A new screen appears that asks if you want a rematch
    - Yes: The match starts again and health is reset
    - No: End of game screen / Title screen


To enact this:
At the moment, and in order to reach the milestone, it will be handled by individual scripts on both the player and the opponent. 

However, this would be better handled by having one script that holds health each player can call. 
I believe this is the way Entity Component Systems work, but I have little practice with this. 

### Abstract Behavior
the Abstract Behavior class is a system that can hold several components within a method, and as long as new classes inherit from Abstract Behavior, many of the classes therein can be used more proteanly in other classes.
I use Abstract Behavior in the Advanced 2D platformer in this way to give most of the player's abilities one class from which to draw all the necessary methods and their signatures. Refer to it for more clarity on this. 

### ECS References
- [Brackeys ECS Tutorial](https://www.youtube.com/watch?v=_U9wRgQyy6s) 
- [Medium article on ECS](https://medium.com/improbable-engineering/ask-the-unity-expert-what-is-the-ecs-37616ae375ef)
- [Unity Official ECS Tutorial video](https://www.youtube.com/playlist?list=PLX2vGYjWbI0S4yHZwjDI1boIrYStpBCdN)
- [Unity ECS + C# Job System example](https://github.com/keijiro/Voxelman)
- [SpatialOS GDK](https://github.com/spatialos/gdk-for-unity) as mentioned in the [Medium article](https://medium.com/improbable-engineering/ask-the-unity-expert-what-is-the-ecs-37616ae375ef)



### A bool system 
The following code is a great example of creating a class within a class, as well as a boolean method using getters and setters.
This is yet another potential fix for implementing the _Combat System_

Example from [InputValue.cs](https://github.com/emanisgrand/Advanced2D-Platforming/blob/4857970cc88f0b3136d7405e7c098a24b6910267/Assets/Scripts/Input/InputManager.cs) in 

### Possible Decision Tree for RPS System
![img](https://trello-attachments.s3.amazonaws.com/5d35ee46e4ebad56dad9ad4b/5d35ee6ba07cab28a7e87776/8537cc97d10d2a55c34d071651711817/Decision_Tree.png)