Principal trees can suffer from excessive branching in the regions of data space where the local effective dimension of data is far from one. Playing with elasticity parameters, especially 'Lambda' allows partially control of the excessive branching: however, this changes other properties of the principal graph.

ElPiGraph allows controling appearance of branches of higher orders independently on elasticity parameters. For this, a couple of parameters ('Alpha' and 'Beta') can be used, passed by the 'BranchingControls' parameter. 'Alpha' penalizes appearance of higher-order stars through local increase of edge elasticity. 'Beta' tries to penalize the appearance of higher-order stars through locally modifing star harmonicity penalties. 

In case of presence of excessive branching, it is recommended to set up the first branching control parameter 'Alpha' to a small value (e.g., 0.01). Using second parameter, 'Beta', remains experimental and much less efficient in typical scenarios.

Note that changing value of 'Alpha' from 0 to a large value (e.g., 1) allows gradual change from the absence of excessive branching penalty to effective interdiction of branching (thus, constructing a principal curve instead of a tree).

To see the advantage of using control for branching, execute the following code:

    data = load('test_code/branchingTest/thick_turn.data');
    nnodes = 50; computeElasticPrincipalGraph(data,nnodes,'Plots',2); 
    x = get(gcf,'Position'); 
    set(gcf,'Position',[x(1)-x(3) x(2) x(3) x(4)]); 
    computeElasticPrincipalGraph(data,nnodes,'BranchingControls',[0.01,0],'Plots',2);

The result is shown in figure below. In this artificial data distribution, one part of the distribution is characterized by a 'thick turn', when the variance locally increases in the region of the largest curvature. This pattern frequently appears after applying diffusion maps-like methods for data dimension reduction. The example shows that using branching controls does not compromise detecting major branches while eliminating minor non-essential branches.  

![](https://github.com/auranic/Elastic-principal-graphs/blob/master/FiguresWiki/branching_control/branching_control.png)

Yet an other example of applying increasing values of 'Alpha' branching control to the data which is not supposed to have branching points:

![](https://github.com/auranic/Elastic-principal-graphs/blob/master/FiguresWiki/branching_control/simple_circle.png)