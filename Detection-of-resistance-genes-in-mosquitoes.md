if you don't activate conda, please run this command first.
```bash
source ~/miniconda3/bin/activate
```

```bash
conda create -n mq -c conda-forge r-base
conda activate mq
conda config --add channels conda-forge
conda config --add channels bioconda
conda config --add channels defaults
```

```
conda install -c bioconda bowtie2
conda install -c conda-forge r-ggplot2 r-ggseqlogo r-deseq2#if can't install, we need to use R.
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

```
tar -xzvf FastD_v1.0_linux.tar.gz
cd FastD_v1.0_liunx
```

