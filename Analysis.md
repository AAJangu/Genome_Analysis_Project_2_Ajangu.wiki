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
-_useGrid_ is set to false so that only one node would be used in computing 

* [Canu code](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/blob/main/Code/01_Canu_codes/01_assembly_canu_DNA_raw_data.sh)

# 2. Quality assessment (DNA assembly)

The quality of the assembly was checked with Quast, an important step before moving forward with the analysis. It was run with a reference genome to provide the best results. Reference genome was obtained from the article. 

The command used for Quast: \
`quast.py $canu_product -o . -R $reference` \
-_o_ sets the output directory \
-_R_ sets the reference genome file 

* [Quast code](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/blob/main/Code/01_Quast_codes/01_quast_qcontrol.s) 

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
--_addgenes_ to include predicted genes in the annotation output 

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

This was further validated using EggNOG-mapper's [online server](http://eggnog-mapper.embl.de/) where the Prokka output data was used (.gff file containing all the proteins in the nucleotide format). EggNOG-mapper provided a .csv file with descriptions of the genes. They match in majority of cases, some genes were excluded that were deemed to be hypothetical proteins by Prokka. 

[EggNogmapper .csv file with all the genes and descriptions](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/blob/main/Eggnoggmapper/out_emapper_annotations.xlsx)

