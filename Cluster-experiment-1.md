Testing the cluster on a simple word count Apache Spark program. <br>
Input size: 600MB<br>

4 worker nodes: <br>
--- 166.97850894927979 seconds --- <br>
--- 163.22055530548096 seconds --- <br>
--- 164.37560272216797 seconds ---<br>
--- 171.68829035758972 seconds ---<br>

3 worker nodes:<br>
--- 187.09018564224243 seconds ---<br>
--- 184.9761152267456 seconds ---<br>
--- 188.4610195159912 seconds ---<br>

2 worker nodes:<br>
--- 361.66504549980164 seconds ---<br>
--- 362.92039012908936 seconds ---<br>
--- 361.94735503196716 seconds ---<br>

1 worker nodes:<br>
--- 1067.6949362754822 seconds ---<br>
--- 1059.5218110084534 seconds ---<br>
--- 1053.6695115566254 seconds ---<br>

0 node:<br>
--- 2056.108319759369 seconds ---<br>
--- 2004.2446208000183 seconds ---<br>
--- 2048.037629365921 seconds ---<br>

34 worker nodes: ---<br>
--- 84.35914134979248 seconds --- ---<br>
--- 82.6325478553772 seconds --- ---<br>
--- 80.98088264465332 seconds --- ---<br>

GraphX by default works for Scala only. There is a Python wrapper for GraphFrames which is what I'm using. I was able to run their connected components algorithm on the facebook friends graph sample that they have, but this was done locally (not on the cluster). 

1) Use spark-submit instead of pyspark so I can run it on the cluster. (Could use advice from Tyler but can do this myself if he's busy)
2) Set up a Hadoop file system on the cluster. (Need some advice from Tyler)
3) Modify the ansible playbook so the workers can downgrade scala/spark version themselves. Almost done with this.
4) Figure out how to load our own input graphs into the algorithm. (Evan might have some suggestions on this).
5) Get the final datasets from Ahmed onto the cluster and test GraphX on it. How big are the datasets? The master node of the cluster only has 350GB of storage and each worker has 30GB. I do not know if HDFS allows us to "spread" a large dataset across all the nodes.
6) Make it so we can vary the number of nodes. There should be a way to do this efficiently/elegantly with spark-submit, but if not we can just use ansible.
