# Machines

[[Machine Scripts]]

## [MachineManager](https://github.com/psu-edu/agile_stem_basic_game/blob/main/AGILE_STEM_GAME/Assets/_Scripts/Machines/MachineManager.cs)

This script is used for simulating a factory machine. When an object is added to the machine either through a collider trigger or another script, the time in which the object was added is put into a queue. The script then holds an internal clock and checks whether enough time has passed for the finished product to spawn. It is connected to the TimeController script to ensure that even if the game is sped up, the internal clock will update so that production will occur at a proportional rate. This script also utilizes the object pool when objects are removed or spawned.

## [MachineSpawnControl](https://github.com/psu-edu/agile_stem_basic_game/blob/main/AGILE_STEM_GAME/Assets/_Scripts/Machines/MachineSpawnControl.cs)


This script is solely as a speed controller for the interactions between the funnel counter and machine manager scripts for the first machine. It ensures that the speeds of both of these scripts are held constant to each other.

## [MachineSpeedController]("https://github.com/psu-edu/agile_stem_basic_game/blob/main/AGILE_STEM_GAME/Assets/_Scripts/'Button Systems'/MachineSpeedController.cs")

This is the general speed control for the machine manager. It is connected the object with buttons that the player can interact with the change the speed of the machine. It is currently only used for the bottle filling machine.

## [PackagingMachineManager](https://github.com/psu-edu/agile_stem_basic_game/blob/main/AGILE_STEM_GAME/Assets/_Scripts/Machines/PackagingMachineManager.cs)

This machine is almost exactly the same as the other machine manager except it can handle the necessary interaction of multiple bottles turning into one package. 

## [PackagingMachineSpeedController](https://github.com/psu-edu/agile_stem_basic_game/blob/main/AGILE_STEM_GAME/Assets/_Scripts/'Button Systems'/PackagingMachineSpeedController.cs)

Again, the same as the normal machine speed control, except for the packaging machine.

## [HeatingMachineManager](https://github.com/psu-edu/agile_stem_basic_game/blob/main/AGILE_STEM_GAME/Assets/_Scripts/Machines/HeatingMachineManager.cs)

This machine is almost exactly the same as the other machine manager except it can handle the necessary feature of turning packages of a certain number of bottles into the same heated version of that package.

## [HeatingMachineSpeedControl](https://github.com/psu-edu/agile_stem_basic_game/blob/main/AGILE_STEM_GAME/Assets/_Scripts/'Button Systems'/HeatingMachineSpeedControl.cs)

Again, the same as the normal machine speed control, except for the heating machine.

## BufferMachine

This script is used to replace the physical buffer which relied on physics interactions with more of a black box model for more controls. When a bottle enters the machine it gets added to the buffer's counter. The buffer will immediately release bottles as long as there are no bottles currently within the output area. This ensures that it will not try to release bottles if there is a backup from the next machine. If the buffer is full, it will not accept any more bottles into it and bottles will spill onto the ground, causing the player to lose product.

## MachineHealth

This feature is currently unused in the level design but is a potential feature for future use. If it is active, it will cause a machine to lose health at a set rate. The player can then click on the button to repair the machine for a cost and a repair time. It is connected to the pointsTracker script to have the user lose money for the repair.

## FunnelCounter

This script is used to store the bottles within a funnel after they are ordered. When the forklift comes in from forkliftOrderingManager script, it attempts to add bottles to the funnel. If the funnel is full, it rejects bottles from being added which causes the forklift to have to wait, adding a delay cost. This script will also handle the release of bottles from the funnel into the next machine. It will attempt to add a bottle to the next machine, which if the machine can accept another bottle will add to that machines queue. At the same time, it will spawn a bottle onto the conveyor, this bottle spawned is entirely a visual effect.

## TwoArmController

This script is for the two forklifts at the end of each conveyor line. When a package gets to the end of the line, this script determines which robot arm should run the animation to pick up the package and place it down on the correct pallet to eventually be brought into the back warehouse.

