# Super-node level Parallelism

Runtime in milliseconds  
| Type       | 1000 nodes | 5000 nodes | 10000 nodes | 15000 nodes |
|------------|------------|------------|-------------|-------------|
| Standard   | 14166      | 702755     | 3462894     |             |
| TokuDB     | 18207      |            |             |             |
| 1 thread   | 18924      | 512953     | 4453396     |             |
| 2 threads  | 26564      | 396327     | 2880523     |             |
| 4 threads  | 113812     | 438094     | 1275659     |             |
| 8 threads  | 134408     |            | 1276715     |             |
| 16 threads | 154169     |            |             |             |


#### Other Ideas
- Two threads for insertion so we can move results of queries to a buffer (insertion to sketch is long part)
- Sketch level parallelism
 