DNA sequencing is a fundamental technique in molecular biology and genetics, allowing scientists to determine the precise order of nucleotides within a DNA molecule. The data generated from sequencing can be vast and complex, often requiring manipulation and analysis to extract meaningful biological insights.

### FASTA/FASTQ

DNA sequence data is often stored in two standard formats: FASTA and FASTQ. Both formats are used to represent nucleotide sequences, but they differ in the type of information they contain.

#### FASTA

The FASTA format is a text-based format for representing either nucleotide sequences or peptide sequences. It is widely used for exchanging biological sequence data.

* The sequence identifier starts with a '\>' symbol, followed by the sequence name and optionally, additional annotation.
* The sequence itself starts on the line immediately following the identifier and continues until another '\>' symbol is encountered, indicating the start of a new sequence.

**Demo Case:**

```text
>Sequence1
ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG
>Sequence2
GTCGTAATGTGTGTAAATTGAGCAGTGTGTTTTT
```

Where:

* `>Sequence1` and `>Sequence2` are the identifiers for two different sequences.
* The lines following each identifier contain the actual nucleotide sequences.

#### FASTQ

The FASTQ format is an extension of the FASTA format and is used to store both biological sequences and their corresponding quality data. It is commonly used in next-generation sequencing (NGS) data.

**Format:**

* The format consists of four lines per sequence:

  1. The beginning of the sequence identifier, preceded by a '@' symbol.
  2. The raw sequence letters.
  3. A '+' symbol, sometimes followed by the same identifier or a similar comment.
  4. The quality scores, which are ASCII characters representing the probability of a sequence being incorrect.

**Demo Case:**

```text
@Sequence1
ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG
+
IIIIIIIIIIIIIIIIIIIIIIIIIII9@B2@@@B2@B2@B2@
+Sequence1_quality
CCCFFFFFHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHHH
```

Where:

* `@Sequence1` is the identifier for the sequence.
* The second line contains the actual nucleotide sequence.
* The third line starts with a '+' symbol and is followed by the quality scores, which are encoded as ASCII characters. The quality score line must have the same number of characters as the sequence line.
* The fourth line is optional and often contains additional information about the quality scores, such as the ASCII-offset used.

Quality scores in FASTQ files are typically encoded as ASCII characters, where the ASCII value minus 33 gives the Phred quality score. A higher Phred score indicates a higher probability that the corresponding base call is correct.

Both FASTA and FASTQ formats are plain text, which makes them easy to manipulate with various bioinformatics tools and scripts.

However, direct manipulation or editing of these files should be avoided. We require tools for data manipulation due to the following considerations:

* **Data Volume**: Modern sequencing technologies generate enormous amounts of data. Tools are needed to manage, filter, and process this data efficiently.
* **Data Quality**: Sequencing data can contain errors and those information is stored as en-coded Phred scores. Tools help in de-code those infromation for quality control, trimming, and error correction to ensure the accuracy of downstream analyses.
* **Data Standardization**: Different sequencing platforms and experiments can produce data in various formats. Standardization is crucial for comparing and integrating data from different sources.
* **Reproducibility**: Scientific research relies on reproducibility. Tools that can handle sequencing data consistently and reliably are essential for validating results across different studies.

### SeqKit

We introduce SeqKit due to its versatility and performance. It offers over 38 subcommands for practical functions, making it a Swiss Army Knife for sequence and alignment processing. Some of its key features include:

* **Ultrafast Performance**: SeqKit is designed to handle large datasets quickly, which is crucial for time-sensitive research.
* **Ease of Use**: It supports seamless parsing of both FASTA and FASTQ formats and can work with compressed files, making it easy to integrate into pipelines.
* **Reproducible Results**: SeqKit allows for configurable random seeds in certain commands, ensuring that results can be reproduced.
* **Customizability**: It supports custom sequence ID via regular expressions and multiple threads for parallel processing.
* **Cross-Platform Compatibility**: SeqKit is available for multiple platforms, including Linux, Windows, and macOS, and can be installed without dependencies, making it accessible to a wide range of users.

