Instructions for setting up AWS cluster and executing Spark/GraphX algorithms on the cluster.

Navigate to EMR
## Crating the cluster
* Create Cluster

* Change Release to emr 6.5.0 (most updated one)

* Select Spark

* Select instance types. For now, m5.xlarge.

* Choose EC2 key pair EMR (real)

* Launch the cluster

* Modify the master's security policy to allow inbound traffic. This needs to be done once per IP.
see https://www.oreilly.com/content/how-do-i-connect-to-my-amazon-elastic-mapreduce-emr-cluster-with-ssh/
  * Click on Summary Tab
  * Click on Security Group 
  * Click On Master's security group
  * Edit inbound rules
  * Add rules -> SSH -> My Ip -> Save

* Similarly, the Core nodes should allow SSH from the master's security group. This is also set, but similar instructions apply.

* Ensure you can ssh into the master node from the public ip. If using putty, you need to convert the pem key to .ppk. See link above or google.

* scp the .pem key file into the master node. You'll need to use the .ppk file as when sshing in.

* ensure the ssh agent is running. ``eval `ssh-agent` ``

* `chmod 400 'key file name'`

* `ssh-add 'key file name'`

* Install ansible. `sudo amazon-linux-extras install ansible2`

* Generate a hosts file for ansible. automation pending.

* cd /usr/lib/spark/sbin

* sudo ./start-master.sh

* get the connection string for spark from /var/log/spark/ `spark://'connection string'`

* Install spark (with ansible) from https://www.apache.org/dyn/closer.lua/spark/spark-3.2.1/spark-3.2.1-bin-hadoop3.2.tgz

* TODO: unzip spark

* Use ansible to automate: `./start-worker.sh spark://'connection string'`
