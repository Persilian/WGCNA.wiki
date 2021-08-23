# Prepare the [[WGCNA_stage2.R script|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage2.R]] script
If you have successfully installed the R-packages necessary to run the script [[WGCNA_stage1.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage1.R]], you can leave this section in the [[WGCNA_stage2.R script|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage2.R]] commented.  

Use the soft-threshold power determined in [[WGCNA_stage1.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage1.R]] and adapt the [[WGCNA_stage2.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage2.R]] script accordingly.  

Note the discussion on ["signed" and "unsigned" networks](https://peterlangfelder.com/2018/11/25/signed-or-unsigned-which-network-type-is-preferable/). The default of the network construction command "blockwiseModules()" is "signed" networks, which means that negatively correlated gene expression profiles are **not** considered connected. Biologically it does however make sense to create "unsigned" networks, where negatively correlated genes are connected. Imagine transcription factors down-regulating target genes. If you have a very specific set of genes in mind, it can make sense to create "signed" networks, but for entire transcriptomes I recommend "unsigned" networks.   

Depending on how much RAM you have available, adjust the "maxBlockSize" parameter, with large values demanding large amounts of RAM and increasing computational time dramatically. It is preferable to compute as many genes together as possible however.


# Generate a weighted gene co-expression network