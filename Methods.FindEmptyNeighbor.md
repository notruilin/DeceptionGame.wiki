public List<Vector3> FindEmptyNeighbor(List<Vector3> list, int num, List<Vector3> addedToDeposit, int neighborRange);

### Parameters
|     |     |
|-----|-----|
|**list**|A list of Vector3 positions as the standard|
|**num**|The number of neighbors|
|**addedToDeposit**|A list of Vector3 positions that cannot be picked|
|**neighborRange**|The range of distance to neighbors|

### Description 
Returns some empty grids around the given list of positions. Returns empty list if it is hard to find neighbors in this range.