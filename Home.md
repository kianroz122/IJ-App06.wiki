# App06: Zuul Game Console Application


## Evidence of work:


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




### UML Class Diagram (20 marks for 10 classes)
Can be found on the below link -->
https://github.com/kianroz122/IJ-App06/blob/main/Images/UML%20Class%20Diagram.jpg
Apps/blob/master/images/App06%20Use%20Cases.jpg)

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
| 01 | North from square | "Go South" from valley | Enter Slit |  | |    
| 02 | East from square | "Go West" from valley | No exit message |  | |    
| 03 | South  from square  | "Go Home" from valley | Go where? message |  | |  
| 04 | West from square   | "Go South" from valley | Enter Slit |  | |    
| 05 | East from Revolutions | "Go West" from valley | No exit message |  | |    
| 06 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    
| 07 | South from Valley  | "Go South" from valley | Enter Slit |  | |    
| 08 | West from Valley | "Go West" from valley | No exit message |  | |    
| 09 | Wrong Direction | "Go Home" from valley | Go where? message |  | |   
| 10 | Wrong Direction | "Go Home" from valley | Go where? message |  | |    

Atish:


| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 |  | |  |  | |    
| 02 |  |  |  |  | |    
| 03 |  |  |  |  | |  
| 04 |   |  |  |  | |    
| 05 | |  |  |  | |    
| 06 |  |  | |  | |    
| 07 |  | |  |  | |    
| 08 | |  | |  | |    
| 09 |  |  |  |  | |   
| 10 | |  | |  | |    
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Example Game](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-01.jpg)
## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*

https://github.com/kianroz122/IJ-App06/issues
## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*

When me, Kian and Atish designed Blacked out we initially wanted to add a bouncer to the door of 1 of the rooms (pubs), this bouncer would ask a question that the player would be required to answer before being granted access to that specific room. We decided against this when we began coding the game. This would extend the game and add a separate element for the user to interact with.

Blacked Out was initially supposed to end in two ways; 1) when the user reaches the 'Home' rooms and 2) when the sober reader reaches 0, indicting that the player is too intoxicated to continue. Currently the game will only finish when the user reaches the home room with a sober reading of 0 or less. Although the game still has one way of ending we initially wanted two ways. This would enhance the UE.

In order to make the game more interactive and ensure that the user spends more time in each room we would like to add multiple items into certain rooms. Currently in each room their is 1 item only. This would extend the gameplay.

Once a food item; Kebab, Chicken, Nuts are picked up, the player is allowed to chose to either eat OR drink them with the same effect. The sober reader works accurately as designed. We would like to differentiate between the eat and drink function for food and drink.

Once a food or drink item is picked up by the player they have the option to drop it. Once dropped they can then eat it. We would like to stop the player from being able to do this in order to make the game more accurate.