Learn more about [SeqKit](https://bioinf.shenwei.me/seqkit/).

![seqkit](images/seqkit2.jpg)

### SeqKit usage practice

Remember that we just download a batch of FASTQ files from Covid-19 dataset yesterday? Let's use them as input for following practice.

#### 1. Go to our working path (folder)

```bash
cd ~/BestPractices4Pathogenomics/PRJNA636748
```

Check and make sure we already have fastq files by listing them:

```bash
$ ls SRA
SRR14707730.fastq  SRR16298722.fastq  SRR19051760.fastq  SRR23318860.fastq
SRR14736722.fastq  SRR16298805.fastq  SRR19051863.fastq  SRR24152024.fastq
SRR16298506.fastq  SRR17006792.fastq  SRR22019447.fastq  SRR27676316.fastq
SRR16298563.fastq  SRR17712415.fastq  SRR22019449.fastq
```

You can pick any of them as our input fastq.

#### 2. Get the environment ready

If you haven't installed your own `conda` after yesterday's practice. You can continuely using my `conda` by following commands.

2.1 source my conda:

```bash
source /home/fangchao/conda_init.sh
```

2.2 Then activate the `QC` env:

```bash
conda activate QC
```

I already install `seqkit` in this env so we can directly go ahead.

#### 3. Input and output files

Seqkit accepts input data from standard input (STDIN) and plain or gzip-compressed files. Files can be given via positional arguments or the flag `--infile-list`. For example:

```bash
seqkit seq SRA/SRR14707730.fastq SRA/SRR14736722.fastq

ls SRA/* > file-list.txt	# Writing all SRA fastq path and filenames into file-list.txt
seqkit seq --infile-list file-list.txt

seqkit seq --infile-list <(find SRA -name "*.fastq")
```

Result are printed to standard ouput (STDOUT) by default, you can also specify the output file via the flag `-o/--out-file`. The file name extension `.gz` is automatically recognized. For example:

```bash
seqkit seq SRA/SRR14707730.fastq -o SRA/SRR14707730.fastq.gz

seqkit grep -f IDs.txt read_1.fq.gz -o dir/read_1.fq.gz
```

Seqkit utlizies the [pgzip](https://github.com/klauspost/pgzip) package to read and write gzip file, and the outputted gzip file would be slighty larger than files generated by GNU `gzip`.

### head

Let's grab some sequences from previously downloaded covid-19 dataset in fasta format as input fasta files:

```bash
seqkit head -n 10 /home/fangchao/database/ncbi_dataset/data/rename_genomic.fna -o SARS-10.fasta
```

### Sequence ID

By default, most softwares, including `seqkit`, take the leading non-space letters as sequence identifier (ID). For example,

| FASTA header                                    | ID                                 |
| ------------------------------------------------| -----------------------------------|
| \>123456 gene name                              | 123456                             |
| \>longname                                      | longname                           |
| \>gi\|110645304\|ref\|NC\_002516.2\| Pseudomona | gi\|110645304\|ref\|NC\_002516.2\| |

But for some sequences from NCBI, e.g. `>gi|110645304|ref|NC_002516.2| Pseudomona`, the ID is `NC_002516.2`. In this case, we could set sequence ID parsing regular expression by global flag `--id-regexp "\|([^\|]+)\| "` or just use flag `--id-ncbi`. If you want the `gi` number, then use `--id-regexp "^gi\|([^\|]+)\|"`.

```bash
# print the original header line
seqkit seq -n SARS-10.fasta

# match only strings with words, numbers and dots as id
seqkit seq -n -i --id-regexp "([\w\.]+)| " SARS-10.fasta

# match only numbers as id
seqkit seq -n -i --id-regexp "(\d+)| " SARS-10.fasta
```

### FASTA index

For some commands, including subseq, split, sort and shuffle, when input files are (plain or gzipped) FASTA files, FASTA index would be optional used for rapid access of sequences and reducing memory occupation.

ATTENTION: the .seqkit.fai file created by SeqKit is a little different from .fai file created by samtools. SeqKit uses full sequence head instead of just ID as key.

```bash
seqkit faidx SARS-10.fasta

cat SARS-10.fasta.fai
```

### stats

```bash
seqkit stats SARS-10.fasta

seqkit stats -a SARS-10.fasta
```

The `-a` option will generate all statistics, where the columns mean:
  1.  file      input file, "-" for STDIN
  2.  format    FASTA or FASTQ
  3.  type      DNA, RNA, Protein or Unlimit
  4.  num_seqs  number of sequences
  5.  sum_len   number of bases or residues       , with gaps or spaces counted
  6.  min_len   minimal sequence length           , with gaps or spaces counted
  7.  avg_len   average sequence length           , with gaps or spaces counted
  8.  max_len   miximal sequence length           , with gaps or spaces counted
  9.  Q1        first quartile of sequence length , with gaps or spaces counted
  10. Q2        median of sequence length         , with gaps or spaces counted
  11. Q3        third quartile of sequence length , with gaps or spaces counted
  12. sum_gap   number of gaps
  13. N50       N50. https://en.wikipedia.org/wiki/N50,_L50,_and_related_statistics#N50
  14. N50_num   N50_num or L50. https://en.wikipedia.org/wiki/N50,_L50,_and_related_statistics#L50
  15. Q20(%)    percentage of bases with the quality score greater than 20
  16. Q30(%)    percentage of bases with the quality score greater than 30
  17. AvgQual   average quality
  18. GC(%)     percentage of GC content


Practice more usage of SeqKit: [Usage and Examples](https://bioinf.shenwei.me/seqkit/usage/#quick-guide)