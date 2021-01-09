# Connected Components Test Suite
We will use `GTgraph` to generate small (N < 10e5) random graphs for correctness tests and some experimental tests. Currently, we are generating graphs using `GTgraph-random`, an implementation of Erdos-Renyi graph generators.
**Can we generate adversarial graphs to demonstrate our algo's superiority?**
### Correctness Tests
* Verify cut samples are valid (i.e. the edges exist) the vast majority, if not all the time [DONE]
* Verify correctness on small generated graphs [DONE]
* Verify correctness on a massive generated graph to test handling of values near the numerical limit

### Experimental Tests
* Determine the rate of invalid cut samples and the respective rates of type I and II errors
* Determine the RTE/WA rate on many small generated graphs
* Benchmark memory usage against a naive connected-components implementation on small generated graphs
* Benchmark against massive graphs with simulated insert/delete streams
* Find the largest size of graph we can process with this algo (that we can't with a naive algo)
* Benchmark against other external-memory MST implementations