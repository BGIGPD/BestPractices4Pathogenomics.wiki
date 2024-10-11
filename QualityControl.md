



## enable conda

The easist way:
```bash
cd bestpracBestPractices4Pathogenomics/PRJNA636748
source conda_init.sh
```

The hard way:
```bash
conda create -n QC -c bioconda fastqc kraken2 sra-tools git megahit
```

## Activate env

```bash
conda activate QC
```

## enable sratoolkit public cache

```bash
echo '/repository/remote/disabled = "true"' >> .ncbi/user-settings.mkfg
echo '/repository/user/main/public/root = "/home/fangchao/sra-cache"' >> .ncbi/user-settings.mkfg
```


## kraken2 custom database building

Refer to [Install NCBI Datasets command-line tools](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/download-and-install/)

```bash
conda install -c conda-forge ncbi-datasets-cli
```

[Download a SARS-CoV-2 genome data package](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/how-tos/virus/get-sars2-genomes/)

```bash
datasets download virus genome taxon SARS-CoV-2 --filename sars_cov_2.zip
```

https://github.com/DerrickWood/kraken2/blob/master/docs/MANUAL.markdown#custom-databases
https://github.com/DerrickWood/kraken2/wiki/Manual#custom-databases
```bash
kraken2-build --download-taxonomy --db viral
kraken2-build --download-library viral --db viral
```

Download standard viral database from [benlangmead aws-indexes](https://benlangmead.github.io/aws-indexes/k2)

```bash
wget https://genome-idx.s3.amazonaws.com/kraken/k2_viral_20240605.tar.gz
```

Add custom sequences
```bash
kraken2-build --add-to-library ncbi_dataset/data/genomic.fna --db viral

```

build
```bash
kraken2-build --build --db viral --threads 16
```



ncbi_dataset/data/data_report.jsonl
```
{
"lineage":[
    {"name":"Viruses","taxId":10239},
    {"name":"Riboviria","taxId":2559587},
    {"name":"Orthornavirae","taxId":2732396},
    {"name":"Pisuviricota","taxId":2732408},
    {"name":"Pisoniviricetes","taxId":2732506},
    {"name":"Nidovirales","taxId":76804},
    {"name":"Cornidovirineae","taxId":2499399},
    {"name":"Coronaviridae","taxId":11118},
    {"name":"Orthocoronavirinae","taxId":2501931},
    {"name":"Betacoronavirus","taxId":694002},{"name":"Sarbecovirus","taxId":2509511},
    {"name":"Severe acute respiratory syndrome-related coronavirus","taxId":694009},
    {"name":"Severe acute respiratory syndrome coronavirus 2","taxId":2697049}
    ],
"organismName":"Severe acute respiratory syndrome coronavirus 2","pangolinClassification":"B.1.239","taxId":2697049
}

```

viral/taxonomy/nodes.dmp
```
	no rank
```


```bash
perl -e ' my %NAME; my $psudotaxid_start = 4000000; $count =0;
  open I, "<../ncbi_dataset/data/data_report.jsonl";
  while(<I>){
    if($_ =~/"accession":"([\w.]+)".*"pangolinClassification":"(\S+)","taxId"/){
        $count ++;
        $NAME{$1}{pangolinClassification} = $2;
        $NAME{$1}{taxid} = $psudotaxid_start + $count;
    }
  }
  close I;
  open F,"<../ncbi_dataset/data/genomic.fna";
  while(<F>){
    if($_ =~/^>(\S+)/){
        $id = $1;
        $taxid = $NAME{$id}{taxid};
        $name = ">$id|kraken:taxid|$taxid $NAME{$id}{pangolinClassification}";
        print $name,"\n";
    }else{
        print $_;
    }
  };close F;
' > ../ncbi_dataset/data/rename_genomic.fna

```

```bash
grep ">" ../ncbi_dataset/data/rename_genomic.fna | awk -F '\\|| ' '{print $3"\t\|\t"$4"\t|\t\t|\tpangolinClassification\t|"}' > taxonomy/added.name.dmp

grep ">" ../ncbi_dataset/data/rename_genomic.fna | awk -F '\\|| ' '
{print $3"\t\|\t2697049\t\|\tsubspecies\t\|\t\t\|\t\t9\t\t\|\t1\t\|\t1\t\|\t1\t\|\t\t\t\|\t1\t\|\t\|\t\|\t\|\t\|\t\|"}' > taxonomy/added.node.dmp

cd ..
kraken2-build --add-to-library  ncbi_dataset/data/rename_genomic.fna --db covid19
```