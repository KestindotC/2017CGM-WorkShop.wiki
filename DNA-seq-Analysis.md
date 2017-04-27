## DNA-seq

### Let's see the folder structure

```bash

vm@ip-172-16-XXXX:~$ ls

~/DNA-seq/
├── ERR687879_aln.bam
├── ERR687879_aln.sam
├── ERR687879_aln_sort.bam
├── ERR687879_aln_sort_rm.bam
├── ERR687879_aln_sort_rm.bam.bai
├── VarScan_ERR687879_chr17.log
├── VarScan_ERR687879_chr17.vcf
├── raw/
│	├── ERR_.fastq1
│	└── ERR_.fastq2
└── ref/
	├── chr17.fa
	├── chr17.fa.amb
	├── chr17.fa.ann
	├── chr17.fa.bwt
	├── chr17.fa.fai
	├── chr17.fa.pac
	└── chr17.fa.sa


```

### Analytic Pipeline
#### To use bwa-mem aligner, run the commands below

```bash
bwa mem -t 4 chr17.fa ERR687879_1.fastq ERR687879_2.fastq > ERR687879_aln.sam
```

#### Samtools Data Preprocessing
```bash
samtools view -Sb -o ERR687879_aln.bam ERR687879_aln.sam
samtools sort ERR687879_aln.bam -o ERR687879_aln_sort.bam
samtools rmdup ERR687879_aln_sort.bam ERR687879_aln_sort_rm.bam 
samtools index ERR687879_aln_sort.bam
```
#### Vairant Detection
```bash
samtools mpileup -B -f ~/DNA-seq/ref/chr17.fa \
ERR687879_aln_sort_rm.bam | \
varscan mpileup2snp \
--min-coverage 10 \
--min-var-freq 0.1 \
--min-reads2 16 \
--min-avg-qual 30 \
--output-vcf \
1>> VarScan_ERR687879_chr17.vcf \
2> VarScan_ERR687879_chr17.log

```
### Variant Annotation
We use SNPnexus to analyze SNPs in DNA sequence. And the resources are listed in the following seg