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