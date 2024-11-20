# example:Surveillance of Bat Coronaviruses in Kenya: Identifying Relatives of Human Coronaviruses NL63 and 229E and Their Recombination History

## Background

Africa is recognized as a major hotspot for zoonotic emerging diseases. With its rich biodiversity, the continent is home to a multitude of bat species, several of which are known to harbor important zoonotic diseases such as Marburg hemorrhagic fever and rabies. Our initial screening efforts have revealed the presence of diverse coronaviruses (CoVs) in African bats, including samples collected in the southern regions of Kenya and other African countries like South Africa, Nigeria, and Ghana. Recent studies have further provided compelling evidence that HCoV-229E has its origins in bat viruses circulating in Africa, highlighting the zoonotic potential of bat-borne CoVs from this continent.

## Data Introduction

In this study, we analyzed 30 metatranscriptome sequencing datasets from Kenyan bats to identify relatives of human coronaviruses and to explore their recombination history.

## Methodology

### 1. Filtering

#### [1.1: Clean reads with fastp](Readqualitycontrolandreadassembly)

```bash
fastp --detect_adapter_for_pe \\
      --dedup \\
      --dup_calc_accuracy 3 \\
      --dont_eval_duplication \\
      --qualified_quality_phred 20 \\
      --n_base_limit 5 \\
      --average_qual 20 \\
      --length_required 50 \\
      --low_complexity_filter \\
      --correction \\
      --thread 8 \\
      -i sample_test_r1.fq.gz \\
      -o  sample_test_r1.fastp.fq.gz \\
      -I sample_test_r2.fq.gz\\
      -O  sample_test_r2.fastp.fq.gz \\
      --json sample_test.json \\
      --html  sample_test.html
```

#### [1.2: Remove rRNA with Bowtie2](HostReadsandrRNAReadsRemoval)

```bash
bowtie2 --local --threads 8 -1 sample_test_r1.fastp.fq.gz -2 sample_test_r2.fastp.fq.gz -x ./rRNA -S sample_test.rRNA.sam --un-conc-gz ./sample_test
mv sample_test.1 sample_test.cleanreads.1.fq.gz
mv sample_test.2 sample_test.cleanreads.2.fq.gz
```

### [2. Assembly](Readqualitycontrolandreadassembly)

```bash
megahit --memory 20000000000 --min-contig-len 300 -t 12 --out-dir ./megahit --out-prefix sample_test -1 ./sample_test/sample_test.cleanreads.1.fq.gz -2 ./sample_test/sample_test.cleanreads.2.fq.gz
perl -pe 's/^>/>sample_test-/' ./sample_test/megahit/sample_test.contigs.fa > ./sample_test/megahit/sample_test_addname.fna
```

### [3. Virus Identification](VirusIdentificationandQualityAssessment)

#### Step 3.0 Using seqkit to filter contigs with insufficient length

```bash
seqkit seq -m 1000 sample_test_addname.fna > sample_test_addname_gt1k.fna
```

#### Step 3.1 Using getORF to find all ORF translates from all assembled contigs

```bash
getorf -sequence sample_test_addname_gt1k.fna -outseq sample_test_addname_gt1k.orfs.faa -find 0 -table 1 -minsize 600
```

#### Step 3.2 Using HMMsearch to search those ORF translates onto RdRp profiles to find markerprotein

```bash
hmmsearch --cpu 20 --noali -o /dev/null --tblout hmmsearch.tblout -E 1e-5 /home/renzirui/database/RdRp_profiles/RdRp_HMM_profile_CLUSTALO.db sample_test_addname_gt1k.orfs.faa
```

#### Step 3.3 Fetch the sequence ID with those significant hit to RdRp profiles

```
cat hmmsearch.tblout | grep -v '#' | awk '{print $1}' > significant_hitID.list
```

#### Step 3.4 Mapping those ORF sequence ID into its contig nucleotide ID

```bash
cat significant_hitID.list | perl -ne '@a=split/_/; $out=join('_',@a[0,$#a-1]); print "$out\n"' > significant_hitID_contigid.list
```

#### Step 3.5 Grep those contigs with hallmark genes (RdRp) from all assemblies

```bash
seqkit grep -f significant_hitID_contigid.list sample_test_addname_gt1k.fna > hitRdRp_contigs.fna
```

#### Step 3.6 Primitive viral contig classification using VirusHost Database

