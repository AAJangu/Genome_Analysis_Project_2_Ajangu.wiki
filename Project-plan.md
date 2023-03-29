# Introduction & Aim of the project
***
_Leptospirillum ferriphilum_ is a type of bacteria known for its acidophilic and iron-oxidizing properties that enable it to thrive in extremely acidic and metal-rich environments. This bacterium is of great interest to scientists due to its crucial role in the process of bioleaching, a method used to extract metals from ores that is more environmentally friendly than traditional mining practices.

Despite its importance, a complete genome for _L. ferriphilum_ was not available, which made it challenging to study its metabolism and adaptations to the harsh conditions commonly present in these environments. This gap in knowledge led the authors of the paper, Christel _et al._, to undertake a comprehensive analysis of the _L. ferriphilum_ genome, transcriptome, and proteome to better understand how this bacterium functions and survives: identify genes involved in nitrogen fixation, metal resistance, pH homeostasis, and oxidative stress management.

The authors completed the whole genome sequencing and _de novo_ genome assembly, and obtained the transcriptome data from two different cultures of L. ferriphilum, using differential expression analysis. It is a method used for comparing the levels of gene expression between different conditions or samples. In this study, it was used to identify differences in gene expression between L. ferriphilum growing in continuous cultures (with Fe2+) and in bioleaching cultures (containing chalcopyrite, CuFeS2, making the environment similarly acidic as it is an abundant ferric mineral found in biomining environments).

The objective of this project is to repete some of the analysis in Christel _et al._ paper “Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT” (excluding proteome) in order to learn the process of project planning and execution along with different bioinformatics methods used in the process.

# Methods
***
Two different analysis will be performed in order to fulfill the aims of this project. 
> ## _De novo_ genome assembly with structural and functional annotation
> > Here, genomic data from long-read whole-genome sequencing (produced with PacBio) will be used along with the fully assembled genome to infer synteny with a closely-related species and assembly quality assessment. 
> ## Differential expression analysis
> > This analysis will be based on the paired reads from RNAseq data (obtained with Illumina) from the two different _L. ferriphilum_ cultures.

# 1. _De novo_ genome assembly and annotation

***
_Table 1__: Analysis of PacBio DNA raw reads_
| Analysis          | Software     | Expected running time       |
|-------------------|--------------|------------------------------|
| 1.1 Genome assembly | Canu         | ~ 11.5h (2 cores)            |
| 1.2 Assembly evaluation | Quast     | < 15min (1 core)             |
| 1.3 Assembly evaluation | MUMmerplot | < 5min (1 core)              |
| 1.4 Annotation      | Prokka       | < 5min (2 cores)             |
| 1.5 Extra credit: Annotation      | eggNOGmapper | ~ 1h (HMM algorithm)         |
| 1.6 Synteny comparison* | blastn*    | -                            |

*Artemis Comparison Tool, Circoletto or Satsuma might be used instead \
 \
** Extra analysis might be done with the availability of time, including: \
● Assembly refinement and comparison with other software \
● Annotation refinement (verification and improvement) \
● Comparative genomics: comparison of genes in common with 1 or more species \
● Identification of other sequences within the genome (promoters, repeats, mobile elements, …) \
● Deeper analysis of the differential expression results: e.g. thorough evaluation of
systems and genes that are differentially expressed, comparison with the results in
the published paper
***
# 2. Differential expression analysis
_Table 2__: Analysis of Illumina transcriptome raw reads_
| Analysis                              | Software                | Expected running time                 |
|---------------------------------------|-------------------------|----------------------------------------|
| 2.1 Reads pre-processing              | Trimmomatic             | ~ 15min per file, (2 cores)           |
| 2.2 Assembly evaluation               | Quast                   | ~ 15min (1 core)                      |
| 2.3 Extra credit: Assembly evaluation | MUMmerplot              | ~ 5min (1 core)                       |
| 2.4 Mapping and aligning to assembly  | BWA                     | ~ 5h (2 cores)                        |
| 2.5 Differential expression analysis  | HTSeq                   | ~ 8h                                  |

# Workflow chart
***
Illustration of the workflow for both analysis 1 and 2 in the form of an input/output workflow diagram.


