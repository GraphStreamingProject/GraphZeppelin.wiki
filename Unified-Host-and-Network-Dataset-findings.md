So far I've looked at a sample of the whole dataset. The whole dataset is very big, I'm not sure exactly how big but seems like it could be on the order of terabytes.  https://datasets.trovares.com/cyber/LANL/index.html

The sample I've looked at is about 10GB.<br/>
This is what I've gathered from this sample:<br/>
There are 115949436 total edges.<br/>
Found 115600796 duplicate edges.<br/>
Found 348640 unique edges.<br/>
There are 20027 nodes.<br/>

Results for the whole dataset: <br/>
There are 17882795024 total edges. <br/>
Found 17880111216 duplicate edges. <br/>
Found 2683808 unique edges. <br/>
There are 41584 nodes. <br/>


The original dataset is given as a directed graph where (u,v) means u sends some packets to v, but we can discard the direction of each edge to get a undirected graph where (u,v) means u/v send packets to each other.

Duplicate edge is an edge between (u,v) such that there is another edge that is also between (u,v).
Unique edge is an edge that is not a duplicate edge.

Currently in the process of making a script that downloads the whole dataset bit by bit and process this graph accordingly. If the dataset is as large as I suspect, this could take several days just to run. 