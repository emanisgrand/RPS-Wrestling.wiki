## Game Flowchart


### Possible Decision Tree for RPS System
![img](https://trello-attachments.s3.amazonaws.com/5d35ee46e4ebad56dad9ad4b/5d35ee6ba07cab28a7e87776/8537cc97d10d2a55c34d071651711817/Decision_Tree.png)
## [InputValue.cs](https://github.com/emanisgrand/Advanced2D-Platforming/blob/4857970cc88f0b3136d7405e7c098a24b6910267/Assets/Scripts/Input/InputManager.cs) from [Advanced 2D Platforming](https://github.com/emanisgrand/Advanced2D-Platforming) project. 
This code is a great example of creating a class within a class, as well as a boolean method using getters and setters.
This is yet another potential fix for implementing the _Combat System_

### Combat Manager v.0

```           public class CombatManager : Monobehavior {

             public enum CombatState {
                Neutral, Grapple, Choice, Win, Lose
            }

             private CombatState combatState = CombatState.Neutral;

              void Update() {
                switch (combatState) {
             
                  case: combatState.Neutral:
                  RegularControls(); 
                  break;

                  case: combatState.Grapple:
                  RockPaperScissors();
                  break;

                  case: combatState.Win:
                  ExecuteToss();
                  break;      

                  case: combatState.Lose:
                  YouAreTossed();
                  break;  
       
                  case: combatState.Choice:
                  MakeAChoice();
                  break;  

         } 
          //There may need to be some kind of disengagement from the switch conditions.
       }
    }

