Currently, the biggest bottleneck is sketch merging.
The question is whether this is due to dsu synchronization, or just raw sketch merging cost

```
Inter-|   Receive                                                |  Transmit
 face |bytes    packets errs drop fifo frame compressed multicast|bytes    packets errs drop fifo colls carrier compressed
    lo:  993136    1054    0    0    0     0          0         0   993136    1054    0    0    0     0       0          0
  eth0: 837842992 15951524    0    0    0     0          0         0 6521614473 17997312    0    0    0     0       0          0
Procesing 21474508 updates took 108.622 seconds, 197700 per second
Connected Components algorithm took 5.12675 and found 1 CC
Query: 0.542
DSU Merge: 0.012
Sketch Merge: 3.283
Query: 0.002
DSU Merge: 0.002
Sketch Merge: 1.01
Query: 0
DSU Merge: 0
Sketch Merge: 0.158
Query: 0
DSU Merge: 0
Sketch Merge: 0.031
Query: 0
DSU Merge: 0
Sketch Merge: 0.015
Query: 0
DSU Merge: 0
Sketch Merge: 0.013
Query: 0
DSU Merge: 0
Sketch Merge: 0.011
```