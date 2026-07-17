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
+((ProfitPerOnTime)(NumOnTimeBottles)+(ProfitPerLate)(NumLateBottles))-(NumBottle/PackageDefects)(CostPerBottle/Package)

## Estimating Maximum Profit

The most optimal way to run this factory would be to determine the minimum number of forklift releases required to transport the bottles into the funnel, and then divide the number of required bottles evenly between those releases. You would then have those releases come in perfectly once there were no bottles left in the funnel. You would only set one order with all of the releases, the forklift would never be delayed, and you would sell all of the bottles on time.

The following calculation estimates the best cost using an estimated storage/processing cost per bottle.

Required information:

n  = number of packages of 12 bottles requested for demand
total number of bottles = 12n

Cost for each bottle mold material = $1
Cost for each order set = $50
Cost for each forklift release = $50
Cost for time forklift delayed = $5
Cost per second per bottle in storage/processing = $0.01 
Bottles are counted for this from the time they are dropped in the funnel until they are removed as a package

Profit for each bottle sold on time = $5
Profit for each bottle sold late = $3

Total cost for bottle mold material = $12n: 1 dollar per bottle

Cost for order set = $50: only one order set

Number of forklift releases = ceiling rounded((12n)/150)
Cost for releases = $50 * ceiling rounded((12n)/150)

Cost for time forklift delayed = $0: No delays

Estimated time cost per bottle = 188.25 / 144 = 1.307
Estimated tottle processing cost = ($1.307)12n
This is the part that is estimated based on the time cost that it took for 144 bottles to be processed within a conveyor line, for this equation to be more efficient, update this value


Gross Revenue = $5(12n): as all bottles will be sold on time

We can then form the final equation:

Maximum Profit = $5(12n) - $12n - $50 - ($50 * ceiling rounded((12n)/150)) - (($1.307)12n)

The participant started with $1000 so the final maximum balance will be $1000 higher than the maximum profit.
