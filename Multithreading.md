# Super-node level Parallelism

## Description
Jobs are placed into a queue by TokuDB and taken out of the queue by GraphWorkers. These workers query Toku for the associated graph updates and then they call batch_update with these updates as input. The only locking is around the queue. We attempt to assert that a node is never within the queue more than once (This may not be successful, still investigating. There are discrepancies between the update counts).

## Experimental Results

Following the 0.95, 0.5 scheme. Number within brackets is updates per second.   
|Nodes               | 1000       | 5000        | 10000       | 15000       |
|--------------------|------------|-------------|-------------|-------------|
|**Edge Updates**    | 10^6       | ~2.4 x 10^7 | ~9.5 x 10^7 | ~2.1 x 10^8 |
| Runtime Standard   |14.2s[67k]  | 11.7m [33k] | 3462894     | 8360899     |
| Runtime TokuDB     |18.2s[52k]  |             |             | 7670675     |
| Runtime 1 thread   |18.9s[50k]  | 8.6m [46k]  | 4453396     |             |
| Runtime 2 threads  |26.6s[30k]  | 6.6m [60k]  | 2880523     | 7012845     |
| Runtime 4 threads  |114s[8k]    | 7.3m [54k]  | 1275659     | 5337144     |
| Runtime 8 threads  |134s[7k]    |             | 1276715     | 4348566     |
| Runtime 16 threads |154s[6k]    |             |             | 5143580     |

#### Issues
- When inserting with multiple threads fewer updates then expected are processed (something wrong with locking etc).
- In the last half or quarter of the process the insertion threads are very stagnant (less than 50% initialization) this gets worse as the number of threads increase. This shouldn't be happening unless my code is very wrong or there is something weird happening with Toku. Not sure yet.

#### Other Ideas
- Mutexes vs spinlocks. Some online resources say mutex will handle high contention better and will be more performant even on small critical regions.
- Two threads for insertion so we can move results of queries to a buffer (insertion to sketch is long part) (nah)
- Sketch level parallelism
 