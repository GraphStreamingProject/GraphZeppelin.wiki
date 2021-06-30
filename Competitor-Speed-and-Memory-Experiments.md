16 GB RAM restriction experiments using Tyler's read buffering (buffer size 10^6) and batch size 10^6.

## Aspen

|Input Stream|RES (GiB)|SWAP (GiB)|Overall Throughput (updates / second)|Total Ingestion Time (seconds)|Total Runtime (seconds)|
|-|-|-|-|-|-|
|kron13|2.4|0|3.41272e+06|6.43542|6.45255|
|kron15|2.8|0|3.19362e+06|92.6225|92.7011|
|kron16|4.1|0|2.99069e+06|372.126|372.44|
|kron17|7.3|0|2.91467e+06|1532.25|1533.1|
|kron18|16.9|13.5|303291|58916.7|59369.1|

## Terrace

|Input Stream|RES (GiB)|SWAP (GiB)|Overall Throughput (updates / second)|Total Ingestion Time (seconds)|Total Runtime (seconds)|
|-|-|-|-|-|-|
|kron13|0.577|0|141012|155.748|155.807|
|kron15|6.0|0|135892|2176.73|2177.15|
|kron16|
|kron17||||||
|kron18||||||






