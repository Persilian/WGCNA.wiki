In [[WGCNA_stage3.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage3.R]] you will generate the adjacency matrix on which your network was built in [[WGCNA_stage2.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage2.R]]. The adjacency matrix is much more than a correlation matrix of your gene expression profiles. The correlation values are transformed using the previously determined soft threshold power, so they approximately fit scale-free topology and can be interpreted as the strength of connections between genes with values between 0 and 1 (see [Langfelder & Horvath, 2008](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-9-559)). The adjacency matrix can be used to create edge- and node-lists that are direct inputs for network visualization tools like [Cytoscape](https://cytoscape.org/).

The network you are building consists of several tenthousand genes and is usually too large for visualization in tools like [Cytoscape](https://cytoscape.org/). It is therefore likely that you want to extract a number of those genes and their connections from the usually very large (dozens of Gb) adjacency matrix, in order to depict a subnetwork consisting only of hundreds of genes.

# Prepare WGCNA_stage3.R script
In [[WGCNA_stage3.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage3.R]] Set your working directory and leave the package-loading section commented if you have installed all packages before.  

Check the path names of your outputs and inputs.  And make sure to compute an "unsigned", or "signed" adjacency matrix, depending on what you used in [[WGCNA_stage2.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage2.R]].

# Run WGCNA_stage3.R
Run the [[WGCNA_stage3.R script|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage3.R]], again with R-version 3.6 or higher. Computing the adjacency matrix can take quite some time

   Rscript WGCNA_stage3.R

# Output
In your "Data" directory you will now find the adjacency matrix in the compressed .RData format, as well as a ready to format .txt version. For later use in [[WGCNA_stage6.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage6.R]] you will need the .RData file, while for extraction of subnetworks including genes of your choice, you will need the .txt file and follow [[Extract subnetworks from WGCNA networks|]].   

In your "Data" directory you will also find a list of all genes included in the network and their connectivity values. For example, this file can be consulted to identify highly connective genes.

