## Elastic principal trees

One of the simplest type of the principal graphs are graphs having no loops, called principal trees. All possible trees can be generated from the simplest graph containing one single edge, using "Add a node to a node"+"Bisect an edge" <a href="https://github.com/auranic/Elastic-principal-graphs/wiki/Graph-grammars-for-finding-the-optimal-graph-structure-approximating-the-data">graph grammar</a>.

To construct default elastic principal tree for a data matrix, containing n rows (objects) and m columns (variables), it is sufficient to run

    [NodePositions,Edges,ReportTable,cpg,mml] = computeElasticPrincipalTree(data,20);

The required arguments are data matrix and the number of nodes in the tree.
The output is

NodePositions - coordinates of the constructed tree nodes in the data space

Edges - two-column array of integers, each line specifies an edge in the graph

ReportTable - table containing detailed report on constructing the graph

cpg - vdaoengine.analysis.grammars.ComputePrincipalGraph Java container object with various service functions

mml - vdaoengine.analysis.grammars.MetroMapLayout Java container object implementing the metro map layout algorithm



**computeElasticPrincipalTree** function creates four figures: 

"MSE and Elastic energy plot" shows the dynamics of data approximation and elastic energy term during principal tree construction.

"Accuracy/Complexity plot" shows the dependence of the normalized geometrical complexity on the number of nodes

"PCA view on principal tree" shows the projection of a principal graph onto the first two principal components of the data

"Metro map layout of the principal tree"

<a href="https://github.com/auranic/Elastic-principal-graphs/wiki/Two-dimensional-tree-like-data-distribution,-with-and-without-noise">Example of a simple 2D branching data distribution with description of the output</a>.

-----

### Optional arguments

_Changing the elastic coefficients of the graph_

_Robust elastic principal graph_

_Modifying graph construction parameters_




