public int[] GetCarryColor();

### Description
Gets the number of each counter. You may use it to know how many counters remain on the shuttle after last turn. 0, 1, 2 correspond to red, yellow and blue counters. 
{1, 2, 1} means the shuttle carrys 1 red, 2 yellow and 1 blue counters.

```
public class AIAgent : MonoBehaviour
{
    public Actions MakeDecision()
    {
        int[] LastCarry = new int[3];
        LastCarry = GetComponent<AIBehavior>().GetCarryColor();
    }
}
```