# Performance of graph streaming with Buffer-Tree

### 05/08/2021 Performance numbers
Performance numbers using pthread for the graph workers and without any sketch level parallelism.  
Runtime given is seconds (s) or minutes (m). Number within brackets is average updates per second (k is thousand, m is million).

|Nodes               | 1000       | 5000        | 10000       | 15000       |
|--------------------|------------|-------------|-------------|-------------|
|**Edge Updates**    | 10^6       | ~2.4 x 10^7 | ~9.5 x 10^7 | ~2.1 x 10^8 |
|**Datastruct Size** | 63MB       | 590MB       | 1.5GB       | 2.5 GB      |
| Runtime Standard   |13.5s [74k] |11.6m [34k]  | 57.4m [28k] | 138m [25k]  |
| Runtime FBT +1     |5.2s [191k] | 3.5m [112k] | 16.6m [95k] | 40.1m [87k] |
| Runtime FBT +2     |2.9s [342k] | 1.9m [206k] | 9.2m [172k] | 22.6m [154k]|
| Runtime FBT +4     |1.7s [578k] | 1.1m [353k] | 5.4m [292k] | 13.8m [253k]|
| Runtime FBT +8     |1.1s [903k] | 41s  [584k] | 3.3m [467k] |  9.1m [386k]|
| Runtime FBT +16    |0.9s [1.1m] | 31s  [773k] | 2.6m [614k] |  7.4m [470k]|

# Buffer-Tree Ingestion Rates
These numbers are from raw ingestion into the buffer tree without any sort of graph streaming work being done

### 05/08/2021 Fully Synchronous
| Nodes | Branch Factor | Buffer Size | Number of Updates | Runtime [rate /s] |
|-------|---------------|-------------|-------------------|-------------------|
| 512   | 4             | 1 MB        | 33.5 million      |  2.6s [12.9m]     |
| 512   | 16            | 1 MB        | 33.5 million      |  1.7s [19.5m]     |
| 1024  | 16            | 2 MB        | 268 million       | 15.6s [17.2m]     |

