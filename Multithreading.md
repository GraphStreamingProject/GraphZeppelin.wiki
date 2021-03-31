# Super-node level Parallelism

With 5000 nodes, 23 million updates, etc.
* Do not trust these numbers. They are almost certainly wrong. The trend is the important part.

| Type          | Runtime (min) |
|---------------|---------------|
| Standard      | 11.75         |
|Toku (no multi)| 26.88         |
| 1 thread      | 25.76         |
| 2 threads     | 14.99         |
| 4 threads     | 9.86          |
| 8 threads     | 7.52          |
| 16 threads    | 7.67          |

### Flat-line at 16
Because of max number of concurrent Toku queries and maybe other issues which I don't know about. Will require some more investigation but I do believe that it will not be an issue with the buffer tree.
#### Other Ideas
- Two threads for insertion so we can move results of queries to a buffer (insertion to sketch is long part)
 