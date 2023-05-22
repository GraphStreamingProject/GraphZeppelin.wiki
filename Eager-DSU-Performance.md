# Single node experiment:

![DSU insertion timing](https://github.com/GraphStreamingProject/GraphZeppelin/assets/55612412/11f140cf-7364-495e-a7b9-c2e1751aeac8)

Number&nbsp;of&nbsp;inserter&nbsp;threads | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 | 40
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
No DSU | 35374880 | 70004800 | 104275600 | 137858400 | 168606000 | 198034800 | 218370200 | 243292400 | 266096600 | 285490400 | 302246400 | 324079000 | 344345600 | 363113800 | 376177000 | 393925200 | 409724400 | 423090400 | 436282200 | 448876200 | 459294800 | 460932400 | 462530400 | 465428600 | 467650000 | 469927800 | 470186200 | 475184400 | 473712400 | 457707000 | 476695400 | 457316000 | 477496600 | 434054400 | 413561600 | 345615200 | 256282220 | 111943400 | 109842000 | 107281000
DSU valid | 6117308 | 9254772 | 12067300 | 14859940 | 17770680 | 20650060 | 23440540 | 26095440 | 28634200 | 31086700 | 33779900 | 36289500 | 38552680 | 41295860 | 44101120 | 46268480 | 48376760 | 50692060 | 53389580 | 55957240 | 58734660 | 60972480 | 63204440 | 65398440 | 67804040 | 70045640 | 72403840 | 74347180 | 76612440 | 78867360 | 80881580 | 82984800 | 85514080 | 87451580 | 84341420 | 90794340 | 87591840 | 91962600 | 87738400 | 96973420
DSU invalid | 34524860 | 68441880 | 102363200 | 134256400 | 166639800 | 195613800 | 213059200 | 239084400 | 260816000 | 282286800 | 299494200 | 317056800 | 338987400 | 357418800 | 372663600 | 385489200 | 403859800 | 417269800 | 430316600 | 442399000 | 454540400 | 455975400 | 458286400 | 460756400 | 463784800 | 464524600 | 466869200 | 468599800 | 470285000 | 435405000 | 472140400 | 476069800 | 474410200 | 442761200 | 475299200 | 348776400 | 342306800 | 404027800 | 271682600 | 303406620
Only Spanning Forest Hashset Lookup | 10357400 | 19069200 | 32302600 | 40852800 | 53775200 | 54059300 | 64197400 | 68752000 | 72151600 | 79767200 | 89751000 | 92341400 | 98974100 | 103427000 | 108896000 | 110873000 | 117449000 | 127834000 | 125816000 | 135100000 | 149872000 | 153756000 | 154668000 | 163527000 | 170650000 | 178599000 | 180686000 | 195602000 | 190283000 | 208770000 | 207809000 | 219171000 | 218175000 | 218888000 | 227496000 | 237624000 | 231539000 | 238097000 | 240217000 | 239894000 | 241004000 | 243681000 | 246475000 | 259231000 | 245869000 | 252454000 | 254045000 | 254604000 | 255332000 | 262751000

# Full cluster experiment:

Used 20 inserter threads with 80 distributed workers (c5.4xlarge) for a total of 1280 distributed threads. 
 - Inserter threads are responsible for buffering updates in the cache tree and updating the 
 - Distributed threads process batches of updates to produce sketch updates

Insert only stream: bottlenecked on main node, 47.4521 million updates per second.

Full kron17 stream: bottlenecked on workers, 133.788 million updates per second.

No dsu on kron17 stream: bottlenecked on workers, 148.13 million updates per second.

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
