We need to decide which distributed framework to target since there may be issues with us using Spark.  Add details about different options (including what we know about Spark) here.


Notes on integrating C++ code into PySpark
https://www.slideshare.net/databricks/integrating-existing-c-libraries-into-pyspark-with-esther-kundin
- People have done it before
- This guide might be helpful
- There are some performance considerations - they recommend not keeping state in the C++ code?  Am I misinterpreting that?
- seems like a fair bit of added complexity.  Though I'm not sure how much.

Another tutorial on using C++ with Spark.  At a quick glance this one seems simpler.
https://medium.com/@thomaspt748/integrate-c-c-libraries-dll-so-into-apache-spark-scala-in-hadoop-cluster-56cdb26e15ea

Thrill - a C++ native distributed big data framework
https://github.com/thrill/thrill
- C++ native should make integration much easier
- far less used than Spark, not an industry standard
- EXPERIMENTAL

Apache Spark
- Built on top of Hadoop, requires knowledge and understanding of Hadoop
- Widely used in industry and lots of functionality/features
- Only available in Java/Scala/Python

Open MPI
- Available in C/C++
- API forces user to handle inter-process communication

Map Reduce for C/C++ framework on Hadoop
- GitHub repo for the code: https://github.com/google/mr4c
- Article written about it: https://gigaom.com/2015/02/18/google-open-sources-a-mapreduce-framework-for-c/
- It hasn't been updated for awhile. Could be complete, could be deprecated.
- Spark is known to run faster than MapReduce?