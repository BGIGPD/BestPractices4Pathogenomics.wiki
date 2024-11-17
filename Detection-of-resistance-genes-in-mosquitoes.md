# Introduction
This course will guide you through detecting resistance genes in mosquitoes. With the extensive use of insecticides, mosquitoes are increasingly developing resistance to common treatments. By identifying and analyzing key resistance genes (such as P450, AChE, and VGSC), we can understand resistance levels in mosquito populations and improve control strategies. This course will introduce the detection workflow and relevant tools, helping you gain essential skills for resistance gene detection in mosquitoes.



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
cd FastD_v1.0_liunx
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

```

