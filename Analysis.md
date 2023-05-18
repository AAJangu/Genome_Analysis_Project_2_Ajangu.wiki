# 1. Assembly

The objective of the analysis is to replicate existing results and to uncover novel insights from the data. Assembly is the first step towards understanding and predicting the mechanisms of an organism. In this project, the genome assembly is done with PacBio reads, as it was done in the work of Christel et al. Subsequently, the assembled genome is used to further predict the genes involved and bestow functional annotations upon them.

For the assembly, Canu software is used which is specifically designed to handle PacBio reads. This versatile tool trims and corrects the data, and also ensures high-quality results. For the assembly process, we selectively utilize trimmed reads over 1000 base pairs in length, with a minimum overlap fraction of 0.045. As Canu incorporates quality assessment itself, we provide the raw reads as input without any prior quality evaluation. This lays the foundation for the exploration of the genome.

The command used for Canu: \
`canu -p Canu_Chirstel_17 \
-d /domus/h1/alaj6940/Genome_Analysis_Project_2_Ajangu/Analysis/01_genome_assembly genomeSize=2.41m useGrid=false -pacbio \ /domus/h1/alaj6940/Genome_Analysis_Project_2_Ajangu/Data/DNA/DNA_raw_data/DNA_raw_data/E*`

-_p_ sets the file prefix for output files \
-_d_ sets the directory for output files \
-_genomeSize_ is obtained from the paper (2.41 million bases) \
-_pacbio_ sets the sequencing type \
-_useGrid_ is set to false so that only one node would be used in computing \

* [Canu code](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/blob/main/Code/01_Canu_codes/01_assembly_canu_DNA_raw_data.sh)

# 2. Quality assessment (DNA assembly)

The quality of the assembly was checked with Quast, an important step before moving forward with the analysis. It was run with a reference genome to provide the best results. Reference genome was obtained from the article. 

The command used for Quast: \
`quast.py $canu_product -o . -R $reference` \
-_o_ sets the output directory \
-_R_ sets the reference genome file 

* [Quast code](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/blob/main/Code/01_Quast_codes/01_quast_qcontrol.sh) 

Here are the results from Quast: \
![image](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/assets/74135842/e3835292-d498-469b-a414-b6ec240aba5e) \
Figure 1. Quast report showing an overview of the assembly quality. 

Assembly produced two contigs, which is not ideal but very common. The second contig was very short and probably just added noise. \
Total alignment length was 2 609 636, with the largest contig being 2 562 485, which was longer than expected (perhaps there was missinformation about the genome length in previous steps). Misassembly present was casused by not seting the origin of replication, hence the positions don't perfectly match. Indels are very small, indicating that they could be sequencing errors.

# 3. Annotation

Annotation allows us to find the genes and predict their function - a crucial step in understanding the genes present in the organism. This is done by locating the genes in the genome which allows us to find the coding regions and their transcription products. It will help us predict the features of the organism that are acidophilic and metal metabolizing in nature and more. \
Annotation was carried out with the Prokka software and validated using Eggnoger (online tool). 

The command used for Prokka: \
`prokka $dna_assembly --outdir $SRCDIR --force --prefix 01_Prokka_Combined --addgenes` \
--_outdir_ sets the output files directory \
--_force_ overwrites existing output files from the output directory \
--_prefix_ sets the prefix of the output files \
--_addgenes_ to include predicted genes in the annotation output \

* [Prokka code](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/blob/main/Code/01_Prokka_codes/01_prokka.sh)

This is the Prokka overview: \
contigs: 2 \
bases: 2609636 \
CDS: 2620 \
CRISPR: 1 \
gene: 2675 \
rRNA: 6 \
tRNA: 48 \
tmRNA: 1 

This shows that 2675 genes were identified in total out of which 2620 are CDS, coding for protein, and the rest are are rRNA, tRNA and tmRNA as listed. The difference with the article where they had 2541 genes with 2486 coding sequences may come from different Prokka parameters and due to newer versions of the software used. \

This was further validated using EggNOG-mapper's [online server](http://eggnog-mapper.embl.de/) where the Prokka output data was used (.gff file containing all the proteins in the nucleotide format). EggNOG-mapper provided a .csv file with descriptions of the genes. They match in majority of cases, some genes were excluded that were deemed to be hypothetical proteins by Prokka. \

# 4. Synteny comparison

Next, the synteny of genes were analysed between 2 L. ferriphilum strains, the one used in the papers and in our project, and _ML-04_, which was already considered complete at the time of the article making. From this it is possible to understand how similarly the organisms have evolved. Full genomes of both organisms was used for the analysis and it was done with ACT (Artemis Comparison Tool) software. Two assembly files, each from the different strains, and a comparison file (tabulated .txt file, which was produced by blastn comparison in online).

![act comparisson](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/assets/74135842/b217ca0c-59a9-4f2b-aee1-74fd00030353) \
Figure 2. Synteny graph produced by ACT between _L. ferriphilum_ and _L. ferriphilum ML04_ strain.

Blue lines show the inversion of genes in the species, which forms the majority here (a bit unexpected). Red lines indicate similarly orientated genes. Many transposon elements are present as well due to the scatterednes of many lines presented. 

# 5. RNA quality assessment

After the genome analysis where the genes were identified and synteny comparison, differential expression analysis is needed to further understand how the organism survives in extreme conditions. To analyse the difference in gene expression levels in different growth environments, Cristel _et al._ conducted growth experiments on Fe2+ containing continuous cultures and cultures grown on CuFeS2 to mimic the biomining environment. \
The RNA reads used in this project are available in the paper. 

Since the first step of the analysis here is to remove the Illumina adapters from the reads, Trimmomatic software could be used for it. Trimmed reads are already produced and provided by the paper, so further analysis is carried out of these reads.

The command used for Trimmomatic (show of knowledge): \
`trimmomatic PE $rna/ERR2036629_1.fastq.gz $rna/ERR2036629_2.fastq.gz $rna/ERR2036630_1.fastq.gz $rna/ERR2036630_2.fastq.gz \
$rna/ERR2036631_1.fastq.gz $rna/ERR2036631_2.fastq.gz $rna/ERR2036632_1.fastq.gz $rna/ERR2036632_2.fastq.gz \
$rna/ERR2036633_1.fastq.gz $rna/ERR2036633_2.fastq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 MINLEN:36` \

_PE_: specifies that the input files are pair-end reads \
_$rna/ERR2036629_1.fastq.gz $rna/ERR2036629_2.fastq.gz_: first pair of forward and reverse strand reads \
_ILLUMINACLIP:TruSeq3-PE.fa:2:30:10_: specifies adapter sequences to be removed from the reads using adapter trimming. TruSeq3-PE.fa refers to the adapter file containing the sequences. 2:30:10 represents the settings for mismatch, palindrome clip threshold, and simple clip threshold, respectively. \
_LEADING:3_: trims bases from the beginning of a read if the quality drops below the specified threshold (3 in this case). It removes low-quality bases from the leading end. \
_TRAILING:3_: Trims bases from the end of a read if the quality drops below the specified threshold \
_MINLEN:36_: Discards reads that are shorter than the specified length (36 in this case) \

After trimming, the quality needs to be assessed again. That is done by using FastQC software.

The command used for FastQC: \

`fastqc -o /domus/h1/alaj6940/Genome_Analysis_Project_2_Ajangu/Analysis/02_rna_processing/ -t 10 /domus/h1/alaj6940/Genome_Analysis_Project_2_Ajangu/Data/2_Christel_2017/RNA_trimmed_reads/*` \




