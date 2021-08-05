# Aspen
In all subsequent experiments Aspen was built according to the specs of its developers (compiled with g++-7 -fcilkplus with Cilk Plus runtime libraries) and given access to all 48 cores and full memory on the new lab machine.

## Performance evaluation with 1000 update batches, unlimited memory

|Input Stream|Ingestion Speed (# 10^6 updates / sec)|Total Runtime (sec)|
|-|-|-|
|kron_13_fourth|1.64828|10.597|
|kron_15_fourth|1.27607|218.918|
|kron_16_fourth|1.22838|909.619|
|kron_17_fourth|1.20785|3700.27|

## Performance evaluation with 1000 update batches, restricted to 16GB memory

|Input Stream|Ingestion Speed (# 10^6 updates / sec)|Total Runtime (sec)|
|-|-|-|
|kron_13_fourth|1.47915|11.8092|
|kron_15_fourth|1.12393|248.551|
|kron_16_fourth|1.12532|992.933|
|kron_17_fourth|1.07073|4174.12|

## How does Aspen's performance respond to changes in batch size?

On the kron_13_fourth stream:

|Batch Size (# updates)|Ingestion Speed (# 10^6 updates / sec)| Total Runtime (sec)|
|-|-|-|
|10^3|1.64084|10.645|
|10^4|2.68386|6.51|
|10^5|3.07802|5.676|
|10^6|3.4112|5.122|
|10^7|3.42795|5.099|



# Benchmarking Against Low Memory Conditions (No Write Optimization)

Ran against naive Kruskal's, NetworkX and our implementation of connected components on graphs with density n^2*0.95
Time is measured in wall-clock seconds.
### No memory restrictions
|n       |Naive |NetworkX       |Streaming    |
|--------|------|---------------|-------------|
|10^3    |      |1s             |183    (100K)|
|5*10^3  |      |61       (1.5G)|             |
|6*10^3  |      |1m 31s   (2.9G)|             |
|7*10^3  |      |2m 6s    (3.6G)|             |
|10^4    |      |4m 58s   (6.1G)|30000+ (2.3G)|
|1.1*10^4|      |6m 4s    (7.1G)|             |
|1.2*10^4|      |7m 24s  (11.8G)|             |
|1.3*10^4|      |8m 43s  (13.1G)|             |
|1.4*10^4|      |10m 9s  (14.7G)|             |
|1.5*10^4|      |11m 50s (16.2G)|             |
|1.6*10^4|      |13m 29s (17.8G)|
|2*10^4  |      | (21.9G)

### 1GB restriction
|n       |Naive |NetworkX   |Streaming  |
|--------|------|-----------|-----------|
|10^3
|5*10^3  |      |26m 1s
|6*10^3  |      |51m 53s    |             |
|7*10^3  |      |12h+   (^C)|             |
|10^4    |      |28h+   (^C)|
|10^5    |      |

### 8GB restriction
|n       |Naive |NetworkX   |Streaming  |
|--------|------|-----------|-----------|
|1.2*10^4|      |1h 15m 44s |             |
|1.3*10^4|      |1h 27m 22s |             |
|1.4*10^4|      |2h 10m 20s |             |
|1.5*10^4|      |5h 4m 12s  |
|1.6*10^4|      |10h 46m 47s*|
|10^5    |      |

*: Dubious, since the program did not terminate on its own, but still gave output that signaled the end of execution.


# Bipartiteness Reduction

Values in tables are numbers averaged over 10 trials (different graphs). In each experiment we profile ingestion and algorithm execution (this is necessary given the way the bipartiteness test reduction to CC must be implemented). For random graph generation: the probability of an edge appearing was set to 0.03, the geometric insertion/removal parameter was set to 0.5, and there is no limit to how many times an edge may appear in the stream. Experiments were conducted on the lab machine.

## Time Profiling

|n|sketch-based CC|bipartiteness reduction|BGL `is_bipartite()`|
|-|-|-|-|
|500|50|264|1.2|
|750|173|779.8|2.9|
|1000|332.5|1391.7|5.5|
|1250|667.9|2584.7|8|
|1500|1041.6|3935.9|13.9|
|1750|1439.6|5341.5|17|
|2000|1895.9|6971.4|28.3|
|2250|2812.5|10074|34.4|
|2500|3492.5|12402.5|41.1|
|2750|4248.3|15011.1|49.1|
|3000|5392|18781.4|59.8|
|3250|6334.3|21999.4|71.8|
|3500|7357|25484.6|87.7|
|3750|8453.8|29244|104.9|
|4000|9622.4|33257.5|117.4|
|4250|12440.7|42065.6|143.4|
|4500|13948.8|47178.1|169.5|
|4750|15566.2|52632.4|195.4|
|5000|17235.3|58344|223.2|


![Time Graph](https://i.imgur.com/1UPaMva.png)

## Memory Profiling

Each entry in table is average peak number of bytes. Data recorded using `valgrind` tool `massif` with the flags `--depth=1` and `--ignore-fn=main` enabled.

### Requested Memory

|n|sketch-based CC|bipartiteness reduction|BGL `is_bipartite()`|
|-|-|-|-|
|500|22269440.0|83413488.0|413521.0|
|750|45939440.0|168471488.0|811405.8|
|1000|61225440.0|224601488.0|1373709.0|
|1250|93391440.0|338251488.0|2198597.8|
|1500|122613440.0|441789488.0|2982961.8|
|1750|143035440.0|515407488.0|3832357.8|
|2000|163457440.0|589025488.0|5116566.6|
|2250|220455440.0|785907488.0|6926131.4|
|2500|244941440.0|873221488.0|8719897.8|
|2750|269427440.0|960535488.0|10233761.0|
|3000|319257440.0|1133097488.0|11682636.2|
|3250|345855440.0|1227515488.0|13144881.8|
|3500|372453440.0|1321933488.0|14737891.4|
|3750|399051440.0|1416351488.0|16751365.0|
|4000|425649440.0|1510769488.0|19643921.8|
|4250|534119440.0|1878547488.0|23607701.8|
|4500|565533440.0|1989045488.0|28013207.4|
|4750|596947440.0|2099543488.0|31976669.8|
|5000|628361440.0|2210041488.0|35195520.2|

![Requested Memory Graph](https://i.imgur.com/2HrFiXT.png)

### Total Memory

|n|sketch-based CC|bipartiteness reduction|BGL `is_bipartite()`|
|-|-|-|-|
|500|22381520.0|83781592.0|485070.4|
|750|46131520.0|169071608.0|964816.0|
|1000|61481536.0|225401640.0|1638487.2|
|1250|93731584.0|339351816.0|2604870.4|
|1500|123021552.0|443110040.0|3557333.6|
|1750|143511536.0|516948104.0|4610290.4|
|2000|164001536.0|590786152.0|6132981.6|
|2250|221139664.0|788031800.0|8215536.8|
|2500|245701680.0|875581832.0|10311092.0|
|2750|270263712.0|963131880.0|12146176.0|
|3000|320170000.0|1135931224.0|13953377.6|
|3250|346844016.0|1230585288.0|15796678.4|
|3500|373518000.0|1325239384.0|17802533.6|
|3750|400191984.0|1419893608.0|20267727.2|
|4000|426866064.0|1514547688.0|23637584.8|
|4250|535479584.0|1882900600.0|28105636.8|
|4500|566973616.0|1993654728.0|33043212.8|
|4750|598467600.0|2104408152.0|37566742.4|
|5000|629961616.0|2215162056.0|41363148.0|

![Total Memory Graph](https://i.imgur.com/AsmjUGO.png)

# Buffer Tree Performance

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