## SpeedController

This script is for controlling the speed of the conveyors. Within the Conveyors list, you can provide the references to the conveyors. Then when the player changes the speed using the buttons, the speed of the connected conveyors will change as well.

# Ordering Releases

[[Order Releases]]

## OrderUI

This script is for taking and displaying order releases from the UI. When the user sets their desired order in then creates objects to store within the next forkliftOrderManager script. The set orders are then displayed within the other page of the UI.

## forkliftOrderManager

This script is for sending out the forklifts at the time of the order. It manages creating the forklift and using Unity's path finding UI it will direct itself to the right forklift to then attempt to add the bottles the funnelCounter script.

# Demand

[[Demand]]

## OrderUIManager

While the name of this script is similar for the forklift orders, this script is for the demand of the number of packages requested of the player. It is capable of autogenerating random orders at set intervals. It will then notify the user of the demand which they will have the ability to complete within the UI. When the robot arms pick up a package it will add counts to this demand script, which the user can use to complete these demand orders. When the demands are completed it uses the PointsTracker script to give earned money to the user based on the number of bottles sold and whether the demand was completed on time or not.

# Level Controlling

## StageManager

This script handles the specifics of each level when they are loaded. It utilizes the GameData object to know which level has been loaded. When the scene is loaded, it then calls a function for that level which goes to the other scripts to set how they should function for that level.

[[Stage Controller]]

## TimeController

This script handles the speed of the level. It should be noted that at high speeds the physics interactions to not behave accurately, so this should only be used when the player cannot see it. For example, it is used to speed up the lines for the planning or bottleneck levels during the loading phase. To make everything work at these speeds, other scripts such as the machine manager access the speed multiplier variable within this script to determine how fast to operate.

[[Time Controller]]

## GameData

This script is used to save player information between levels. It saves information such as the player's username and which level is being requested. Only one of these objects is active at a time as it uses to DontDestroyOnLoad function to keep this information between scenes.

## UIManager

This script handles the player keyboard input to load UI screens. It also makes sure that only one UI page can be up a time. 

## PointsTracker

This script handles the money/points that a player has as they play the game. It is called by other scripts to take away money from the user for actions such as ordering bottles or running the machines. It also has scripts to give money to the user when they sell the bottles. It also has functions to save the score to files for leaderboard and highscore purposes.

[[Money Tracking]]

## ConveyorLine

This script holds references and functions for changing all the machines and parts within a single conveyor line. It is mainly referenced by the stage controller for setting up levels. 

# Quest System

[[Quest Systems for Levels and Tutorials]]

## QuestInterface

The script is for managing and displaying the multiple quests for a level. It keeps track of how many quests have been completed and when they are all completed it triggers the end of level screen.

## Quests

For each quest a new script must be created that is a child of this script. These script specifies conditions for completing the quest as well as the text that will be displayed by the QuestInterface. Often times other scripts will trigger the completion of a quest as well. This quests must be added into the list of quests in the QuestInterace script. This system is a little confusing and will be best understood by looking at the existing examples within the game.

# Data / Information 

## NotesManager

The notes manager script is for having the player take detailed notes as they play the game. This script will save a log of the notes that the player makes to files. This script also includes a way for the player to view questions that they will answer within the notes.

## BottleCounter

The bottle counter script is for the player to view the number of bottles within an area of the conveyor line. It works through two triggers which take note of when bottles enter and exit the area. While these scripts are still in the game, a lot of the game does not rely as much on physics, so these could likely be replaced with the counters within the machines.

## DataCollector

This script is used to connect to all of the other objects to take data on the game. It will take frequent notes on where the player is and the status of objects such as the bottle counters. Other scripts can also makes calls to this script in order to add an action to the recorded file. Some examples of this are scripts making note of when an order is created or when a bottle package is added to the demand counts. The purpose of the scripts is to collect data on all the actions of the game to then be analyzed for research purposes.

[[Data Collection]]
[[Video Recording]]


