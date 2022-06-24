Current update speed, 1-40 inserter threads: [35374880.0, 70004800.0, 104275600.0, 137858400.0, 168606000.0, 198034800.0, 218370200.0, 243292400.0, 266096600.0, 285490400.0, 302246400.0, 324079000.0, 344345600.0, 363113800.0, 376177000.0, 393925200.0, 409724400.0, 423090400.0, 436282200.0, 448876200.0, 459294800.0, 460932400.0, 462530400.0, 465428600.0, 467650000.0, 469927800.0, 470186200.0, 475184400.0, 473712400.0, 457707000.0, 476695400.0, 457316000.0, 477496600.0, 434054400.0, 413561600.0, 345615200.0, 256282220.0, 111943400.0, 109842000.0, 107281000.0]
![image](https://user-images.githubusercontent.com/55612412/175719601-b2c84008-a244-4aa9-8f0a-ab76f9e8238c.png)

Eager DSU update speed, 1-40 inserter threads: [6117308.0, 9254772.0, 12067300.0, 14859940.0, 17770680.0, 20650060.0, 23440540.0, 26095440.0, 28634200.0, 31086700.0, 33779900.0, 36289500.0, 38552680.0, 41295860.0, 44101120.0, 46268480.0, 48376760.0, 50692060.0, 53389580.0, 55957240.0, 58734660.0, 60972480.0, 63204440.0, 65398440.0, 67804040.0, 70045640.0, 72403840.0, 74347180.0, 76612440.0, 78867360.0, 80881580.0, 82984800.0, 85514080.0, 87451580.0, 84341420.0, 90794340.0, 87591840.0, 91962600.0, 87738400.0, 96973420.0]
![image](https://user-images.githubusercontent.com/55612412/172063457-628ace59-40c5-46b7-bb56-a9b7685bd216.png)

# Previous single threaded experiment data:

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

