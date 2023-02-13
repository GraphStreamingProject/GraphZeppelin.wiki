Currently, the biggest bottleneck is sketch merging.
The question is whether this is due to dsu synchronization, or just raw sketch merging cost

When increasing the number of sketch nodes, query time goes up. Points towards synchronization bottleneck
```
==> delta_1_sk1 <==
Procesing 21474508 updates took 224.147 seconds, 95805.3 per second
Connected Components algorithm took 4.67538 and found 1 CC
Query: 0.429
DSU Merge: 0.014
Sketch Merge: 3.219
Query: 0.002
DSU Merge: 0.002
Sketch Merge: 0.755
Query: 0
DSU Merge: 0
Sketch Merge: 0.166
Query: 0
DSU Merge: 0
Sketch Merge: 0.029
Query: 0
DSU Merge: 0
Sketch Merge: 0.011
Query: 0
DSU Merge: 0
Sketch Merge: 0.003
Inter-|   Receive                                                |  Transmit
 face |bytes    packets errs drop fifo frame compressed multicast|bytes    packets errs drop fifo colls carrier compressed
    lo: 1916030    1722    0    0    0     0          0         0  1916030    1722    0    0    0     0       0          0
  eth0: 107059889 1965984    0    0    0     0          0         0 2902306523 3883725    0    0    0     0       0          0

==> delta_1_sk2 <==
Procesing 21474508 updates took 209.434 seconds, 102536 per second
Connected Components algorithm took 4.61487 and found 1 CC
Query: 0.494
DSU Merge: 0.015
Sketch Merge: 3.092
Query: 0.002
DSU Merge: 0.002
Sketch Merge: 0.726
Query: 0
DSU Merge: 0
Sketch Merge: 0.184
Query: 0
DSU Merge: 0
Sketch Merge: 0.024
Query: 0
DSU Merge: 0
Sketch Merge: 0.01
Query: 0
DSU Merge: 0
Sketch Merge: 0.006
Query: 0
DSU Merge: 0
Sketch Merge: 0.006
Query: 0
DSU Merge: 0
Sketch Merge: 0.005
Inter-|   Receive                                                |  Transmit
 face |bytes    packets errs drop fifo frame compressed multicast|bytes    packets errs drop fifo colls carrier compressed
    lo: 1912942    1686    0    0    0     0          0         0  1912942    1686    0    0    0     0       0          0
  eth0: 55143704 1002559    0    0    0     0          0         0 1468650515 1979167    0    0    0     0       0          0

==> delta_1_sk4 <==
Procesing 21474508 updates took 162.169 seconds, 132420 per second
Connected Components algorithm took 5.23641 and found 1 CC
Query: 0.545
DSU Merge: 0.014
Sketch Merge: 3.299
Query: 0.002
DSU Merge: 0.002
Sketch Merge: 1.089
Query: 0
DSU Merge: 0
Sketch Merge: 0.159
Query: 0
DSU Merge: 0
Sketch Merge: 0.033
Query: 0
DSU Merge: 0
Sketch Merge: 0.017
Query: 0
DSU Merge: 0
Sketch Merge: 0.013
Query: 0
DSU Merge: 0
Sketch Merge: 0.012
Inter-|   Receive                                                |  Transmit
 face |bytes    packets errs drop fifo frame compressed multicast|bytes    packets errs drop fifo colls carrier compressed
    lo: 3833832    3465    0    0    0     0          0         0  3833832    3465    0    0    0     0       0          0
  eth0: 217589270 3895183    0    0    0     0          0         0 5846109363 7703652    0    0    0     0       0          0

==> delta_1_sk8 <==
Procesing 21474508 updates took 128.492 seconds, 167128 per second
Connected Components algorithm took 13.5317 and found 1 CC
Query: 0.314
DSU Merge: 0.014
Sketch Merge: 11.055
Query: 0.003
DSU Merge: 0.002
Sketch Merge: 1.707
Query: 0.001
DSU Merge: 0
Sketch Merge: 0.207
Query: 0
DSU Merge: 0
Sketch Merge: 0.069
Query: 0
DSU Merge: 0
Sketch Merge: 0.037
Query: 0
DSU Merge: 0
Sketch Merge: 0.031
Query: 0
DSU Merge: 0
Sketch Merge: 0.031
Inter-|   Receive                                                |  Transmit
 face |bytes    packets errs drop fifo frame compressed multicast|bytes    packets errs drop fifo colls carrier compressed
    lo: 2880586    2605    0    0    0     0          0         0  2880586    2605    0    0    0     0       0          0
  eth0: 163623158 2924604    0    0    0     0          0         0 4388677656 5778918    0    0    0     0       0          0
```