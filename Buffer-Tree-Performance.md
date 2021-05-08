# Performance of graph streaming with Buffer-Tree

## 05/05/2021 Performance numbers
Performance numbers using pthread for the graph workers and without any sketch level parallelism.

|Nodes               | 1000       | 5000        | 10000       | 15000       |
|--------------------|------------|-------------|-------------|-------------|
|**Edge Updates**    | 10^6       | ~2.4 x 10^7 | ~9.5 x 10^7 | ~2.1 x 10^8 |
|**Datastruct Size** | 63MB       | 590MB       | 1.5GB       | 2.5 GB      |
| Runtime Standard   |13.5s [74k] | TODO | TODO | TODO |
| Runtime FBT +1     |5.2s [191k] | TODO | TODO | TODO |
| Runtime FBT +2     |2.9s [342k] | TODO | TODO | TODO |
| Runtime FBT +4     | TODO | TODO | TODO | TODO |
| Runtime FBT +8     | TODO | TODO | TODO | TODO |
| Runtime FBT +16    | TODO | TODO | TODO | TODO |

# Buffer-Tree Ingestion Rates
These numbers are from raw ingestion into the buffer tree without any sort of graph streaming work being done

## 05/08/2021 Fully Synchronous
| Nodes | Branch Factor | Buffer Size | Number of Updates | Runtime [rate /s] |
|-------|---------------|-------------|-------------------|-------------------|
| 512   | 4             | 1 MB        | 33.5 million      |                   |
| 512   | 16            | 1 MB        | 33.5 million      |                   |
| 1024  | 16            | 2 MB        | 268 million       |                   |

