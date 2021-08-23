In WGCNA_stage3.R you will generate the adjacency matrix on which your network was built in [[WGCNA_stage2.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage2.R]]. The adjacency matrix is much more than a correlation matrix of your gene expression profiles. It includes a transformation of the correlation values that considers scale-free topology and can be interpreted as the strength of connections between genes with values between 0 and 1.

# Prepare WGCNA_stage3.R script
In [[WGCNA_stage3.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage3.R]] Set your working directory and leave the package-loading section commented if you have installed all packages before.  

Check the path names of your outputs and inputs.  And make sure to compute an "unsigned", or "signed" adjacency matrix, depending on what you used in [[WGCNA_stage2.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage2.R]].

# Run WGCNA_stage3.R
Run the [[WGCNA_stage3.R script|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage3.R]], again with R-version 3.6 or higher. Computing the adjacency matrix can take quite some time

   Rscript WGCNA_stage3.R

# Output
In your "Data" directory you will now find

