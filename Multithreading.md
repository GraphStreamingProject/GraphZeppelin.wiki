# Super-node level Parallelism

## Description
Jobs are placed into a queue by TokuDB and taken out of the queue by GraphWorkers. These workers query Toku for the associated graph updates and then they call batch_update with these updates as input. The only locking is around the queue. We attempt to assert that a node is never within the queue more than once (This may not be successful, still investigating. There are discrepancies between the update counts).

## Experimental Results

## Data Size vs Threads
Following the 0.95, 0.5 scheme. Runtime given is seconds (s) or minutes (m). Number within brackets is average updates per second (k is thousand).  
|Nodes               | 1000       | 5000        | 10000       | 15000       |
|--------------------|------------|-------------|-------------|-------------|
|**Edge Updates**    | 10^6       | ~2.4 x 10^7 | ~9.5 x 10^7 | ~2.1 x 10^8 |
|**Datastruct Size** | 63MB       | 590MB       | 1.5GB       | 2.5 GB      |
| Runtime Standard   |14.2s [67k] | 11.7m [33k] | 57.7m [27k] | 139m [25k]  |
| Runtime TokuDB     |18.2s [52k] |             |             | 128m [27k]  |
| Runtime 1 thread   |18.9s [50k] | 8.6m [46k]  | 74.2m [21k] | 167m [21k]  |
| Runtime 2 threads  |26.6s [30k] | 6.6m [60k]  | 48.0m [33k] | 117m [30k]  |
| Runtime 4 threads  |114s [8k]   | 7.3m [54k]  | 21.3m [74k] | 89.0m [39k] |
| Runtime 8 threads  |134s [7k]   |             | 21.3m [74k] | 72.5m [48k] |
| Runtime 16 threads |154s [6k]   |             |             | 85.7m [41k] |

## Threshold Size vs Threads
15000 nodes, 2.1x10^8 edge updates, with data structure size of 2.5GB
| Threads  | tau=5000  | tau=10000 | tau=20000 |
|----------|-----------|-----------|-----------|
| 1        |160m [22k] |168m [21k] | 183m [19k]|
| 2        |91m [38k]  |114m [31k] | 137m [25k]|
| 4        |45m [78k]  |77m  [45k] | 123m [28k]|
| 8        |45m [78k]  |71m  [49k] | 141m [25k]|
| 16       |49m [71k]  |83m  [42k] | 113m [31k]|

This is interesting. I expected it to perform better with a larger threshold not a smaller one. My reasoning was that a larger threshold meant each thread could spend longer working on batch_update and relatively less on querying from toku. However, perhaps this makes sense as a more aggressive threshold means that the tree is generally smaller and therefore we will suffer less from the deletes/queries and their locking issues. This is because each of these operations will have a lower amortized cost with a smaller tree size.

## Issues
- When inserting with multiple threads occasionally some updates are processed twice. Not yet sure if this is a toku issue or a GraphWorker issue.
- In the last half or quarter of the process the insertion threads are very stagnant (less than 50% initialization) this gets worse as the number of threads increase. This shouldn't be happening unless my code is very wrong or there is something weird happening with Toku. Not sure yet.
- This workload is **bad for TokuDB** because we are querying for everything in the tree by the time the process ends. This is not what toku is optimized for. Though this is a problem even without multithreading, but perhaps multi-thread exacerbates this.

### Investigation Via Flamegraphs
FlameGraphs generated running upon 5000 nodes with 8 threads to determine what was going on with the performance.
#### Without Multithreading
![](https://github.com/Abi1024/StreamingGraphAlgo/blob/master/flamegraphs/nothread.png?raw=true)
#### Full Runtime Analysis for Multithreaded Setup
![](https://github.com/Abi1024/StreamingGraphAlgo/blob/master/flamegraphs/multi-full.png?raw=true)
#### 60 Seconds: GraphWorkers First Start Working
![](https://github.com/Abi1024/StreamingGraphAlgo/blob/master/flamegraphs/multi-beg.png?raw=true)
#### 60 Seconds: Near the End, GraphWorkers Only 50% CPU Utilization
![](https://github.com/Abi1024/StreamingGraphAlgo/blob/master/flamegraphs/multi-end.png?raw=true)

#### What this Tells Us
We can see that the issue with performance, especially with a large number of threads, is that there is a lot of waiting for locks or other events. This is represented by the `swapper` task in linux and is visible as an increasing portion of the runtime in the above flame-graphs.

### Other Ideas
- Mutexes vs spinlocks vs condition variables. Some online resources say mutex will handle high contention better and will be more performant even on small critical regions.
- Two threads for insertion so we can move results of queries to a buffer (insertion to sketch is long part) (nah)
- Sketch level parallelism
 