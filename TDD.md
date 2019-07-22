### Possible Decision Tree for RPS System
[img](img:url)

### Combat Manager v.0

`
        
           public class CombatManager : Monobehavior {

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
`

