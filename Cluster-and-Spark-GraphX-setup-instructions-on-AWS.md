Instructions for setting up AWS cluster and executing Spark/GraphX algorithms on the cluster.

Navigate to EMR
## Crating the cluster
* Create Cluster

* Change Release to emr 6.5.0 (most updated one)

* Select Spark

* Select instance types. For now, m5.xlarge.

* Choose EC2 key pair EMR (real)

* Modify the master's security policy to allow inbound traffic. This needs to be done once per IP.
see https://www.oreilly.com/content/how-do-i-connect-to-my-amazon-elastic-mapreduce-emr-cluster-with-ssh/
  * Click on Summary Tab
  * Click on Security Group 
  * Click On Master's security group
  * Edit inbound rules
  * Add rules -> SSH -> My Ip -> Save


* Similarly, the Core nodes should allow SSH from the master's security group. This is also set, but similar instructions apply.

* scp the .pem key file into the master node

* ensure the ssh agent is running. `eval ssh-agent`

* chmod 400 'key file name'

* ssh-add 'key file name'

