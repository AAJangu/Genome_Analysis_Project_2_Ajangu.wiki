# 1. Assembly

The objective of the analysis is to replicate existing results and to uncover novel insights from the data. Assembly is the first step towards understanding and predicting the mechanisms of an organism. In this project, the genome assembly is done with PacBio reads, as it was done in the work of Christel et al. Subsequently, the assembled genome is used to further predict the genes involved and bestow functional annotations upon them.

For the assembly, Canu software is used which is specifically designed to handle PacBio reads. This versatile tool trims and corrects the data, and also ensures high-quality results. For the assembly process, we selectively utilize trimmed reads over 1000 base pairs in length, with a minimum overlap fraction of 0.045. As Canu incorporates quality assessment itself, we provide the raw reads as input without any prior quality evaluation. This lays the foundation for the exploration of the genome.

The command used for Canu:
`canu -p Canu_Chirstel_17 \
-d /domus/h1/alaj6940/Genome_Analysis_Project_2_Ajangu/Analysis/01_genome_assembly \
genomeSize=2.41m useGrid=false -pacbio /domus/h1/alaj6940/Genome_Analysis_Project_2_Ajangu/Data/DNA/DNA_raw_data/DNA_raw_data/E*`

-_p_ sets the file prefix for output files \
-_d_ sets the directory for output files \
-_genomeSize_ is obtained from the paper (2.41 million bases) \
-_pacbio_ sets the sequencing type \
-_useGrid_ is set to false so that only one node would be used in computing \

* [Code](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/blob/main/Code/01_Canu_codes/01_assembly_canu_DNA_raw_data.sh)
