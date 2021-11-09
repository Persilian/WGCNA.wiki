In [[WGCNA_stage3.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage3.R]] you will generate the adjacency matrix on which your network was built in [[WGCNA_stage2.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage2.R]]. The adjacency matrix is much more than a correlation matrix of your gene expression profiles. The correlation values are transformed using the previously determined soft threshold power, so they approximately fit scale-free topology and can be interpreted as the strength of connections between genes with values between 0 and 1 (see [Langfelder & Horvath, 2008](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-9-559)). The adjacency matrix can be used to create edge- and node-lists that are direct inputs for network visualization tools like [Cytoscape](https://cytoscape.org/).

The network you are building consists of several tenthousand genes and is usually too large for visualization in tools like [Cytoscape](https://cytoscape.org/). It is therefore likely that you want to extract a number of those genes and their connections from the usually very large (dozens of Gb) adjacency matrix, in order to depict a subnetwork consisting only of hundreds of genes.

# Prepare WGCNA_stage3.R script
In [[WGCNA_stage3.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage3.R]] Set your working directory and leave the package-loading section commented if you have installed all packages before. Check the path names of your outputs and inputs. And make sure to compute an "unsigned", or "signed" adjacency matrix, depending on what you used in [[WGCNA_stage2.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage2.R]].

# Run WGCNA_stage3.R
Run the [[WGCNA_stage3.R script|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage3.R]], again with R-version 3.6 or higher. Computing the adjacency matrix can take quite some time.   

    Rscript WGCNA_stage3.R

# Output
In your "Data" directory you will now find the adjacency matrix in the compressed .RData format. For later use in [[WGCNA_stage6.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage6.R]] and [[Cytoscape_extract.R|https://github.com/Persilian/WGCNA/blob/master/Cytoscape_extract.R]] you will need the adjacency matrix to extract edge- and node-files of your network and sub-networks.   

In your "Data" directory you will also find a list of all genes included in the network and their connectivity values (e.g. WGCNA_course_Net1_gene_connectivity.txt). For each gene, the connectivity (also known as degree, or kTotal) is defined as the sum of connection strengths with the other network genes. In co-expression networks, the connectivity measures how correlated a gene is with all other network genes ([Langfelder & Horvath, 2008](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-9-559)).

