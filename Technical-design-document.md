#Gamemode Overview

##Game mode Summary

Up to four players race timed laps around the Kojima Drive islands. Players can use drafting and drifting to gain an advantage on other players. Each player must pass through all of the checkpoints on the course in the correct order. If a player misses a checkpoint they must go back and drive through it. The winner is the player that completes the race in the shortest time.


##Development Overview

###Development Team

[Niall Webb (IP)](https://github.com/n8-webb) - Race checkpoints (start, end and waypoints), world hazards

[Andrew Pitt](https://github.com/Pitt-A) - Race position detection, signposting/arrows

[Ryan Johnson (tech)](https://github.com/Ryanbnm666) - Draft and Drift detection


###Development Environment

The gamemode will be developed using Unity 5.4.3f

###Development Hardware

The hardware being used to develop the gamemode will primarily be Windows computers. Unity requires a minimum of Windows 7 SP1 with a graphics card with DX9. All development hardware matches these miminum requirements.

###Development Software

Development will be done using [Unity 5.4.3f](https://unity3d.com/get-unity/download/archive) and [Visual Studio 2015](https://www.visualstudio.com/vs/) or newer. Visual studio will be under a Student licence.
3D assets will be created using [Autodesk 3ds Max 2015](http://www.autodesk.com/education/free-software/3ds-max) or newer. 3ds Max will be under a Student licence. 

We will be using a combination of Tortoise Git and Github Desktop for working with the git repository. 


###External Code

No external assests are planned to be used for this gamemode

##Game Mechanics

###Main Technical Requirements

The key technical requirement for the Kojima Race gamemode is being able to detect a players position along a race to display live position updates while the race is in play. Most other aspects are secondary to this system and can be layed on top of the position system. The position system should work on any race set up on any part of the map and should take in to account corners and track crossovers. Using splines to specify track segments and linking these together to create a citcuit should allow for live position updates.



###Architecture

There are three major aspects to this gamemode, Race setup and ending, race logic (such as position tracking) and race features (such as hazards, drafting and drifting).
The race setup must link with the core game gamemode control system. It must be able to set up a race when the gamemode is launched and report back the final scores at the end of the gamemode.
The race logic must keep track of the in-game race positions and score. This includes waypoints that the players must pass through and live position tracking to see who is in which place in the race. This must also keep track of the time left in the race and handeling any players that do not finish the race in time (DNF).
The race features are what gives interesting playability features to the race. This includes world hazards such as lava from the volcano or waves knocking cars off the track. Race features also includes mechanics such as drafting detection which will speed up a player if they are closly following a player infont, and drift detection which will give players a boost when exiting corners depending on how close they get to hitting the apex of a corner.


##Gamemode Flow

###**Main Game**

The gamemode will start with a flying camera detailing the route of the track. This will breifly show the players where they are racing. This cutscene will be skippable if players want to get straight in to the racing.
Each player will be lined up on a start grid positioned randomly (positioning could be based on the scores players have from previous gamemodes, so the player in last gets positioned first in the grid.) A countdown will appear on screen from 3 to Go, on go the players controls are released and they are able to start the race. Players then must race around the set track hitting each waypoint on the way. If the player misses a waypoint they will have to go back and drive through it.
As the players race they are able to take advantage of race features such as drifting and drafting to gain an advantage over the other players. On some tracks world hazards will be working against all players to try and knock them off the track. World hazards include waves from the sea or lava from the volcano.
Each player will be able to view their current position in the race from 1st to 4th. If a player starts driving the wrong way a message will display in the center of their screen showing this.
The players must complete the specified number of laps. Once every player has finished a rank table is displayed showing the players ranked by time. (Players could also be displayed on a podiuim showing first, second and third.) Once the first player has passed the finish point a timer will start to show how long the other player have left to finish the race. If not all players finish the race in this time the remaining players score 0 and are marked as DNF (did not finish).


###Drifting

When a player drives around a corner they have the option to drift around it by tapping the break and spinning the back end around. This drift will then be detected and the player will be awarded with a small boost when exiting the corner.
Each corner will have a marker post showing the apex of the corner. The closer the front bumper gets to the apex of the corner the higher the boost rewarded. If the players front bumper surpasses the apex of the corner (knocks over the marker) then they will not be rewarded.


###Drafting

When a player is driving directly behind another player they can make use of a drafting bonus. If their car is closly following behind the car infront then the player will recieve a small speed boost to allow them to overtake. This boost will get stronger as the gap between the cars gets smaller. If the player collides with the car infront the draft boost is cancelled.
A draft boost can only be acheived if the car infront is going above a set speed (tbd). The draft boost can increase a cars speed past it's usual maximum speed however once the car has stopped drafting it's speed will rapidly decrease to it's usual maximum speed.

###World Hazards

World Hazards will only be present on specific race events. These hazards include lava and debris falling from the volcano, large waves coming out of the sea and debris falling from the ceiling of a tunnel. These hazards will not be specifically timed to target specific players but will generally only happen when players are on a specific part of the map (waves will not be lapping the track when there are no players close). Each hazard will have a giveaway to show the player that it is about to happen so the player has some time to avoid the hazard. Waves could be preceded by smaller waves, debris from the volcano could cast a shadown on the track before it falls etc...
These hazards will knock the player from the track and require them to reset their position to the last waypoint.


##Game Objects and Logic

###Object
Description


##Data Management and Flow

How will data be taken from an already running game. How will data be stored during the game. How will race results be fed back to the gamemode manager

##User Interface

###Mini map
Description

###Individual Split Screens
Player position in race


##Technical Risk
What are any technical risks