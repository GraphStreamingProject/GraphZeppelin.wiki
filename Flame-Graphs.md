# Flame Graphs with Full Memory
open image in new tab to click around in the graph -- (not working right now for some reason... you can click locally though)
### Standard Experiment
![](https://raw.githubusercontent.com/Abi1024/StreamingGraphAlgo/c279831db0e6ed1630a687fbdfcc8a7e0e28b34d/flamegraphs/experiment.svg)

### TokuDB 
![](https://raw.githubusercontent.com/Abi1024/StreamingGraphAlgo/c279831db0e6ed1630a687fbdfcc8a7e0e28b34d/flamegraphs/toku_experiment.svg)

### Flame Graphs Website
[My Source](http://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html#Examples)

Specifically the commands I used to monitor the cpu activity on the system were:  
`perf record -F 99 -a -g -- [command (ie ./experiment or sleep)]`   
`perf script | ./stackcollapse-perf.pl > out.perf-folded`  
`./flamegraph.pl out.perf-folded > perf-kernel.svg`

This records activity across the entire system while the command is running. Therefore we can record for a time window. Ie 60 seconds using sleep.