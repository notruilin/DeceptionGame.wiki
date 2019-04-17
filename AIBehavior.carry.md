public int[] carry;

### Description
The number of each counter. You may use it to get how many counters remain on the shuttle after last turn. 0, 1, 2 correspond to red, yellow and blue counters. 
carry = {1, 2, 1} means the shuttle carrys 1 red, 2 yellow and 1 blue counters.

You do not need to update this variable.

```
public class AIAgent : MonoBehaviour
{
    public Actions MakeDecision()
    {
        int[] LastCarry = new int[3];
        GetComponent<AIBehavior>().carry.CopyTo(LastCarry, 0);
    }
}
```