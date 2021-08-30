In [[WGCNA_stage5.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage5.R]] we generate a heatmap showing the correlation of each module in the network to each treatment. This allows for identification of interesting modules, i.e. groups of genes.

# Prepare WGCNA_stage5.R script
As with the previous stages, set your working directory. The only other parameters you may alter in [[WGCNA_stage5.R|https://github.com/Persilian/WGCNA/blob/master/WGCNA_stage5.R]] are the "cor_treshold" and "p_threshold" of the "SIMPLE_Module-treatment correlation heatmap", where you can choose your cutoffs to depict important modules in this heatmap.   

# Output
The two heatmaps from this stage will be output into your "Plots" directory.   

detailed_module-treatment-heatmap.pdf shows all modules and their correlations as well as p-values to each treatment.

simple_module-treatment-heatmap.pdf highlights the modules with a default correlation of >0.7 and a p-value of <0.05 to each treatment.
