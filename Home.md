# App06: Zuul Game Console Application


## Evidence of work: https://github.com/kianroz122/IJ-App06/blob/main/Images%20and%20walkthrough/Evidence%20of%20Work.odt


## Description (10 Marks)

App06: Blacked Out
Blacked out is based on the original Zuul game. Blacked out begins in a town square with 4 pubs available to go into, one in each direction - N,S,E,W. In total their are 16 pubs for the player to navigate their way through. Each pub has either a drink to consume or food to eat. The player begins with a sober rating of 100/100, as they consume the beers this sober rating decreases by a random amount for each drink, as they consume food the sober rating increases by a set amount. The aim of the game is to navigate their way through each pub and get home before reaching 0/100.
   
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms for individual programmers,  12 rooms for a team of two and 16 rooms for a team of 3.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.

Our game will consist of 16 rooms based on the classic Calossal Cave Adventure and the objective is to get home before your sober meter hits 0/100. Some of the rooms have items that must be used in order to progress.
### Item List
1. Nuts
2. Kebab
3. Chicken
4. Camden Hells
5. Hophouse
6. Newcastle
7. Redstripe
8. Strongbow
9. Tequila
10. Vodka

## Software Design

### UML Use Case Diagram (20 Marks for 10 use cases)
Can be found on this link -->

https://github.com/kianroz122/IJ-App06/blob/main/Images%20and%20walkthrough/Case%20Diagram.png


### UML Class Diagram (20 marks for 10 classes)
Can be found on this link -->

https://github.com/kianroz122/IJ-App06/tree/main/Images%20and%20walkthrough

## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*

Alex:

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | North from square | Go North | Enter Butlers | Entered Butlers | N/A|    
| 02 | East from square | Go East | Enter Revolutions | Entered Revolutions | N/A|    
| 03 | South  from square  | Go South | Enter Antelope | Entered Antelope | N/A |  
| 04 | West from square   | Go West | Enter Queenshead | Entered Queenshead | N/A|    
| 05 | East from Revolutions | Go East | Wont allow | There is no Door! | N/A|    
| 06 | Pickup Redstripe (Revolutions) | Pickup redstripe | Redstripe picked up | Pickedup Redstripe | N/A|    
| 07 | Eat Redstripe (Revolutions)  | Eat Redstripe | Wont allow | Sober rating <57 | Needs fixing|    
| 08 | Drink Redstripe (Revolutions) | Drink redstripe | Sober rating decreases | Sober Rating <46 | N/A|    
| 09 | Pickup Kebab (Queenshead) | Pickup Kebab | Kebab added to Inventory | Kebab picked up | N/A|   
| 10 | Eat Kebab (Queenshead) | Eat Kebab | Sober rating increases | Sober rating <54 | N/A|    

Kian:


| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 |Get to the end of the game and exit | "Go South" from vineyard | Game should show sober metre and say how good or bad it is |Prints out the score and ends the game  |When talking about the score could give more variety and say if you did well or not |    
| 02 | Pickup food item | "Pickup pizza" |Should pickup and be able to eat it |  picks up and tells the player the item that has been picked up | |    
| 03 | Drink food  | Drink kebab | Should have an error | Sober rating = 57 | |  
| 04 | Drink more than limit   | Drink vodka| Should end the game |Sober limit =  -11  | game ends once you move room|    
| 05 | Wrong direction | Go north | wont let them and will print an error | "There's no Door" | |    
| 06 | Drop then drink | Drop then Drink vodka | Won't allow | Lowers the sober rate | |    
| 07 | Drop then eat  | Drop then eat pizza | won't allow | raises the sober rate  | |    
| 08 | Pickup Nothing | pickup | won't let you | prints Pickup what | |    
| 09 | Drink before picking up | Drink | won't allow | sober rate goes down | |   
| 10 | Eat before picking up | Eat  | won't allow | sober rate goes up | |    

Atish:


| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | Start of game | Go |"Go where?"   | "Go where?"  |  |    
| 02 | typing in south | south  |"I don't know what you mean"  |"I don't know what you mean"  |  |    
| 03 | going into a pub | Go pub |"welcome to pub"  |"there is no door"  | gives a response of there is no door |  
| 04 | exiting south and entering north  |"go north"  |"you are in butlers"  |it says where you are and shows the item that is available  | |    
| 05 |picking up nothing |pick up   |"pick up what"  | accurate response given | |    
| 06 | Drinking |Drink |Sober rating has been reduced to 79> from 100" | Sober rating has been reduced to 79> from 100"  |Expected when drinking for sober rating to drop |    
| 07 | dropping an item that has not been picked up |drop |"nothing to drop"  |"I don't know what you mean"  | |    
| 08 | going west | go west |"you are in queenshead" |" you are in QueensHead"  |shows the item that is available in the area |    
| 09 | picking up a drink that isn't available |pickup drink  |"there is no drink in this room"  |"there is no drink in this room"  | |   
| 10 |drinking below 0  | drink | "sober rating reduced"|"sober rating= -2>  | it allows the sober rating to be below 0 into the minus |    
## Game Walkthroughs (Testing 40% of total)


https://github.com/kianroz122/IJ-App06/tree/main/Images%20and%20walkthrough


*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*

https://github.com/kianroz122/IJ-App06/issues
## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*

When me, Kian and Atish designed Blacked out we initially wanted to add a bouncer to the door of 1 of the rooms (pubs), this bouncer would ask a question that the player would be required to answer before being granted access to that specific room. We decided against this when we began coding the game. This would extend the game and add a separate element for the user to interact with.

In order to make the game more interactive and ensure that the user spends more time in each room we would like to add multiple items into certain rooms. Currently in each room their is 1 item only. This would extend the gameplay.

Once a food item; Kebab, Chicken, Nuts are picked up, the player is allowed to chose to either eat OR drink them with the same effect. The sober reader works accurately as designed. We would like to differentiate between the eat and drink function for food and drink.

The sober meter starts at 100 and should drop down to 0. However, it goes into minus numbers. This should be ammended to stop at 0.

Once a food or drink item is picked up by the player they have the option to drop it. Once dropped they can then eat it. We would like to stop the player from being able to do this in order to make the game more accurate.
