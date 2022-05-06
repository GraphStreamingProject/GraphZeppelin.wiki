The first experiment was on the Kron17 stream with 1000 queries throughout the stream.
The DSU was never valid during any of the queries.
Each connected component query was increased from 0.32 to 0.39 seconds.
Ingestion rate was lowered from 3.57 to 2.95 million updates per second.
The flush times remained about the same, at about 0.95 seconds.

The second experiment was on the first 1/10th of the Kron17 stream with 40000 queries.
The DSU was used 39137/40000 times.
Each connected component query using a valid DSU reduces the query time from 0.35 to 0.019 seconds.
Each connected component query rebuilding the DSU increases the query time from 0.35 to 0.40 seconds.
The ingestion timings are a bit weird to interpret, since each time the DSU is valid during a query, we don't have to flush the buffers.
When the DSU is valid, the ingestion time is lowered from 0.11 seconds to 0.005 seconds due to not needing to flush the buffers.
When the DSU isn't valid, the buffers are more full than if the eager DSU optimization isn't used, so its flush time (and therefore the ingestion time) is around 0.7 to 0.9 seconds.
This 0.9 seconds figure matches up with the first experiment, so I guess using the eager DSU allows the buffers to fill up and be used more effectively rather than being constantly flushed.
The overall ingestion rate numbers are really low, but they increased from 96 to 523 thousand updates per second.
I guess querying this frequently will drop the ingestion rates really drastically?