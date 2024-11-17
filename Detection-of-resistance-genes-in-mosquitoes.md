# Introduction
This course will guide you through detecting resistance genes in mosquitoes. With the extensive use of insecticides, mosquitoes are increasingly developing resistance to common treatments. By identifying and analyzing key resistance genes (such as P450, AChE, and VGSC), we can understand resistance levels in mosquito populations and improve control strategies. This course will introduce the detection workflow and relevant tools, helping you gain essential skills for resistance gene detection in mosquitoes.

FastD is a comprehensive platform to analyze insecticide resistance. According to two main mechanisms of insecticide resistance, FastD includes two pipelines for detecting two kinds of resistant genotypes:

1. FastD_TR is a tool to detect insecticide resistance associated target-site mutations from RNA-Seq data.

`AChE、VGSC、RyR、nAChR`

2. FastD_MR is a tool to detect insecticide resistance associated overexpressed detoxification genes from RNA-Seq data.

`P450、GST、CCE`
# Open your server
```bash
#make your work directroy
mkdir IR_mos
cd IR_mos
```
# FastD Download
[download](http://www.insect-genome.com/fastd/download/download_software.html).Clik "FastD linux", then transfer it to IR_mos file via winscp
![download](https://github.com/user-attachments/assets/f485d045-67f5-4878-8e95-62f3cebb8564)
Of course, in this tutorial, you can directly copy my download file
```bash
cp /home/liuji/home/liuji/IR/IR_mosq ./
tar -xzvf FastD_v1.0_linux.tar.gz
```



if you don't activate conda, please run this command first.
```bash
source ~/miniconda3/bin/activate
```
# Prerequisites
- R (version 3.4.0 or later versions) and R packages (ggplot2, ggseqlogo and DESeq2)
- Python (version 2.6 or later versions)
- Bowtie2 (version 2.2.9 or later version)

```bash
conda config --add channels conda-forge
conda config --add channels bioconda
conda config --add channels defaults
conda create -n mq -c conda-forge r-base
conda activate mq
```

```
conda install -c bioconda bowtie2
conda install -c conda-forge r-ggplot2 r-ggseqlogo r-deseq2#if it can't install, we need to install using R.
```

```
R
# After entering the R console, run the following command
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("DESeq2")
```
```
install.packages("ggplot2")
install.packages("ggseqlogo")
```
quit and save the environment
```bash
q()
#Save workspace image? [y/n/c]: y
```
Input:
The raw reads in RNA-Seq data are used to map with target gene sequences using bowtie2. The result sam file was submitted as input data.

Output:

result_mutation_scaned*


The FastD_TR result including the mutations in targets and their frequency.
result_mutation_scaned*
The codons in reads corresponding each mutation site is listed in the *.txt file.

```
perl FastD_v1.0_linux/FastD_TR.pl  -s Aedes_albopictus -r VGSC AChE -i 19BJYW1818.sam
```
1.  Mutation_detected_details: This folder contains detailed mutation detection information, usually listing specific mutation sites, mutation types, and related genes detected in each sample. It helps in-depth analysis of individual gene mutations.  
2.  Mutation_table: This folder stores tables summarizing resistance gene mutations, presenting results in a clearer format for a quick overview of whether specific gene mutations are present in each sample. These tables are convenient for further statistical and filtering analyses.
3.  Mutation_visualization: This folder includes visualizations of mutation detection, such as mutation distribution graphs or mutation type proportions, providing a visual overview of mutation trends and differences across samples

There were some problems with the software. The third folder had no results, but it didn't matter. The most important thing to us was the results of the first two folders