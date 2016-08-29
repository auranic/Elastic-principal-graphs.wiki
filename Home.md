Welcome to the Elastic Principal Graphs Matlab and Java Implementation wiki!

##Introduction

<img src="https://upload.wikimedia.org/wikipedia/ru/e/e0/BranchingPrincipalComponents.gif" />

<a href="http://arxiv.org/pdf/1001.1122.pdf">Principal graphs are data approximators suitable for complex branching and non-linear data distributions</a>. Principal graphs are based on 

<ol>
<li>Optimization of <a href="https://github.com/auranic/Elastic-principal-graphs/wiki/Elastic-energy-of-graph-embedding-into-a-multidimensional-space">elastic energy</a> of the graph embedding into a multidimensional space 
<li>Application of the <a href="https://github.com/auranic/Elastic-principal-graphs/wiki/Graph-grammars-for-finding-the-optimal-graph-structure-approximating-the-data">graph grammars</a> to find the most optimal structure of the approximating graph
</ol>

Principal graphs method is a generalization of the <a href="https://en.wikipedia.org/wiki/Elastic_map">method of elastic maps</a> for approximating <a href="https://books.google.fr/books?id=ssPPTzuUwigC&printsec=frontcover#v=onepage&q&f=false">principal manifolds</a>.

##Implementation and basic use

The method of elastic principal graphs is currently implemented in Java as a part of <a href="https://github.com/auranic/VDAOEngine">VDAOEngine</a> library developed by <a href="https://github.com/auranic">A.Zinovyev</a>. In this repository you find a Matlab interface to VDAOEngine, allowing creating graphical output and plotting: in particular, creating <a href="">Metro Map layout of a principal tree</a>.

Examples of [basic use of the Elastic principal graphs in Matlab are here](https://github.com/auranic/Elastic-principal-graphs/wiki/Basic-use-of-Elastic-Principal-Graphs-Matlab-package).

##Examples of elastic principal graph construction

###[Two dimensional tree like data distribution, with and without noise](https://github.com/auranic/Elastic-principal-graphs/wiki/Two-dimensional-tree-like-data-distribution,-with-and-without-noise)

###[Iris example, visualizing several classes of data](https://github.com/auranic/Elastic-principal-graphs/wiki/Iris-example,-visualizing-several-classes-of-data)
###[Human Genome Diversity Project, visualizing SNP profiles of human genomes](https://github.com/auranic/Elastic-principal-graphs/wiki/Human-Genome-Diversity-Project,-visualizing-SNP-profiles-of-human-genomes)

##Bibliography on elastic principal graphs

1) [Gorban A.N., Zinovyev A. 2010. Principal manifolds and graphs in practice: from molecular biology to dynamical systems. Int J Neural Syst 20(3):219-32.](http://arxiv.org/pdf/1001.1122.pdf)

2) [Gorban AN and Zinovyev AY. Principal Graphs and Manifolds. In Handbook of Research on Machine Learning Applications and Trends: Algorithms, Methods and Techniques (eds. Olivas E.S., Guererro J.D.M., Sober M.M., Benedito J.R.M., Lopes A.J.S.). Information Science Reference, September 4, 2009.](https://arxiv.org/ftp/arxiv/papers/0809/0809.0490.pdf)

3) [Gorban A, Sumner N, Zinovyev A. Beyond The Concept of Manifolds: Principal Trees, Metro Maps, and Elastic Cubic Complexes. 2008. Lecture Notes in Computational Science and Engeneering 58: 223-240.](http://www.ihes.fr/~zinovyev/papers/9MainGorbanKeglWunschZin.pdf)

4) [Gorban A., Sumner N., Zinovyev A. Topological grammars for data approximation. 2007. Applied Mathematics Letters 20(4), 382-386.](http://arxiv.org/pdf/cs/0603090v2.pdf)

5) [Gorban A., Zinovyev A. Elastic Principal Graphs and Manifolds and their Practical Applications. 2005. Computing 75,359 -379](http://www.ihes.fr/~zinovyev/papers/elmapComputing.pdf)