```bash
diamond blastx -o blastx_vhdbcds_results.txt -d <PATH_TO_YOUR_VHDB_DIAMOND_INDEX> -q hitRdRp_contigs.fna --threads 8 --sensitive --max-target-seqs 1 --evalue 1E-5 --block-size 2.0 --index-chunks 1 --outfmt 6 qseqid qlen sseqid slen qstart qend sstart send evalue bitscore length pident mismatch gaps stitle qcovhsp scovhsp
```

#### Step 3.7 Fetch the viral sequence matched to the Vertebrate-associated viruses

```bash
cat blastx_vhdbcds_results.txt | grep Vertebrata | awk '{print $1}' > vertebrate_contigID.list
seqkit grep -f vertebrate_contigID.list hitRdRp_contigs.fna > vertebrate_assoc_viruses.fna
```

#### Step 3.8 run checkv

```bash
checkv end_to_end hitRdRp_contigs.fna output_directory -t 16
```

### [4. Phylogenetic Tree Construction](Constructionofevolutionarytree)

The construction of a viral phylogenetic tree can be done using either the whole genome or signature genes. Since the RNA-dependent RNA polymerase (RdRp) protein is relatively conserved among RNA viruses, it is commonly used for building phylogenetic trees.

#### 4.1 download  background genome Data

You can download these sequences at NCBI by searching for their IDs.

![](images/Download.png)

You can also use NCBI's web tool [Batch Entrez](https://www.ncbi.nlm.nih.gov/sites/batchentrez) to batch download.

![](images/Batch_Entrez.png)

#### 4.2 RDRP BLAST Database Creation and Search

```bash
makeblastdb -in rdrp.faa -dbtype prot -out ./blast_db/rdrp
blastx -query beta_rdrp.fasta -db ./blast_db/rdrp -out results.txt -outfmt 6 -evalue 1e-5
```

#### 4.3 Sequence Extraction

```bash
#!/bin/bash

awk '{print $1,$7,$8}' results.txt > ID_begin_end.txt

FASTA_FILE="beta_rdrp.fasta"
ID_FILE="ID_begin_end.txt"
OUTPUT_FILE="extracted_sequences.fasta"

> $OUTPUT_FILE

while read -r ID BEGIN END; do
    seqkit subseq --chr $ID -r $BEGIN:$END $FASTA_FILE >> $OUTPUT_FILE
done < $ID_FILE
```

#### 4.4 Phylogenetic Tree Construction

Align the extracted sequences using MAFFT.
Trim the aligned sequences to remove poorly aligned regions using TrimAl.
Construct a phylogenetic tree using IQ-TREE.

```bash
mafft --auto extracted_sequences.fasta > extracted_sequences_aln.fasta
trimal -in extracted_sequences_aln.fasta -out extracted_sequences_aln_trimal.fasta -gt 0.8 -cons 5
mkdir iqtree 
iqtree -s extracted_sequences_aln_trimal.fasta --prefix ./iqtree/betacoronaviruses -T 4 --mem 3G --ufboot 1000 --boot-trees
```

### [5. Viral Genome Annotation](VirusGenesAnnotation)

Viruses, despite their great abundance and significance in biological systems, remain largely mysterious. Indeed, the vast majority of the perhaps hundreds of millions of viral species on the planet remain undiscovered. Additionally, many viruses deposited in central databases like GenBank and RefSeq are littered with genes annotated as ‘hypothetical protein’ or the equivalent, a efficient virus discovery and annotation tool is needed to discover familiar or divergent viral sequences from user-input contigs.

#### 5.1 Viral Genome Annotation

```bash
cenotetaker3 -c ./vertebrate_assoc_viruses.fna -r my_meta_ct3 -p T
```

#### 5.2 Visulize genome map output file *.gbf

Visulize the *.gbf in **Geneious**
Also there are some other tools such as UCSC Genome Browser, IGV, SnapGene Viewer can do this, but some of them require converting the file format first.

<img width="698" alt="image" src="https://github.com/user-attachments/assets/e026d6bb-fc6c-4ef2-88be-6cb09123bf70">

<img width="361" alt="image" src="https://github.com/user-attachments/assets/d34ff027-d5e7-4b36-b4b6-259d6e05ba73">

<img width="1242" alt="image" src="https://github.com/user-attachments/assets/aca2bdcd-1da2-4658-a6d0-cb5ac52ff4c2">

<img width="1245" alt="image" src="https://github.com/user-attachments/assets/e41e2c33-0ffc-47a8-94b6-2cceeb7e986d">

### [6. Recombination Analysis](Virusrecombination)

Gene recombination is an important mechanism in the evolution of viruses, allowing for rapid genetic variation. To reveal the role of genetic mechanisms such as recombination in certain gene evolutions, recombination analysis is necessary to identify potential recombination signals and assess their reliability. This tutorial will guide beginners through the use of Simplot, a popular tool for virus recombination analysis.

