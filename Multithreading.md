# Super-node level Parallelism

Runtime in milliseconds. Following the 0.95, 0.5 scheme.  
|Nodes       | 1000       | 5000       | 10000       | 15000       |
|------------|------------|------------|-------------|-------------|
|**Edge Updates**| 949,037    | 23,745,238 | 94,990,488  | 213,735,735 |
| Standard   | 14166      | 702755     | 3462894     | 8360899     |
| TokuDB     | 18207      |            |             | 7670675     |
| 1 thread   | 18924      | 512953     | 4453396     |             |
| 2 threads  | 26564      | 396327     | 2880523     |             |
| 4 threads  | 113812     | 438094     | 1275659     |             |
| 8 threads  | 134408     |            | 1276715     |             |
| 16 threads | 154169     |            |             |             |


#### Other Ideas
- Two threads for insertion so we can move results of queries to a buffer (insertion to sketch is long part)
- Sketch level parallelism
 