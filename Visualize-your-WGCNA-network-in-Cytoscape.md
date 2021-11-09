After completing the WGCNA network construction it's time to visualize. Since it is both computationally intensive and inconclusive, it does not make sense to visualize the entire network you have built. Depicting the ca. 40'000 genes (nodes) in a network figure will be messy. Therefore we want to select genes of interest and depict their connections, give them attributes (for example "cold up-regulated", or annotation with an interesting GO-term) and color this subnetwork according to these node-attributes.

# Identify genes of interest
Genes of interest are obviously genes that are differentially expressed in response to the treatments of an experiment. While differentially expressed genes (DEGs) are good candidates, they are not the only genes that work in response to a treatment. Constitutively expressed genes that are not changing their expression significantly in response to a treatment, are nonetheless part of pathways responding to treatments/environments.  

In [[WGCNA stage 4|https://github.com/Persilian/WGCNA/wiki/WGCNA-stage-4:-Module--and-gene-treatment-correlation]] you can generate a gene-treatment correlation file, which depicts the correlation of each gene in the network with the treatments you have expression data of. Extracting candidate genes responding to a specific treatment can now be easily done by deciding on a correlation-cutoff (e.g. all genes with a correlation of >0.9 to a treatment, plus all differentially expressed genes in response to the same treatment). Note that these correlation values are more accurate the more samples/libraries you input into your network construction. Alternatively you can look at the heatmaps from [[WGCNA stage 5|https://github.com/Persilian/WGCNA/wiki/WGCNA-stage-5:-Module-treatment-correlation-heatmap]], where you can identify modules that correlate highly with your treatments and just use all the genes from those interesting modules. The gene-lists for all modules in the created network are stored in /Data/Gene_lists.

Once you have decided on how to select your candidate genes, make a simple "gene_list.txt" with them, of the form

    gene1
    gene2
    gene3
    etc.

# Generate a node-attribute file (optional)
Possibly you want to have some information tied to your candidate genes. For that you can generate a "node-attribute file", which is a table with the same genes as in your edge- and node-files, genes as rows and any number of columns with "attributes". An attribute column can for example be "cold_upregulated" and each row would then state whether the genes is cold up-regulated (yes), or not (no). Apart from categorial variables, you can also have continuous variables as attributes, for example log-fold change and connectivity. Later in Cytoscape, you will be able to color the nodes and edges of your network according to these attributes.  
An example of how to format a node-attribute file can be found here [WGCNA_node_attributes_formatting_example.R[|https://github.com/Persilian/WGCNA/blob/master/WGCNA_node_attributes_formatting_example]].

    gene    attribute1    attribute2    attribute3
    gene1   etc.    etc.    etc.
    gene2   etc.    etc.    etc.
    gene3   etc.    etc.    etc.
    etc.

# Extract edge- and node-files for your candidate genes
With [[Cytoscape_extract.R|https://github.com/Persilian/WGCNA/blob/master/Cytoscape_extract.R]] you can extract edge- and node-files of your candidate genes, compatible with [Cytoscape](https://cytoscape.org/). Just specify your "gene_list.txt" and load the adjacency matrix of your network.  

Choose an adjacency threshold, which will not extract edges (connections between nodes) of a value below that threshold. Usually we are interested in the stronger connections only, so applying a threshold between 0.5-0.8 is reasonable. This is also a good way to filter out weakly connected genes from your candidate gene list. The genes remaining in your network after thresholding can be extracted from the node-file, which is stored by default in /Data/cytoscape/.  Just keep in mind that weakly connected genes are genes with very individual expression profiles (dissimilar from all other expression profiles) and may therefore still be interesting.    

**Note**: Use at the very least a threshold of 0.05 in order to exclude 0-weight connections. Including 0-weight connections will increase the size of your Edge- and Node-files dramatically and will have Cytoscape consume large amounts of RAM for depicting weak connections. A computer with 8Gb of RAM and a i5 CPU can handle about 50'000 edges in cytoscape, everything above that will take an unresaonable amount of time.   

**Note**: If you have few replicates (e.g. RNAseq libraries) per treatment, it is possible that you will get many genes that have very strong connections. This happens because the averages of the expression profiles of genes have large error bars and therefore expression profiles can have high correlation values. In this case you will get large edge-files too, which you must reduce by applying adjacency-thresholds of >0.9.

If you have a node-attribute file, you can specify it in [[Cytoscape_extract.R|https://github.com/Persilian/WGCNA/blob/master/Cytoscape_extract.R]] as well. Node-attribute files can be modified and loaded into Cytoscape at any time.  

# Load your network in Cytoscape
