# Results Without Memory Limitation
Full Memory of Lab Computer (32GB) -- Total Runtime including setup, ingestion, and verification (setup and verification should be equal for both).  
Runtimes averaged across 5 executions.  
Size of Sketch calculated as log(n^2)^2 * 16. We assume log(n) sketches. (I am not sure this is correct because I'm seeing ~a hundred MB as the memory usage when running the experiments... although there could be other factors).

|Number of Nodes| Length of Stream| Combined Size of Sketches|No WODS (xor)|Toku (xor)|Relative Difference|
|---------------|-----------------|--------------------------|-------------|----------|-------------------|
|1000           |949,037          | 64 KB                    | 2m 24.4s    | 1m 33.8s | 65.1%             |
|2000           |3,798,088        | 85 KB                    | 13m 1.6s    | 8m 4.2   | 61.9%             |
|3000           |8,547,139        | 99 KB                    | 23m 17s     | 13m 39.8s| 58.7%             |

## Comments
As we can see the performance of Toku relative to the standard implementation is improving as the number of nodes and the length of the stream increases.

### Possible Causes
The benefit is definitely a result of the batched update but this can come from a few places.
* Locality - more stuff fits in caches.
* Hash Functions - Batching the updates means fewer hash function calls
* etc?

With such a limited graph size and large memory, these results don't tell us much about the write optimization benefits. Rather, they indicate that simply buffering insertions has a positive impact on performance (the toku cache is large enough to hold all of the updates).

# Results With Limited Memory (100MB?)
TODO