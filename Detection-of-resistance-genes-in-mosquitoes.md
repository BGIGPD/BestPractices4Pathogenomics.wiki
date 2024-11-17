Here's the markdown tutorial with a clear structure and code outputs in code blocks:

---

# Introduction

This course will guide you through detecting resistance genes in mosquitoes. With extensive insecticide use, mosquitoes are developing resistance to common treatments. By identifying and analyzing key resistance genes (such as P450, AChE, and VGSC), we can assess resistance levels in mosquito populations and improve control strategies. This course will introduce the detection workflow and relevant tools, helping you gain essential skills for resistance gene detection in mosquitoes.

**FastD** is a comprehensive platform to analyze insecticide resistance through two main mechanisms:
1. **FastD_TR** detects target-site mutations associated with insecticide resistance from RNA-Seq data.
   - Target genes include: `AChE, VGSC, RyR, nAChR`
2. **FastD_MR** detects overexpressed detoxification genes associated with insecticide resistance.
   - Target genes include: `P450, GST, CCE`

![image](https://github.com/user-attachments/assets/e9687c42-ccc1-468a-badc-cc881e560b2a)

---

## Step 1: Open Your Server and Set Up Working Directory
```bash
# Make your working directory
mkdir IR_mos
cd IR_mos
```

---

## Step 2: Download FastD
1. [Download FastD](http://www.insect-genome.com/fastd/download/download_software.html). Click on "FastD linux".
![image](https://github.com/user-attachments/assets/6eb12088-7bcc-4845-a530-2751d082347c)

2. Transfer it to the `IR_mos` directory using WinSCP.

Alternatively, you can copy the file from my directory:
```bash
cp /home/liuji/home/liuji/IR/IR_mosq/FastD_v1.0_linux.tar.gz ./
tar -xzvf FastD_v1.0_linux.tar.gz
```

---

## Step 3: Set Up the Conda Environment

Activate Conda if it's not already activated:
```bash
source ~/miniconda3/bin/activate
```

### Install Required Software

1. **Create a Conda Environment:**
   ```bash
   conda config --add channels conda-forge
   conda config --add channels bioconda
   conda config --add channels defaults
   conda create -n mq -c conda-forge r-base
   conda activate mq
   ```

2. **Install Required Packages:**
   ```bash
   conda install -c bioconda bowtie2
   conda install -c conda-forge r-ggplot2 r-ggseqlogo r-deseq2 #if it fails, we can install in R directly.
   ```

### Install R Packages (if needed)
```bash
R
# After entering the R console, run the following command
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("DESeq2")
install.packages("ggplot2")
install.packages("ggseqlogo")
```

### Quit and Save the R Environment
```bash
q()
# Save workspace image? [y/n/c]: y
```

---

## Step 4: Input and Output

### Input:
- The raw RNA-Seq reads are aligned to target gene sequences using Bowtie2, and the resulting `.sam` file is used as input.

### Output:
- `result_mutation_scaned*`: Includes mutation detection and frequency in target genes. Each file contains codons corresponding to each mutation site in the reads.

---

## Step 5: Run FastD_TR for Mutation Detection

Run the `FastD_TR.pl` script with the following command:

```bash
perl FastD_v1.0_linux/FastD_TR.pl -s Aedes_albopictus -r VGSC AChE -i 19BJYW1818.sam
```

---

## Step 6: Review Output Files

FastD generates results in the following folders:

1. **Mutation_detected_details**: Contains detailed mutation detection information, including mutation sites, types, and related genes for each sample.
   
2. **Mutation_table**: Summarizes resistance gene mutations in table format, providing an overview of detected mutations for statistical analysis.
   
3. **Mutation_visualization**: Provides visualizations of mutation distributions or proportions across samples.

*Note*: The software may not generate data in the `Mutation_visualization` folder, but the results in the first two folders are the most essential.

