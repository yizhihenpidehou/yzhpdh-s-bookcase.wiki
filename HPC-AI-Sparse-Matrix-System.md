
1. Jiajia Li, Guangming Tan, Mingyu Chen, and Ninghui Sun. 2013. SMAT: an input adaptive auto-tuner for sparse matrix-vector multiplication. SIGPLAN Not. 48, 6 (June 2013), 117–126. https://doi.org/10.1145/2499370.2462181 
[Users only need to prepare their sparse matrices in CSR format as the input, and SMAT automatically determines the optimal storage format and implementation on a given architecture.][PDF](https://dl.acm.org/doi/pdf/10.1145/2499370.2462181)


2. Anik, Md Saidul Hoque, et al. "iSpLib: A Library for Accelerating Graph Neural Networks using Auto-tuned Sparse Operations." arXiv preprint arXiv:2403.14853 (2024). 【预测当前环境下最优embedding大小】


3. Zhao, Yue, et al. "Bridging the gap between deep learning and sparse matrix format selection." Proceedings of the 23rd ACM SIGPLAN symposium on principles and practice of parallel programming. 2018. 【稀疏矩阵representatin + CNN（模型） + 迁移学习(针对cross-architecture)】

* Automatic Selection of Sparse Matrix Representation on GPUs (2015 PLDI) [PDF](https://www.cs.colostate.edu/~pouchet/doc/ics-article.15b.pdf)
* SMAT: An Input Adaptive Auto-tuner for Sparse Matrix-vector Multiplication.(2013 ICS)


**System**

1. Kyrola, Aapo, Guy Blelloch, and Carlos Guestrin. "{GraphChi}:{Large-Scale} graph computation on just a {PC}." 10th USENIX symposium on operating systems design and implementation (OSDI 12). 2012. [PDF](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-126.pdf)
【单机/考虑从潜在的问题/替代方案的不足之处/Analysis of the I/O Costs/code行数或者较少的code实现复杂功能/Main execution flow/Applications（具体介绍实现了什么功能）】

2. Gonzalez, Joseph E., et al. "{PowerGraph}: distributed {Graph-Parallel} computation on natural graphs." 10th USENIX symposium on operating systems design and implementation (OSDI 12). 2012.[PDF](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-167.pdf)
【分布式场景/】

3. Nguyen, Donald, Andrew Lenharth, and Keshav Pingali. "A lightweight infrastructure for graph analytics." Proceedings of the twenty-fourth ACM symposium on operating systems principles. 2013. [PDF](https://dl.acm.org/doi/pdf/10.1145/2517349.2522739)
Background: Several domain-specific languages (DSLs) for parallel graph analytics have been proposed recently.

Background:
Galois system.单机多线程。

4. Ching, Avery, et al. "One trillion edges: Graph processing at facebook-scale." Proceedings of the VLDB Endowment 8.12 (2015): 1804-1815.
[PDF](https://www.vldb.org/pvldb/vol8/p1804-ching.pdf)

背景：
- Analyzing large graphs provides valuable insights for social networking and web companies in content ranking and recommendations
- Graph analysis is an emerging and important application area.

挑战：scalability challenges/real-world applications often require much more complex graph processing workflows than previously evaluated. 

• Present usability, performance, and scalability improvements for Apache Giraph that enable trillion edge graph computations.

• Describe extensions to the Pregel model and why we found them useful for our graph applications.

• Real-world applications and their performance on the Facebook graph.

• Share operational experiences running large-scale production applications on existing MapReduce infrastructure.

• Contribution of production code (including all extensions described in this paper) into the open-source Apache Giraph project.

5. Han, Wook-Shin, et al. "TurboGraph: a fast parallel graph engine handling billion-scale graphs in a single PC." Proceedings of the 19th ACM SIGKDD international conference on Knowledge discovery and data mining. 2013.[PDF](http://infolab.dgist.ac.kr/~mskim/papers/KDD13.pdf)

单机；
Background:

* Graphs are used to model many real objects such as social networks, web graphs, chemical compounds, and biological structures.

* The size of real graphs is very large. For example, Facebook reached one billion users on Oct.

6. Cheng, Jiefeng, et al. "VENUS: Vertex-centric streamlined graph computation on a single PC." 2015 IEEE 31st International Conference on Data Engineering. IEEE, 2015.[PDF](https://lqhl.me/publication/icde2015.pdf)

单机
Background:

Recent studies show that disk-based graph computation on just a single PC can be as highly competitive as cluster-based computing systems on large-scale problems

7. Malewicz, Grzegorz, et al. "Pregel: a system for large-scale graph processing." Proceedings of the 2010 ACM SIGMOD International Conference on Management of data. 2010. [PDF](https://15799.courses.cs.cmu.edu/fall2013/static/papers/p135-malewicz.pdf)

分布式的
**Background:** Many practical computing problems concern large graphs. Standard examples include the Web graph and various social networks. The scale of these graphs—in some cases billions of vertices, trillions of edges—poses challenges to their efficient processing



**Dataset**

Timothy A. Davis and Yifan Hu. 2011. The university of Florida sparse matrix collection. ACM Trans. Math. Softw. 38, 1, Article 1 (November 2011), 25 pages. https://doi.org/10.1145/2049662.2049663
[PDF](The University of Florida sparse matrix collection](https://dl.acm.org/doi/abs/10.1145/2049662.2049663)

python interface：https://sparse.tamu.edu/interfaces