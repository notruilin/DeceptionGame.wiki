This documentation contains details of the scripting API that the game provides to support your AI agent development. 

# Actions
Before each turn, you need to create an Actions class which includes all actions the shuttle will take sequentially in this turn.
### Public Functions

|     |     |
|-----|-----|
|CollectAt|Collects a pickup from position|
|MoveTo|Moves to position|
|DepositAt|Deposits a color counter at position|
|GetDepositPos|Returns a list of positions that have been added deposit commands in this actions|
