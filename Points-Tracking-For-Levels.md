## Ways of Tracking Points:
- Setting an initial number of points
- Points per in game second
- Points per order made: Every time the user clicks the create order button to set shipments, would encourage the player the plan ahead and plan all shipments at once
- Points per shipment made: For every forklift shipment the user requests, could lose points if too many shipments made as that would be wasting resources
- Points per second shipment must wait: If a shipment was scheduled, but the forklift must wait because it was not properly planned and there is not enough room in the bottle funnel for the shipment, then the user loses points per second that it must wait.

Other ways of tracking points can be added for different types of levels.

## Saving Points:
- All points and leaderboards are saved to files
- When a user finishes a level, it checks their JSON file to determine if they got a higher score than they previously had, if so it replaces the high score
- Other statistics could be stored here if desired
- If a user got a high score, then it updates the leaderboard file as well