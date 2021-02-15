Ran against naive Kruskal's, NetworkX and our implementation of connected components on graphs with density n^2*0.95
Time is measured in wall-clock seconds.
### No memory restrictions
|n       |Naive |NetworkX   |Streaming    |
|--------|------|-----------|-------------|
|10^3    |      |1          |183    (100K)|
|5*10^3  |      |61   (1.5G)|             |
|6*10^3  |      |91   (2.9G)|             |
|7*10^3  |      |126  (3.6G)|             |
|10^4    |      |267  (6.1G)|30000+ (2.3G)|
|10^5

### 1GB restriction
|n       |Naive |NetworkX   |Streaming  |
|--------|------|-----------|-----------|
|10^3
|5*10^3  |      |26m 1s
|6*10^3  |      |51m 53s    |             |
|7*10^3  |      |12h+   (^C)|             |
|10^4    |      |28h+   (^C)|
|10^5    |      |