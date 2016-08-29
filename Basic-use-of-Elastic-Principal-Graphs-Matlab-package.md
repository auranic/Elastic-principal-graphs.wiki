To construct an elastic principal graph for a data matrix, containing n rows (objects) and m columns (variables), it is sufficient to run

    [NodePositions,Edges,ReportTable,cpg,mml] = computeElasticPrincipalTree(data,20);