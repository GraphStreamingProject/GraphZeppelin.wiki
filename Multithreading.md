# Super-node level Parallelism

## Description
Jobs are placed into a queue by TokuDB and taken out of the queue by GraphWorkers. These workers query Toku for the associated graph updates and then they call batch_update with these updates as input. The only locking is around the queue. We attempt to assert that a node is never within the queue more than once (This may not be successful, still investigating. There are discrepancies between the update counts).

## Experimental Results

Runtime in milliseconds. Following the 0.95, 0.5 scheme.  
|Nodes               | 1000       | 5000       | 10000       | 15000       |
|--------------------|------------|------------|-------------|-------------|
|**Edge Updates**    | 949,037    | 23,745,238 | 94,990,488  | 213,735,735 |
| Runtime Standard   | 14166      | 702755     | 3462894     | 8360899     |
| Runtime TokuDB     | 18207      |            |             | 7670675     |
| Runtime 1 thread   | 18924      | 512953     | 4453396     |             |
| Runtime 2 threads  | 26564      | 396327     | 2880523     | 7012845     |
| Runtime 4 threads  | 113812     | 438094     | 1275659     | 5337144     |
| Runtime 8 threads  | 134408     |            | 1276715     | 4348566     |
| Runtime 16 threads | 154169     |            |             | 5143580     |

#### Issues
- When inserting with multiple threads fewer updates then expected are processed (something wrong with locking etc).
- In the last half or quarter of the process the insertion threads are very stagnant (less than 50% initialization) this gets worse as the number of threads increase. This shouldn't be happening unless my code is very wrong or there is something weird happening with Toku. Not sure yet.

#### Other Ideas
- Two threads for insertion so we can move results of queries to a buffer (insertion to sketch is long part) (nah)
- Sketch level parallelism
 