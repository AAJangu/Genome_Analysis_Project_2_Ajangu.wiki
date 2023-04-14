# Introduction & Aim of the project

_Leptospirillum ferriphilum_ is a type of bacteria known for its acidophilic and iron-oxidizing properties that enable it to thrive in extremely acidic and metal-rich environments. This bacterium is of great interest to scientists due to its crucial role in the process of bioleaching, a method used to extract metals from ores that is more environmentally friendly than traditional mining practices.

Despite its importance, a complete genome for _L. ferriphilum_ was not available, which made it challenging to study its metabolism and adaptations to the harsh conditions commonly present in these environments. This gap in knowledge led the authors of the paper, Christel _et al._, to undertake a comprehensive analysis of the _L. ferriphilum_ genome, transcriptome, and proteome to better understand how this bacterium functions and survives: identify genes involved in nitrogen fixation, metal resistance, pH homeostasis, and oxidative stress management.

The authors completed the whole genome sequencing and _de novo_ genome assembly, and obtained the transcriptome data from two different cultures of L. ferriphilum, using differential expression analysis. It is a method used for comparing the levels of gene expression between different conditions or samples. In this study, it was used to identify differences in gene expression between L. ferriphilum growing in continuous cultures (with Fe2+) and in bioleaching cultures (containing chalcopyrite, CuFeS2, making the environment similarly acidic as it is an abundant ferric mineral found in biomining environments).

The objective of this project is to repete some of the analysis in Christel _et al._ paper “Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilumT” (excluding proteome) in order to learn the process of project planning and execution along with different bioinformatics methods used in the process.

# Methods

Two different analysis will be performed in order to fulfill the aims of this project. 
### _De novo_ genome assembly with structural and functional annotation
Here, genomic data from long-read whole-genome sequencing (produced with PacBio) will be used along with the fully assembled genome to infer synteny with a closely-related species and assembly quality assessment. 
### Differential expression analysis
This analysis will be based on the paired reads from RNAseq data (obtained with Illumina) from the two different _L. ferriphilum_ cultures.

## 1. _De novo_ genome assembly and annotation

_Table 1: Analysis of PacBio DNA raw reads_
| Analysis            | Software     | Expected running time       |
|---------------------|--------------|-----------------------------|
| 1.1 Genome assembly | Canu         | ~ 11.5h (2 cores)           |
| 1.2 Assembly evaluation | Quast     | < 15min (1 core)           |
| 1.3 Assembly evaluation | MUMmerplot | < 5min (1 core)           |
| 1.4 Annotation      | Prokka       | < 5min (2 cores)            |
| 1.5 Extra credit: Annotation      | eggNOGmapper | ~ 1h (HMM algorithm)         |
| 1.6 Synteny comparison* | blastn*    | -                            |

*Artemis Comparison Tool might be used with blastn \
 \
** Extra analysis might be done with the availability of time, including: \
● Assembly refinement and comparison with other software \
● Annotation refinement (verification and improvement) \
● Comparative genomics: comparison of genes in common with 1 or more species \
● Identification of other sequences within the genome (promoters, repeats, mobile elements, …) \
● Deeper analysis of the differential expression results: e.g. thorough evaluation of
systems and genes that are differentially expressed, comparison with the results in
the published paper

## 2. Differential expression analysis
_Table 2: Analysis of Illumina transcriptome raw reads_
| Analysis                              | Software                | Expected running time                 |
|---------------------------------------|-------------------------|---------------------------------------|
| 2.1 Quality check 1                   | FastQC                  |                                       |
| 2.2 Reads pre-processing              | Trimmomatic             | ~ 15min per file, (2 cores)           |
| 2.3 Quality check 2 and comparison    | FastQC                  |                                       |
| 2.4 Extra credit: Assembly evaluation | MUMmerplot              | ~ 5min (1 core)                       |
| 2.5 Aligning to assembly              | BWA                     | ~ 5h (2 cores)                        |
| 2.6 Read counting                     | HTSeq                   | ~ 8h                                  |
| 2.7 Differential expression analysis  | Deseq 2 (R library)     | ~ 8h                                  |

# Data management
_Table 3: Data management table featuring the data, its type, source as a link and size in GB_
| Analysis | Data                    | Type                             | Source       | Size  |
|----------|-------------------------|----------------------------------|--------------|-------|
| 1        | PacBio SMRT cells       | DNA, Whole Genome Sequencing     | SRA [ERP023978](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=ERP023978&o=acc_s%3Aa) | 2.5GB |
| 2        | Illumina HiSeq2500 lane | RNA, Transcriptome Sequencing    | SRA [ERP024141](https://trace.ncbi.nlm.nih.gov/Traces/study/?acc=ERP024141&o=acc_s%3Aa) | 25GB  |

# Data Organiation

The initial unprocessed data is stored via a soft link in the UPPMAX project directory with all the large files produced by the analyses. Meanwhile, the smaller outputs like log files, code, etc. are available on this GitHub repository, which is cloned both at UPPMAX and on my local computer. Tree structure below illustrates that each analysis will be assigned a unique numerical code that is referenced in all related files.

* Project_files 
    * analysis
        * 01_assembly_canu ...
        * 02_assembly_canu ... #if new ones are necessary
    * skripts
        * 01_assembly.sh
          ...
    * data
        * metadata
            * DNA_metadata.csv
            * RNA_metadata.csv
        * DNA_raw_data
            ...
        * RNA_raw_data
            ...

# Time plan
_Table 4: Initial timetable for the tasks performed in the project (as of 29/03/23)_
| Week       | Task                                              | Deadline          |
|------------|---------------------------------------------------|-------------------|
| 23/3       | Seminar                                           |                   |
| 29/3       | Read article/Project Planning                     |                   |
| 31/3       | Finalise project plan/start assembly(1.1,1.2,1.3) | Project plan done |
| 12/4       | Assembly/annotation(1.4,1.5,1.6)                  |                   |
| 14-18/4    | RNAseq pre-processing and quality (2.1, 2.2, 2.3, 2.4) | Assembly, Annotation, Synteny |
| 20-25/4    | Aligning (2.5)                                    |                  |
| 26/4       |                                                   |                  |
| 27/4-1/5   | Diff. expr. analysis (2.5)                        | Comparative genomics |
| 2/5        | Compulsory lab                                    | Compulsory lab   |
| 3-10/5     | Read counting and Differential expression analysis (2.5)            | RNA mapping      |
| 11/5       |                                                   |                  |
| 12-15/5    | Finish github and prepare presentation            | Submit to Studium|
| 23/5       | Oral Presentation                                 | Project finished |



