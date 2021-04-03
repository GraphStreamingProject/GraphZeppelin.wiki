# Super-node level Parallelism

## Description
Jobs are placed into a queue by TokuDB and taken out of the queue by GraphWorkers. These workers query Toku for the associated graph updates and then they call batch_update with these updates as input. The only locking is around the queue. We attempt to assert that a node is never within the queue more than once (This may not be successful, still investigating. There are discrepancies between the update counts).

## Experimental Results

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

## Issues
- When inserting with multiple threads fewer updates then expected are processed (something wrong with locking etc).
- In the last half or quarter of the process the insertion threads are very stagnant (less than 50% initialization) this gets worse as the number of threads increase. This shouldn't be happening unless my code is very wrong or there is something weird happening with Toku. Not sure yet.
- This workload is **bad for TokuDB** because we are querying for everything in the tree by the time the process ends. This is not what toku is optimized for. Though this is a problem even without multithreading, but perhaps multi-thread exacerbates this.

### Investigation Via Flamegraphs
#### Without Multithreading
![](https://raw.githubusercontent.com/Abi1024/StreamingGraphAlgo/92afa70d23419db08cbf369d79dc60a25c4544d6/flamegraphs/nothread.svg)
#### Full Runtime Analysis for Multithreaded Setup
![](https://raw.githubusercontent.com/Abi1024/StreamingGraphAlgo/92afa70d23419db08cbf369d79dc60a25c4544d6/flamegraphs/multi-full.svg)
#### 60 Seconds: GraphWorkers First Start Working
![](https://raw.githubusercontent.com/Abi1024/StreamingGraphAlgo/92afa70d23419db08cbf369d79dc60a25c4544d6/flamegraphs/multi-beg.svg)
#### 60 Seconds: Near the End, GraphWorkers Only 50% CPU Utilization
![](https://raw.githubusercontent.com/Abi1024/StreamingGraphAlgo/92afa70d23419db08cbf369d79dc60a25c4544d6/flamegraphs/multi-end.svg)

#### What this Tells Us

### Other Ideas
- Mutexes vs spinlocks vs condition variables. Some online resources say mutex will handle high contention better and will be more performant even on small critical regions.
- Two threads for insertion so we can move results of queries to a buffer (insertion to sketch is long part) (nah)
- Sketch level parallelism
 