## Ways of Tracking Money:
- Setting an initial amount of money per level
- Cost per in game second
- Cost per order made: Every time the user clicks the create order button to set shipments, would encourage the player the plan ahead and plan all shipments at once
- Cost per shipment made: For every forklift shipment the user requests, could lose points if too many shipments made as that would be wasting resources
- Cost per second a shipment must wait: If a shipment was scheduled, but the forklift must wait because it was not properly planned and there is not enough room in the bottle funnel for the shipment, then the user loses points per second that it must wait.
- Cost per bottle
- Profit per on time bottle
- Profit per late bottle
- Cost for storage of bottles per bottle per second

## Saving Points:
- All points and leaderboards are saved to files
- When a user finishes a level, it checks their JSON file to determine if they got a higher score than they previously had, if so it replaces the high score
- Other statistics could be stored here if desired
- If a user got a high score, then it updates the leaderboard file as well

## Cost Equation:
CurrentMoney = StartingMoney  
-((CostPerSecond)(SecondsPast)+(CostPerBottle)(BottlesOrdered)+(CostPerShipment)(NumShipmentOrdered)+(CostPerOrder)(NumOrderMade)+(CostForStorage)(TotalTimeStored))  
+((ProfitPerOnTime)(NumOnTimeBottles)+(ProfitPerLate)(NumLateBottles))