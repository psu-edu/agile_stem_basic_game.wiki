

The simulation is designed to help users learn about production management and supply chain by applying their knowledge through interactive levels. The following levels are being developed, with the aim of introducing key concepts in manufacturing operations.

## Tutorials

Help users understand the basic concepts of the game and how each asset changes aspects of the game.
This can be shown through objectives in the tutorials and guidebooks.

### Guidebook
All of the looping videos and Render Textures for the guidebook will be stored in "Assets\Imported Assets\Blender Assets\asset_screenshots".


In order to create the looping images for guidebooks, developers set up the scene to record an asset. To do so, enter the "Animations" scene and paste the coordinates of previous assets already in the scene. Adjust the positioning of the new asset to fit in the middle and in a reasonable size relative to the camera. Give the asset the "Hover" script, setting Amp as 0 and rotate speed as 2 (or any other reasonable rotation speed). Play the scene in maximized Game window and record. Edit the recorded video by cropping out the none game scene background and fill it onto the 4:3 Aspect Ratio. Make sure the video loops well and export it at 720p (or higher).

To add the video into the guidebook, make sure the RawImage object has video player component. Insert the video into "Video Clip" of Video Player component. Check boxes for Loop and Mute. For Render Mode, choose Render Texture and add a 640 x 480 Render Texture. Alternatively, you can duplicate any of the "..._render.renderTexture" in "Assets\Imported Assets\Blender Assets\asset_screenshots". Just make sure to resolve errors when you change the name of the duplicated render texture. Finally in Raw Image component, choose the newly created renderTexture in the "Texture" section.

## Forklift Operations Levels

### Objective
Introduce users to managing order sizes and adjusting rates to meet demand.

### Scenario
- The player starts with a balanced production line, where machines and conveyors are set to a steady rate, with no bottlenecks.
- The user is assigned a single forklift and must manage its order size to fulfill demand without overloading or underutilizing it.

### Player Task
- Observe the flow of goods and adjust the forklift's rate to ensure the order size matches demand.

### Developer Requirements
- Design a balanced line configuration with preset machine and conveyor rates.
- Provide a control interface that allows the player to adjust the forklift's rate.
- Include visual cues or a dashboard showing the demand being met or exceeded.

### Level 1:
- 1 active factory line
- User cannot change any conveyor or machine speeds, can only order shipments of bottles
- Funnel can hold 150 bottles
- Goal 1: Have line running consistently for 1 minute
- Goal 2: Produce 300 Bottles
- Starting points: 1000
- 1 point lost per second
- 5 points lost per second that forklift needs to wait for funnel to have room
- 1 free order, loses 50 points for each order after that
- 2 free shipments, loses 50 points for each order after that

### Level 2:
- 2 active factory lines
- User cannot change any conveyor or machine speeds, can only order shipments of bottles
- Funnels can hold 150 bottles
- Goal 1: Have both lines running consistently for 1 minute
- Goal 2: Produce 600 Bottles
- Starting points: 1000
- 1 point lost per second
- 5 points lost per second that forklift needs to wait for funnel to have room
- 1 free order, loses 50 points for each order after that
- 4 free shipments, loses 50 points for each order after that

### Level 3:
- 3 active factory lines
- User cannot change any conveyor or machine speeds, can only order shipments of bottles
- Funnels can hold 150 bottles
- Goal 1: Have all lines running consistently for 1 minute
- Goal 2: Produce 900 Bottles
- Starting points: 1000
- 1 point lost per second
- 5 points lost per second that forklift needs to wait for funnel to have room
- 1 free order, loses 50 points for each order after that
- 6 free shipments, loses 50 points for each order after that

---

## Level 2: Identifying Bottlenecks

### Objective
Teach players how to identify and manage production bottlenecks in order to maintain smooth operations.

### Scenario
- A random bottleneck will occur each time the player enters this level, where one machine is slowed down compared to others.
- The player needs to identify the bottleneck, which can be spotted by observing the line or through a dashboard that displays wait times or build-ups at specific points.

### Player Task
- Detect the bottleneck and adjust the production rates of machines to improve flow while still meeting the overall demand.

### Developer Requirements
- Implement a random bottleneck generator that slows down one machine each time the level is loaded.
- Create a dashboard that shows machine rates and the number of waiting entities at each station.
- Provide controls to adjust the production rates of the machines in order to eliminate the bottleneck.

### Level 1:
- 1 active factory line
- User can adjust machine and conveyor speeds
- Shipments are ordered at a constant pace on their own, user cannot order bottles
- There is 1 machine or conveyor set to a slower pace to create a bottleneck, user needs to find and adjust the speed
- Goal 1: Find and Fix All Bottlenecks
- Starting points: 1000
- 1 point lost per second

### Level 2:
- 1 active factory line
- User can adjust machine and conveyor speeds
- Shipments are ordered at a constant pace on their own, user cannot order bottles
- There is 2 machines or conveyors set to a slower pace to create a bottleneck, user needs to find and adjust the speed
- Goal 1: Find and Fix All Bottlenecks
- Starting points: 1000
- 1 point lost per second

### Level 3:
- 2 active factory lines
- User can adjust machine and conveyor speeds
- Shipments are ordered at a constant pace on their own, user cannot order bottles
- There are 2 machine or conveyor set to a slower pace per line to create a bottleneck, user needs to find and adjust the speed
- Goal 1: Find and Fix All Bottlenecks
- Starting points: 1000
- 1 point lost per second


---

## Future Considerations
- Provide feedback to players on the impact of their adjustments and decisions to help them learn and improve production flow optimization.
-Each of these levels can be further expanded by: Level 1- adding more lines with different rates and demans, Level 2: adding more unbalance stations

