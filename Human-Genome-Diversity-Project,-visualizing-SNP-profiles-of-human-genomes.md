For this example we use already reduced by Principal Component Analysis data from [HGDP](http://www.hagsc.org/hgdp/files.html) containig information on 1043 individuals from 53 historically native population from 7 large geographical regions (Africa, Near East, Europe, South Central Asia, East Asia, America, Oceania).

The objective of this example is to show application of a hybrid learning of an elastic principal tree in several epochs, such that the result of learning in one epoch serves as initialization of the graph for the next epoch. Here we will use combination of the standard algorithm of elastic principal trees which will capture the global structure of the data. Aftwerwards we will apply [robust elastic principal tree algorithm](https://github.com/auranic/Elastic-principal-graphs/wiki/Robust-principal-graphs) in order to better learn the local details of data distribution.

    hgdptable = importdata('test_data/HGDP_SNP/hgdp_PC3_annotated.txt');
    hgdp = hgdptable.data; 
    labelRegions = (hgdptable.textdata(2:end,3))';
    labelNations = (hgdptable.textdata(2:end,2))';

Now we will prepare such a coloring of data points that different geographical regions will be distinguished by very different colors while nations within the region will be distinguished by aspects of the same color.

    lcm = containers.Map;
    for i=1:size(labelNations,2)
         region = char(labelRegions(i)); label = char(labelNations(i));
     if strcmp(region,'AFRICA') lcm(label) = [0.5 0 0]; end
     if strcmp(region,'SOUTH_CENTRAL_ASIA') lcm(label) = [1 0.5 0]; end
     if strcmp(region,'SOUTH_AMERICA') lcm(label) = [1 0 0]; end
     if strcmp(region,'OCEANIA') lcm(label) = [0 1 1]; end
     if strcmp(region,'EAST_ASIA') lcm(label) = [1 1 0]; end
     if strcmp(region,'EUROPE') lcm(label) = [0 1 0]; end
     if strcmp(region,'NEAR_EAST') lcm(label) = [0.75 0.75 0.75]; end
    end
    lcm('Sardinian') = [0 1 0]; lcm('Tuscan') = [0.1 1 0.1]; lcm('Italian') = [0.3 1 0.1]; 
    lcm('Basque') = [0 0.9 0]; lcm('French') = [0 0.8 0]; lcm('Orcadian') = [0 0.6 0];
    lcm('Russian') = [0.1 1 0]; lcm('Adygei') = [0 0.8 0.3];

Now, we construct the standard elastic principal tree and visualize it using Metro Map Layout


