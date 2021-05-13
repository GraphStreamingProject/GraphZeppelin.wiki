## Improvements in External Memory Connected Components Performance

![graph](https://i.imgur.com/dgeETAj.png)

Each node in the above tree represents a fully external memory (EM) graph processing model (GPM) in which connected components (CC) is implemented. Each directed edge indicates that the destination node GPM demonstrates a CC algorithm which is faster than the CC algorithm implemented in the source node GPM. The requirement for such a demonstration is an experiment comparing the performance of the two algorithms across graphs varying in scale on identical hardware in the same environment. The sources to the studies supporting each edge is provided below in the references section. 

### Things to note

* Although X-Stream is technically not a fully EM GPM, it is included because it is used as a performance milestone for many other fully EM GPMs.
* NXGraph demonstrates it is faster than TurboGraph for real world graphs at most the scale of the Twitter graph (1.47 billion edges), however NXGraph runtime eventually overtakes TurboGraph for larger graphs. This performance superiority on different sized graphs is indicated by the two directed edges between NXGraph and TurboGraph.  
* NXGraph claims speedups over GridGraph and MMap, however these experiments only run a single iteration of PageRank for a single graph.
* Mosaic and Graphene are the first fully EM GPMs which support computations on graphs with 1 trillion edges.
* MOSAIC is the first major GPM to begin exploiting NVMe architecture. GraFBoost follows suit, while CLIP extends optional leveraging of NVMe.
* Graphene excludes preprocessing time from its performance comparison, simply claiming that competitor preprocessing time is "similar or longer"
* CLIP compares itself to MOSAIC on a commodity PC, without the massively-parallel Xeon Phi processors MOSAIC was intended to leverage for its graph computation. The MOSAIC paper contains CPU-only tests which still prove it is superior to GridGraph, however it should be understood that CLIP has only been shown to be superior this CPU-only version of MOSAIC, and that for massive graphs (>256 GB representation size) the full MOSAIC framework may or may not outperform CLIP.
* Though LUMOS does not explicitly implement a CC algorithm, the original paper proves that it performs [label propagation](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.14.3864&rep=rep1&type=pdf) faster than GridGraph. Label Propagation is the basis for most CC algorithms implemented by GPMs, including GridGraph.
* Similarly, V-Part compares BFS instead of CC against GraFBoost, however these similar "traversal" algorithms are essentially just different versions of the aforementioned label propagation and thus exhibit similar runtimes across GPMs.

### Test Graphs

Below are the graph data sets used by some of the most popular GPMs. Most other GPMs evaluate themselves on some subset of these graphs as well.

#### GraphChi (2012)

| Graph Name | # Vertices | # Edges |
|-|-|-|
|live-journal|4.8M|69M|
|netflix|0.5M|99M|
|domain|26M|0.37B|
|twitter-2010|42M|1.5B|
|uk-2007-05|106M|3.7B|
|uk-union|133M|5.4B|
|yahoo-web|1.4B|6.6B|

#### X-Stream (2013)

| Graph Name | # Vertices | # Edges |
|-|-|-|
|netflix|0.5M|0.1B|
|Twitter|41.7M|1.4B|
|Friendster|65.6M|1.8B|
|sk-2005|50.6M|1.9B|
|yahoo-web|1.4B|6.6B|

The netflix graph is bipartite.

#### GridGraph (2015)

| Graph Name | # Vertices | # Edges |
|-|-|-|
|LiveJournal|4.85M|69M|
|Twitter|61.6M|1.47B|
|UK|106M|3.74B|
|Yahoo|1.41B|6.64B|

#### MOSAIC (2016)

| Graph Name | # Vertices | # Edges |
|-|-|-|
|rmat24|16.8M|0.3B|
|twitter|41.6M|1.5B|
|rmat27|134.2M|2.1B|
|uk2007-05|105.8M|3.7B|
|hyperlink14|1.7246B|64.4B|
|rmat-trillion|4.2949B|1T|

Note: **rmat** data sets are synthetic graphs.

### References

The experimental evidence supporting (almost) each edge in the graph may be found in the original publication of its destination node GPM.

* [GraphChi](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-126.pdf) 
* [X-Stream](https://dl.acm.org/doi/abs/10.1145/2517349.2522740)
* [TurboGraph](https://www.site.uottawa.ca/~nat/Courses/csi5387_Winter2014/paper1.pdf)
* [LigraChi-g](https://www.cl.cam.ac.uk/~ey204/teaching/ACS/R244_2019_2020/papers/nguyen_SOSP_2013.pdf)
* [MMap](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4389765/)
* [PrefEdge](https://www.repository.cam.ac.uk/bitstream/handle/1810/280664/systor_accepted_version.pdf?sequence=3)
* [BPP](https://arxiv.org/pdf/1401.2327.pdf)
* [GridGraph](https://www.usenix.org/system/files/conference/atc15/atc15-paper-zhu.pdf)
* [GPSA](https://www.researchgate.net/profile/Hao-Chen-68/publication/307695688_GPSA_A_Graph_Processing_System_with_Actors/links/5bd58a5ea6fdcc3a8daaa63a/GPSA-A-Graph-Processing-System-with-Actors.pdf)
* [PathGraph](https://ieeexplore.ieee.org/abstract/document/7384525)
* [DS-GraphChi (GraphChi with dynamic shards)](https://www.usenix.org/system/files/conference/atc16/atc16_paper-vora.pdf)
* [VENUS](https://ieeexplore.ieee.org/abstract/document/7335621)
* [NXGraph](https://arxiv.org/pdf/1510.06916.pdf)
* [AsyncStripe](http://ir.nsfc.gov.cn/paperDownload/ZD2963518.pdf)
* [Graphene](https://www.usenix.org/system/files/conference/fast17/fast17-liu.pdf)
* [MOSAIC](https://dl.acm.org/doi/abs/10.1145/3064176.3064191)
* [GraFBoost (Soft)](https://par.nsf.gov/servlets/purl/10077397)
* [Wonderland](https://dl.acm.org/doi/pdf/10.1145/3296957.3173208)
* [CLIP](https://ieeexplore.ieee.org/abstract/document/8416754)
* [V-Part](https://www.usenix.org/system/files/fast19-elyasi.pdf)
* [LUMOS](https://www.usenix.org/system/files/atc19-vora.pdf)

#### Exceptional edges

* The edge from DS-GraphChi to X-Stream is supported by the DS-GraphChi paper.
* The edge from LigraChi-g to GridGraph is supported by the Wonderland paper.

### LaTeX Source Code

The above "imporvement tree" is incomplete. The LaTeX source code used to generate the above improvement tree using the `tikz` package is provided here for inclusion in other documents or expansion of the tree to include more GPMs and experiments.

<details>
<summary>
Click to show
</summary>

```
% Node style
\tikzstyle{textcontainer}=[fill=none, draw=black, shape=rectangle]
 
% Edge style
\tikzstyle{diredge}=[->]


\begin{tikzpicture}
	\begin{pgfonlayer}{nodelayer}
		\node [style=textcontainer] (0) at (0, 0) {GraphChi};
		\node [style=textcontainer] (1) at (24, -12) {TurboGraph};
		\node [style=textcontainer] (2) at (0, -12) {X-Stream};
		\node [style=textcontainer] (4) at (-12, -12) {LigraChi-g};
		\node [style=textcontainer] (5) at (24, -18) {MMap};
		\node [style=textcontainer] (6) at (17.25, -4.25) {BPP};
		\node [style=textcontainer] (7) at (-24, -12) {PrefEdge};
		\node [style=textcontainer] (8) at (0, -24) {GridGraph};
		\node [style=textcontainer] (9) at (-12, -24) {GPSA};
		\node [style=textcontainer] (10) at (-24, -24) {PathGraph};
		\node [style=textcontainer] (11) at (-3, -6) {DS-GraphChi};
		\node [style=textcontainer] (12) at (12, -24) {VENUS};
		\node [style=textcontainer] (13) at (12, -12) {NXGraph};
		\node [style=textcontainer] (14) at (12, -36) {AsyncStripe};
		\node [style=textcontainer] (16) at (0, -36) {MOSAIC};
		\node [style=textcontainer] (17) at (-24, -36) {Graphene};
		\node [style=textcontainer] (18) at (24, -24) {GraFBoost (Soft)};
		\node [style=textcontainer] (19) at (-12, -36) {Wonderland};
		\node [style=textcontainer] (20) at (0, -48) {CLIP};
		\node [style=textcontainer] (21) at (24, -30) {V-Part};
		\node [style=textcontainer] (22) at (24, -36) {LUMOS};
	\end{pgfonlayer}
	\begin{pgfonlayer}{edgelayer}
		\draw [style=diredge] (0) to (1);
		\draw [style=diredge] (0) to (2);
		\draw [style=diredge] (0) to (4);
		\draw [style=diredge] (1) to (5);
		\draw [style=diredge] (0) to (6);
		\draw [style=diredge] (0) to (7);
		\draw [style=diredge] (2) to (8);
		\draw [style=diredge] (2) to (9);
		\draw [style=diredge] (2) to (10);
		\draw [style=diredge] (0) to (11);
		\draw [style=diredge] (11) to (2);
		\draw [style=diredge] (2) to (12);
		\draw [style=diredge, bend right=15] (1) to (13);
		\draw [style=diredge, bend right=15] (13) to (1);
		\draw [style=diredge] (0) to (13);
		\draw [style=diredge] (8) to (14);
		\draw [style=diredge] (8) to (16);
		\draw [style=diredge] (8) to (17);
		\draw [style=diredge] (2) to (18);
		\draw [style=diredge] (4) to (8);
		\draw [style=diredge] (8) to (19);
		\draw [style=diredge] (16) to (20);
		\draw [style=diredge] (18) to (21);
		\draw [style=diredge] (8) to (22);
	\end{pgfonlayer}
\end{tikzpicture}
```
</details>