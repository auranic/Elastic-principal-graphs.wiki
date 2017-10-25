## Elastic principal trees

One of the simplest but non-trivial types of the principal graphs are graphs having no loops, called principal trees. All possible trees can be generated from the simplest graph containing one single edge, using "Add a node to a node"+"Bisect an edge" <a href="https://github.com/auranic/Elastic-principal-graphs/wiki/Graph-grammars-for-finding-the-optimal-graph-structure-approximating-the-data">graph grammar</a>. For even more simple grammars constructing principal curves and circles, see the section "Elastic principal graphs" below.

To construct default elastic principal tree for a data matrix, containing n rows (objects) and m columns (variables), run

    data = load('test_data\iris\iris.data');
    [NodePositions,Edges,ReportTable,mml] = computeElasticPrincipalGraph(data,20);

In this case, the default choice of the graph grammar will be used (the one constructing principal tree). For constructing principal curve or closed principal curve (principal circle) one has to call

    [NodePositions,Edges,ReportTable,mml] = computeElasticPrincipalCurve(data,20);

or

    [NodePositions,Edges,ReportTable,mml] = computeElasticPrincipalCircle(data,20);

The required arguments are data matrix and the number of nodes in the tree.
The output is

NodePositions - coordinates of the constructed tree nodes in the data space

Edges - two-column array of integers, each line specifies an edge in the graph

ReportTable - table containing detailed report on constructing the graph

**computeElasticPrincipalGraph** function creates three figures: 

"MSE and Elastic energy plot" shows the dynamics of data approximation and elastic energy term during principal tree construction.

"Accuracy/Complexity plot" shows the dependence of the normalized geometrical complexity on the number of nodes

"PCA view on principal tree" shows the projection of a principal graph onto the first two principal components of the data

<a href="https://github.com/auranic/Elastic-principal-graphs/wiki/2D-branching-data-distribution-example,-with-and-without-noise">Example of a simple 2D branching data distribution with description of the output</a>.

-----

### Optional arguments, passed through _name-value_ pairs

_Changing the elastic coefficients of the graph_

'EP', double - coefficient of elastic stretching of the graph
'RP', double - penalty coefficient for deviation from harmonicity

**Example**: Setting stretching penalty to 0.01 and deviation from harmonicity penalty to 0.1

     computeElasticPrincipalTree(data,20,'EP',0.01,'RP',0.1);

_Setting parameters of the algorithm_

'ParameterSet', @parameterFunction

Examples of the functions setting the parameters
[parametersDefaultPrincipalTree.m](https://github.com/auranic/Elastic-principal-graphs/blob/master/ElasticPrincipalGraphs_matlab/parametersDefaultPrincipalTree.m)

[parametersRobustElasticPrincipalTree.m](https://github.com/auranic/Elastic-principal-graphs/blob/master/ElasticPrincipalGraphs_matlab/parametersRobustElasticPrincipalTree.m)

[parametersTwoStageRobustElasticPrincipalTree.m](https://github.com/auranic/Elastic-principal-graphs/blob/master/ElasticPrincipalGraphs_matlab/parametersTwoStageRobustElasticPrincipalTree.m)

**Example**: using robust elastic principal graph algorithm instead of the default global one
     
     computeElasticPrincipalTree(data,40,'ParameterSet',@parametersRobustElasticPrincipalTree);

_Reducing dimension of the dataset_

'Reduce dimension', integer

This option allows reducing projecting the dataset into the subspace spanned by first M principal components, before constructing the principal graph.

**Example**: reduce dimension of the data to 50 before applying the principal tree algorithm

     computeElasticPrincipalTree(data,30,'ReduceDimension',50);

-----

## Elastic principal graphs

Two non-branching types of principal graphs have been implemented in the package together with principal trees. They are **principal curves** and ''principal circles'' (**principal closed curves**). All the above mentioned options are applicable for this type of graphs as well. However, constructing the metro map layout is not meaniningfull for these graphs.

### Construction of principal curves

    cc = load('test_data\circle\simple_circle.data');
    computeElasticPrincipalGraph(cc,30,@parametersPrincipalCurve);

### Construction of closed principal curves

    cc = load('test_data\circle\simple_circle.data');
    computeElasticPrincipalGraph(cc,30,@parametersPrincipalCircle);