#### Step 6.1: Sequence Alignment

1. Group and align sequences. It is recommended to use unique names for different reference sequence groups to facilitate automatic grouping by Simplot.
2. Save the alignment as a `.fasta` file.

#### Step 6.2: Running Simplot

1. Launch Simplot and open SeqPage. Click on "File" -> "Open" and select the saved `.fasta` file. All sequences will be selected by default.
   ![](images/Simplot_File.png)
   ![](images/simplot_2.png)
2. Change the way groups are identified    3
   ![](images/Simplot3.png)
3. Adjusting parameters :Window Size ,Step Size,Vertical Axis
4. Switch to the "Simplot" tab and click on "Command" -> "Query" and select Human_coronavirus_229E
5. The "Start Scan" button in the bottom right corner will become highlighted.
   ![](images/Simplot_results.png)

#### Step 6.3: Result Output

Simplot can save plots directly as BMP images or metafiles, but the resolution may not meet journal requirements. Therefore, it is recommended to export the data and plot it in Excel or other software.

1. Click on "File" -> "Save Chart Values as CSV" to export the data as a CSV file.
2. Open the CSV file in Excel, select the data, and insert a line chart to further beautify the plot.

### [7. Viral Quantitative Diversity Analysis](VirusDiversity)

#### Step 7.1:  Virus Database Creation

```bash
bowtie2-build  vertebrate_assoc_viruses.fna ./vertebrate_assoc_viruses
```

#### Step 7.2:  Calculate Coverage

```bash
bowtie2 -x  ./vertebrate_assoc_viruses -1 ./sample_test.cleanreads.1.fq.gz -2 ./sample_test.cleanreads.2.fq.gz -p 2 --very-sensitive-local | perl -ne 'if(/^\@/){print;}else{@a=split /\s+/;if(@m = \$a[5]=~/(\d+)\M/g){\$m=0;foreach (@m){\$m += \$_;} if(\$m<89){next;}};if (/AS:i:(\d+)\s+.*NM:i:(\d+)/){if ((\$1>100)&&(\$2<10)){print;}}}' |samtools view -bS -F 4 |samtools sort -@ 4 -o sample_test.mapped.sorted.bam 
samtools coverage --ff UNMAP,SECONDARY,QCFAIL,DUP -H  sample_test.mapped.sorted.bam | sed 's/^/'"sample_test "'\t/g' > sample_test.samtools.coverage

```

#### Step 7.3 :Calculate Sample reads

```bash
seqkit stats sample_test.cleanreads.*.fq.gz
```

#### Step 7.4 :Calculate virus relative abundance of samples

```python
import pandas as pd

# Read the sample_read.txt file
sample_df = pd.read_csv('cleanreads.txt', sep='\t', header=None, names=['Sample Name', 'Read Total'])

df = pd.read_csv('Sample_Virus_read_sum.csv', index_col=0)

df = df.merge(sample_df, on='Sample Name')
df['RPM'] = df['Reads Matched'] * 1000000 / df['Read Total']
df_filtered = pd.DataFrame({
    'Sample Name': df['Sample Name'],
    'Vius name': df['virus Name'],
    'RPM': df['RPM']
})

df_pivot = df_filtered.pivot(index='Virus Name', columns='Sample Name', values='RPM')
df_pivot.fillna(0, inplace=True)
df_pivot.to_csv('RPM.csv')
```

#### Step 7.5 :[Calculate alpha/beta diversity index](VirusDiversity)

```r
library(vegan)
library(EnvStats)
library(ggpubr)
library(ggplot2)

data <-read.csv("./RPM.csv",row.names = 1)
shannon_indices <- data.frame(diversity(data,index = "shannon"))
shannon_indices$sample <- rownames(shannon_indices)

colnames(shannon_indice)[1] <- "Shannon_index"
plot_data=shannon_indice

ggplot(plot_data, aes( y = Shannon_index)) + 
  geom_boxplot() +
  geom_jitter(width = 0.2, height = 0, alpha = 0.5)+
  scale_fill_brewer(palette = "Pastel2",direction = -1)+
  stat_n_text()+
  labs( y = "Diversity_shannon",title = "Alphla diversity of the Virus")+theme_bw()+
  theme(
    panel.grid.major = element_blank(),
    panel.grid.minor = element_blank(),
    axis.text = element_text(size = 12),
    axis.title = element_text(size = 14),  
    plot.title = element_text(size = 14, hjust = 0.5)  
  )
```
