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
