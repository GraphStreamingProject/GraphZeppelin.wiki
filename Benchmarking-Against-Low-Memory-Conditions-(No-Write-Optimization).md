Ran against naive Kruskal's, NetworkX and our implementation of connected components on graphs with density n^1.5
Time is measured in wall-clock seconds.
### No memory restrictions
|n       |Naive |NetworkX   |Streaming    |
|--------|------|-----------|-------------|
|10^3    |      |1          |183    (100K)|
|5*10^3  |      |61   (1.5G)|             |
|10^4    |      |267  (6.1G)|30000+ (2.3G)|
|10^5

### 1GB restriction
|n       |Naive |NetworkX   |Streaming  |
|--------|------|-----------|-----------|
|10^3
|5*10^3  |      |1561
|10^4    |      |
|10^5