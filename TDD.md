## Game Flowchart


### Possible Decision Tree for RPS System
![img](https://trello-attachments.s3.amazonaws.com/5d35ee46e4ebad56dad9ad4b/5d35ee6ba07cab28a7e87776/8537cc97d10d2a55c34d071651711817/Decision_Tree.png)
## [InputValue.cs](https://github.com/emanisgrand/Advanced2D-Platforming/blob/4857970cc88f0b3136d7405e7c098a24b6910267/Assets/Scripts/Input/InputManager.cs) from [Advanced 2D Platforming](https://github.com/emanisgrand/Advanced2D-Platforming) project. 
This code is a great example of creating a class within a class, as well as a boolean method using getters and setters.
This is yet another potential fix for implementing the _Combat System_
Example:

` public bool value{           // here we declare the boolean and call it value.`
        `get{                     // I believe this is how we start using switch conditions, we start with get`
            `var val = Input.GetAxis(axisName);   `

            `switch(condition){                       //and continue on to use switch. We delcared Condition up top, but could also be used here as the class itself`
                `case Condition.GreaterThan:          //We're saying 'GET' our CONDITION that we've called GREATERTHAN, consider it a CASE -  `
                `return val > offValue;               //and make it true when the input axis value is more than its off value.`
                `case Condition.LessThan:    `
                `return val < offValue;`
            `}`
            `return false;       // Something must be returned and since this is a bool, we return false;`
        `}`
    `}`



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

