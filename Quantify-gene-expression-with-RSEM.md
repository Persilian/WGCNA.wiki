Once you have RNAseq read files and checked their quality, it’s time to map the reads to a reference genome of your choice and quantify gene expression. There are several ways how to map reads and quantify gene expression, here we will use [bowtie2](https://doi.org/10.1038/nmeth.1923) to map reads and [RSEM](https://doi.org/10.1186/1471-2105-12-323) to quantify gene expression.

## Generate RSEM reference
Generate an RSEM reference before running RSEM. Use [[rsem-prepare-reference|https://deweylab.github.io/RSEM/rsem-prepare-reference.html]] with the adequate options fitting your resources. If you have a genome fasta available, you can use a gff3 annotation file to directly generate the reference. If you have a fasta file containing only transcripts of your genome, you will have to generate a gene-to-transcript file first.

Generate a gene-to-transcript file that specifies which transcripts belong to which genes. The gene-to-transcript file has to be a two-column file separated by a tab of the form:

    gene_id \t transcript_id

For example:

    AT1G01010 \t AT1G01010.1

If you have produced a gff3 file from your genome assembly, you can directly provide it in [rsem-calculate-expression](https://deweylab.github.io/RSEM/rsem-calculate-expression.html), or you may use the script [[GFF2gene2trans.sh|https://github.com/Persilian/side-scripts/blob/master/GFF2gene2trans.sh]] to generate a gene-to-transcript file.
If you have produced a .gtf file from your genome assembly, you may use the script [[gtf2gene2trans.sh|https://github.com/Persilian/side-scripts/blob/master/gtf2gene2trans.sh]] to generate this gene-to-transcript file.

## Quantify gene expression
Using the reference index you have created, you can now quantify gene expression with your RNAseq read files for example like so:

### Single-end reads
    rsem-calculate-expression --bowtie2 --num-threads 8 --no-bam-output \
    path/to/read_files \
    path/to/reference-name \
    path/to/sample-name

For example using an array script for your cluster

### Paired-end reads
    rsem-calculate-expression --bowtie2 --num-threads 8 --paired-end --strandedness reverse \
    upstream_read_file(s)  \
    downstream_read_file(s) \
    reference-name \
    sample-name
