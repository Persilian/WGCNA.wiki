In [[WGCNA_stage5.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage5.R]] we generate a heatmap showing the correlation of each module in the network to each treatment. This allows for identification of interesting modules, i.e. groups of genes.

# Prepare WGCNA_stage5.R script
As with the previous stages, set your working directory. The only other parameters you may alter in [[WGCNA_stage5.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage5.R]] are the "cor_treshold" and "p_threshold" of the "SIMPLE_Module-treatment correlation heatmap", where you can choose your cutoffs to depict important modules in this heatmap.

# Output