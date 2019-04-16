This documentation contains details of the scripting API that the game provides to support your AI agent development. 

# Actions
Before each turn, you need to create an Actions class which includes all actions the shuttle will take sequentially in this turn.
### Public Functions

|     |     |
|-----|-----|
|[CollectAt](https://github.com/notruilin/DeceptionGame/wiki/Actions.CollectAt)|Collects a list of pickups from positions|
|[MoveTo](https://github.com/notruilin/DeceptionGame/wiki/Actions.MoveTo)|Moves to position|
|[DepositAt](https://github.com/notruilin/DeceptionGame/wiki/Actions.DepositAt)|Deposits a color counter at position, sets delay optionally|
|[GetDepositPos](https://github.com/notruilin/DeceptionGame/wiki/Actions.GetDepositPos)|Returns a list of positions that have been added deposit commands in this actions|