All the genes that were mentioned in the papers were also found in this validation file.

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
$rna/ERR2036633_1.fastq.gz $rna/ERR2036633_2.fastq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 MINLEN:36` 

_PE_: specifies that the input files are pair-end reads \
_$rna/ERR2036629_1.fastq.gz $rna/ERR2036629_2.fastq.gz_: first pair of forward and reverse strand reads \
_ILLUMINACLIP:TruSeq3-PE.fa:2:30:10_: specifies adapter sequences to be removed from the reads using adapter trimming. TruSeq3-PE.fa refers to the adapter file containing the sequences. 2:30:10 represents the settings for mismatch, palindrome clip threshold, and simple clip threshold, respectively. \
_LEADING:3_: trims bases from the beginning of a read if the quality drops below the specified threshold (3 in this case). It removes low-quality bases from the leading end. \
_TRAILING:3_: Trims bases from the end of a read if the quality drops below the specified threshold \
_MINLEN:36_: Discards reads that are shorter than the specified length (36 in this case) 

After trimming, the quality needs to be assessed again. That is done by using FastQC software.

The command used for FastQC: 

`fastqc -o /domus/h1/alaj6940/Genome_Analysis_Project_2_Ajangu/Analysis/02_rna_processing/ -t 10 /domus/h1/alaj6940/Genome_Analysis_Project_2_Ajangu/Data/2_Christel_2017/RNA_trimmed_reads/*` 

-_o_ sets the output directory \
-_t_ sets the numbers of cores at work 

*[FastQC](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/blob/main/Code/02_FastQC/02_fastqc_rna_trimmed.sh)

FastQC contains results in HTML format, producing .html files with plots for each read and .zip files. To collect the results, MultiQC is used, which combines the plots to a single plot. Results are shown below: 

![fastqc_per_base_sequence_quality_plot (1)](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/assets/74135842/6d5395ad-7f18-4643-9fb8-6a2afb294898) \
Figure 3. Mean Quality Scores. Graph shows the phred quality score for the paired end trimmed reads. All the reads have good scores. 

![fastqc_adapter_content_plot](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/assets/74135842/b66a33c9-7470-4ba3-b90c-6016cd3aaf0c) \
Figure 4. Adapter Content. It shows that most of the adapters have been removed and only a few sequences are present, which can be neglected. 

Trimming has infact provided the necessary quality of reads, and can be used for further analysis. 

# 6. RNA mapping

The trimmed reads are used to map to our genome at hand and count the number of alignment of each gene. Here, BWA tools are used. BWA-MEM algorithm deals best with sequences between 70bp to 1 Mbp in length. 

BWA-MEM requires us to index the genome. The genome used is the one assembled with Canu.

The command for indexing: \
`bwa index $dna_assembled -p canu_index.fasta` \
_$dna_assembled_ is the path to the canu .fasta file \
-_p_ sets the prefix to all the produced files 

BWA produces alignment in .sam or .bam files, which can be sorted with samtools. The sorted alignment then can be used in HTSeq to get the count information of each gene. HTSeq requires .gff (with fasta sequences removed), which us is one of the many output files of Prokka. 

The command for BWA-MEM, Samtools, HTSeq (looped for all the 5 forward-reverse pairs): \

`for i in {29..33}
do
bwa mem -t 10 "$index_file" \
"$rna_tr/ERR20366${i}_P1.trim.fastq.gz" "$rna_tr/ERR20366${i}_P2.trim.fastq.gz" | samtools sort \
-o "ERR20366${i}.bam" 
htseq-count -t CDS -i ID -f bam -s no -r pos "ERR20366${i}.bam" "$prokka_gff" > "02_output_ERR20366${i}.txt"
done` 

-_t_ on BWA-MEM sets the number of threads \
-_t_ on HTSeq is to count which gene has CDS feature \
-_i_ format of the identity identifier ## \
-_s_ makes HTSeq consider reads that map on the either strand, not just the correct one \
-_f_ sets the format of the input file \
-_r pos_ tells HTSeq that input file is a sorted .bam file 

| Experiment ID           | File ID     | Culture type    | 
|-------------------------|-------------|-----------------| 
| LNU-LXX9-Si00-CnA-P-B7-R1 | ERR2036629 | Continuous      | 
| LNU-LXX9-Si00-CnA-P-B1-R1 | ERR2036630 | Continuous      | 
| LNU-LXX-Si00-14B-P-R1    | ERR2036631 | Biomining        | 
| LNU-LXX-Si00-14C-P-R1    | ERR2036632 | Biomining        | 
| LNU-LXX9-Si00-CnA-P-B6-R1 | ERR2036633 | Continuous      | 

Table 1. Experiment ID, corresponding RNA reads file ID and culture type for each experiment (5).

The analysis is only conducted for paired trimmed reads, since they contain they are the most high quality and contain the most of the reads. Forward and reverse reads were used in pairs with a for loop in the previous command. 

The results from HTSeq contain a tabulated .txt files (5) for each reads pair, containing genes and their mapping counts. 

# 7. Differential expression analysis

Finally, differential expression analysis is conducted to find the difference in gene expression between the two conditions - continuous culture with Fe2+ and biomining culture with CuFeS2 - in which the bacteria were grown. This analysis is done in R using the output from HTSeq and DESeq2 package. The input for DESeq2 is created with the instructions from this [manual](http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html). The two input files for DESeq2 are table with conditions made into a vector containing lables of the culture types in the same order as in Table 1 and a count table which both can be seen from the [R script](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/blob/main/Code/02_Deseq2/deseq2.R) used for DESeq2. 

Summary: \
> out of 2481 with nonzero total read count \
> adjusted p-value < 0.1 \ 
> LFC > 0 (up)       : 388, 16% \
> LFC < 0 (down)     : 380, 15% \
> outliers [1]       : 0, 0% \
> low counts [2]     : 0, 0% \
> (mean count < 7) \
> [1] see 'cooksCutoff' argument of ?results \
> [2] see 'independentFiltering' argument of ?results 

It is shown that 768 genes are expressed differentially, which is almost 1/3 of the total genes present in _Leptospirillum ferriphilum_. 

![significant_expression_down_up_biomining_vs_continuous](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/assets/74135842/981a6d4f-843e-4f07-b096-0b41674b3dd2) \
Figure 4. Volcano plot.

It is centered around 0 which represents our reference aka continuous medium, and everything on the sides represents either downregulated genes on the left with the blue colour or upregulated on the right with the red colour. Both are surprisingly even.

![PCA plot](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/assets/74135842/2d659835-53ad-496e-861c-fcfd724d9453) \
Figure 5. PCA plot of the two culture experiment. 

PCA plot here shows that growth medium does in fact have an effect as seen here via the groupings, 87% of the variance is covered by PC1 which indicates the difference between the conditions and thus the cultures and 9% by PC2 which might be difference between the samples due to probably environmental reasons to give a guess. 

![heatmap](https://github.com/AAJangu/Genome_Analysis_Project_2_Ajangu/assets/74135842/ed8ee294-dab3-45f7-89b8-b46477b6a601) \
Figure 6. Heatmap of the 20 significant genes with the most change between the two growth conditions. 

Gene descriptions were taken from the EggNOGmapper's .csv file, which contains all the annotated genes. 

1) This gene is belongs to the small heat shock protein (HSP20) family. It is interesting, perhaps there is something more than just the temperature that triggers that heat shock protein, it is very highly expressed in biomining environment, while either very downregulated or still rather suppressed in continuous compared to biomining 
3) Gene has oxidoreductase activity, acting on a heme group of donors, oxygen as acceptorthe presents of Fe2+. Here it makes sense that it activates, it's the main way it makes energy.

The last ones are similarly downregulated in both, the last 4 being hypothetical ones entirely.

The genes presented here were not the same ones presented in the paper, but the ones from paper do exist in the annotation validation file produced by EggNogmapper.

# 8. Results and discussion
The aim of this project was to replicate and compare as many results from the paper by _Christel et al_ as possible. There are many similarities between our results and the ones from the paper, but the difference in the analysis and parameters used for would count for changes in the results.




