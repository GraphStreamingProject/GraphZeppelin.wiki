Ran against naive Kruskal's, NetworkX and our implementation of connected components on graphs with density n^1.5
Time is measured in wall-clock seconds.
### No memory restrictions
|n       |Naive |NetworkX   |Streaming    |
|--------|------|-----------|-------------|
|10^4    |      |1          |183    (100K)|
|10^5    |      |107    (6G)|30000+ (2.3G)|
|10^6

### 20MB restriction
|n       |Naive |NetworkX   |Streaming  |
|--------|------|-----------|-----------|
|10^4
|10^5
|10^6