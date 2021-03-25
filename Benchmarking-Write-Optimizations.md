# Results Without Memory Limitation
Full Memory of Lab Computer (32GB) -- Total Runtime including setup, ingestion, and verification (setup and verification should be equal for both).  
Runtimes averaged across 5 executions for shorter runs and 2 executions for longer ones.  
It is worth noting that for a variety of reasons TokuDB is a lower bound for the benefits we would see from something like a buffer tree.  
Total size of data structure is calculated as 64 * log(n)^3 * n. (This seems to match with what the Machine is reporting)

## No Hash Improvement
|Number of Nodes| Length of Stream| Data-structure Size|No WODS (xor)|Toku (xor)|Relative Difference|
|---------------|-----------------|--------------------|-------------|----------|-------------------|
|1000           |949,037          | 63 MB              | 2m 24.4s    | 1m 33.8s | 65.1%             |
|2000           |3,798,088        | 170 MB             | 13m 1.6s    | 8m 4.2s  | 61.9%             |
|3000           |8,547,139        | 296 MB             | 23m 17s     | 13m 39.8s| 58.7%             |

## Hash Improvement
|Number of Nodes| Length of Stream| Data-structure Size|No WODS (new)|Toku (w/out improve)| Toku (with)|Relative Difference|
|---------------|-----------------|--------------------|-------------|--------------------|------------|-------------------|
|1000           |949,037          | 63 MB              |15.5s        | 41.8s              |     ?      | 269% / ?          |
|5000           |274,400,821      | 590 MB             |16m 42.4s    | 30m 50.7s          |     ?      | 184% / ?          |
|10000          |1,118,796,915    | 1.5 GB             |1hr 27m 27s  | 2hr 34m 32.5s      | 44m 27.5s  | 178% / 50.8%               |

## Comments
As we can see the performance of Toku relative to the standard implementation is improving as the number of nodes and the length of the stream increases.

### Possible Causes
The benefit is definitely a result of the batched update but this can come from a few places.
* Locality - more stuff fits in caches.
* Hash Functions - Batching the updates means fewer hash function calls
* etc?

With such a limited graph size and large memory, these results don't tell us much about the write optimization benefits. Rather, they indicate that simply buffering insertions has a positive impact on performance (the toku cache is large enough to hold all of the updates).

See the [Flamegraphs](https://github.com/Abi1024/StreamingGraphAlgo/wiki/Flame-Graphs) page for a visual representation of the cpu overhead.

# Results With Limited Memory (100MB?)
TODO