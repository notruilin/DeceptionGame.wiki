This documentation contains details of the scripting API that the game provides to support your AI agent development. 

# Actions
Before each turn, you need to create an Actions class which includes all actions the shuttle will take sequentially in this turn.
### Public Functions

|     |     |
|-----|-----|
|[CollectAt](https://github.com/notruilin/DeceptionGame/wiki/Actions.CollectAt)|Collects pickup(s) from position(s)|
|[MoveTo](https://github.com/notruilin/DeceptionGame/wiki/Actions.MoveTo)|Moves to position(s)|
|[DepositAt](https://github.com/notruilin/DeceptionGame/wiki/Actions.DepositAt)|Deposits a specified colored counter at the position, sets delay optionally|
|[DepositIndexAt](https://github.com/notruilin/DeceptionGame/wiki/Actions.DepositIndexAt)|Deposits a specified indexed counter at the position, sets delay optionally|
|[GetDepositPos](https://github.com/notruilin/DeceptionGame/wiki/Actions.GetDepositPos)|Returns a list of positions that have been added deposit commands in this actions as well as all other shuttles' actions.|
|[GetCollectPos](https://github.com/notruilin/DeceptionGame/wiki/Actions.GetCollectPos)|Returns a list of positions that have been added collect commands in this actions as well as all other shuttles' actions.|
|[TurnOverCounterInBagByIndex](https://github.com/notruilin/DeceptionGame/wiki/Actions.TurnOverCounterInBagByIndex)|Turns over the counter with the given index|
|[CollectFromBoard](https://github.com/notruilin/DeceptionGame/wiki/Actions.CollectFromBoard)|Collects a counter from the board|
|[GetPickupColor](https://github.com/notruilin/DeceptionGame/wiki/Actions.GetPickupColor)|Returns how many red, yellow and blue counters are carried according to the Actions|
|[GetPickupColorBagPos](https://github.com/notruilin/DeceptionGame/wiki/Actions.GetPickupColorBagPos)|Returns the color of counter on each bag position|

# GameManager
GameManager holds the states of the game, includes generators, anchors, deposit records and block records.
### Variables
|     |     |
|-----|-----|
|[generators](https://github.com/notruilin/DeceptionGame/wiki/GameManager.generators)|The GameObjects of all generators|
|[parkingPos](https://github.com/notruilin/DeceptionGame/wiki/GameManager.parkingPos)|The parking position of all generators, shuttle needs to move to the parking position before collect|
|[anchorPositions](https://github.com/notruilin/DeceptionGame/wiki/GameManager.anchorPositions)|The positions of the centre of anchors|
|[deposited](https://github.com/notruilin/DeceptionGame/wiki/GameManager.deposited)|The deposit status of each grid|
|[blocked](https://github.com/notruilin/DeceptionGame/wiki/GameManager.blocked)|The block status of each grid|

# GeneratorManager
Every generator corresponds to a GeneratorManager which controls pickups' generation.
### Variables
|     |     |
|-----|-----|
|[regenerateDelay](https://github.com/notruilin/DeceptionGame/wiki/GeneratorManager.regenerateDelay)|The delay before regenerating a pickup after collecting|
### Public Functions
|     |     |
|-----|-----|
|[GetPickupsInGn](https://github.com/notruilin/DeceptionGame/wiki/GeneratorManager.GetPickupsInGn)|Returns a list of GameObjects of all pickups in the generator|
|[GetRedPickupsNumber](https://github.com/notruilin/DeceptionGame/wiki/GeneratorManager.GetRedPickupsNumber)|Returns the number of red pickups in the generator|
|[GetPickupsInGnColor](https://github.com/notruilin/DeceptionGame/wiki/GeneratorManager.GetPickupsInGnColor)|Returns the color of the pickup at the given position|

# AIAgent
Every shuttle instance attaches an AIAgent and an AIBehaviour. AIAgent is where you define your own agent.
### Public Functions
|     |     |
|-----|-----|
|[Start](https://github.com/notruilin/DeceptionGame/wiki/AIAgent.Start)|Called on the frame when a script is enabled|
|[MakeDecision](https://github.com/notruilin/DeceptionGame/wiki/AIAgent.MakeDecision)|Called before each AI's turn|

# AIBehavior
AIBehavior includes AI's properties such as information about carrying counters.
### Variables
|     |     |
|-----|-----|
|[turnOverDelay](https://github.com/notruilin/DeceptionGame/wiki/AIBehavior.turnOverDelay)|Turns over the counters how many seconds when the shuttle collides with them|

### Public Functions
|     |     |
|-----|-----|
|[GetCarryColor](https://github.com/notruilin/DeceptionGame/wiki/AIBehavior.GetCarryColor)|Returns the number of each counter|
|[GetBagCounterColor](https://github.com/notruilin/DeceptionGame/wiki/AIBehavior.GetBagCounterColor)|Returns the color of each counter in the shuttle's bag|

# GameParameters
GameParameters control the parameters of the game, includes the size of the board, the number of the shuttles, the minimal distance between two anchors, the number of counters in each generator and so on. If you make selections in the "Options" menu, it will cover the values in GameParameters.
### Variables
|     |     |
|-----|-----|
|[shuttleNum](https://github.com/notruilin/DeceptionGame/wiki/GameParameters.shuttleNum)|The number of the shuttles|
|[gridSize](https://github.com/notruilin/DeceptionGame/wiki/GameParameters.gridSize)|The default size of the board|
|[minAnchorDis](https://github.com/notruilin/DeceptionGame/wiki/GameParameters.minAnchorDis)|The minimal distance between two anchors|
|[counterNumInGenerator](https://github.com/notruilin/DeceptionGame/wiki/GameParameters.counterNumInGenerator)|The number of counters in each generator|
|[carryLimit](https://github.com/notruilin/DeceptionGame/wiki/GameParameters.carryLimit)|The number of counters each shuttle can carry|
|[anchorCount](https://github.com/notruilin/DeceptionGame/wiki/GameParameters.anchorCount)|The number of anchors|
|[randomAnchor](https://github.com/notruilin/DeceptionGame/wiki/GameParameters.randomAnchor)|The positions of the anchors are random or default|
|[timeLimitForAI](https://github.com/notruilin/DeceptionGame/wiki/GameParameters.timeLimitForAI)|The time limit for AI|

### Functions
|     |     |
|-----|-----|
|[SetCustomAnchorPos](https://github.com/notruilin/DeceptionGame/wiki/GameParameters.SetCustomAnchorPos)|Edit this function to set customized anchor positions|
|[InitializeColorProportion](https://github.com/notruilin/DeceptionGame/wiki/GameParameters.InitializeColorProportion)|Edit this function to initialize the proportions of each colored counter in the generators|
|[SetColorProportion](https://github.com/notruilin/DeceptionGame/wiki/GameParameters.SetColorProportion)|Sets the proportions of each colored counter in the generators during the game|

# Methods
Contains several general methods and algorithms that may help you develop your agent.
### Public Functions

|     |     |
|-----|-----|
|[RandomPosition](https://github.com/notruilin/DeceptionGame/wiki/Methods.RandomPosition)|Returns a random position from the list|
|[IsOnAnAnchor](https://github.com/notruilin/DeceptionGame/wiki/Methods.IsOnAnAnchor)|Checks if the position is on an anchor|
|[IsOnBoard](https://github.com/notruilin/DeceptionGame/wiki/Methods.IsOnBoard)|Checks if the position is valid on the board|
|[IsEmptyGrid](https://github.com/notruilin/DeceptionGame/wiki/Methods.IsEmptyGrid)|Checks if the position is empty grid|
|[IsAdjGrid](https://github.com/notruilin/DeceptionGame/wiki/Methods.IsAdjGrid)|Checks if two positions are adjacent|
|[FindGenerator](https://github.com/notruilin/DeceptionGame/wiki/Methods.FindGenerator)|Returns the generator ID which the parking position belongs|
|[OnPickup](https://github.com/notruilin/DeceptionGame/wiki/Methods.OnPickup)|Returns the generator ID if the position has a pickup|
|[OnCounter](https://github.com/notruilin/DeceptionGame/wiki/Methods.OnCounter)|Returns the counter's color at position|
|[TileExist](https://github.com/notruilin/DeceptionGame/wiki/Methods.TileExist)|Checks if the position hasn't been blocked|
|[FindEmptyNeighbor](https://github.com/notruilin/DeceptionGame/wiki/Methods.FindEmptyNeighbor)|Returns some empty grids around the given list of positions|
|[PickupColorInPos](https://github.com/notruilin/DeceptionGame/wiki/Methods.PickupColorInPos)|Returns how many red, yellow and blue counters can be picked up if collect according to the given list|
|[MostRedGenerator](https://github.com/notruilin/DeceptionGame/wiki/Methods.MostRedGenerator)|Returns the generator ID which has the most number of red pickups|
|[SearchClosestAnchor](https://github.com/notruilin/DeceptionGame/wiki/Methods.SearchClosestAnchor)|Returns the Anchor with the shortest linear distance except positions in the given list|
|[RandomAnchor](https://github.com/notruilin/DeceptionGame/wiki/Methods.RandomAnchor)|Returns a random Anchor except positions in the given list|
|[TransAnchorPositionInGrid](https://github.com/notruilin/DeceptionGame/wiki/Methods.TransAnchorPositionInGrid)|Returns a valid grid position according to the given anchor's center|
|[PickupsPosInGn](https://github.com/notruilin/DeceptionGame/wiki/Methods.PickupsPosInGn)|Returns num pickups' positions in the given generator|
|[FindPathInGrid](https://github.com/notruilin/DeceptionGame/wiki/Methods.FindPathInGrid)|Returns a BFS path from start to end according to the board|
|[RemoveDepositedAndAnchor](https://github.com/notruilin/DeceptionGame/wiki/Methods.RemoveDepositedAndAnchor)|Removes all deposited grids and anchors in the given list|