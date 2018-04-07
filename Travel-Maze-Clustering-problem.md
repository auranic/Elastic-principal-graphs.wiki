Robust elastic principal graphs are able to deal with complex data distributions when other clustering or manifold learning algorithms would fail. One of such problems is solving the well-known travel maze problem in 2D, where non-linear trajectories can intersect at multiple points.

Below you see an example of how ElPiGraph solves the Travel Maze problem by approximating each trajectory by a robust principal curve, each time starting from a position in the dataset where no previous trajectory has been passed yet. In the end, the dataset is clustered into disjoint clusters of curvilinear shape having small intersections. No other clustering algorithm can achieve it, to our knowledge (please let us know if we are wrong and we will compare).

<img src="https://github.com/auranic/Elastic-principal-graphs/blob/master/FiguresWiki/TravelMaze/TravelMazeClustering.png" />

This image is produced by the following script in ElPiGraph.M

     setallpaths; testTravelMazeProblem;

In this example we assume the number of trajectories known (three). It is relatively simple to improve the script such that it will determine the number of trajectories automatically, by checking if the set of captured points is empty.
