### Let's see the folder structure

```bash

vm@ip-172-16-XXXX:~$ ls

/training_home/user1/DNA-Seq
├── ERR687879_1.fastq
├── ERR687879_2.fastq
├── README
├── raw/
│	├── ERR687879_1.fastq1
│	└── ERR687879_2.fastq2
├── results/
│	├── ERR687879_aln.bam
│	├── ERR687879_aln.sam
│	├── ERR687879_aln_sort.bam
│	├── ERR687879_aln_sort_rm.bam
│	├── ERR687879_aln_sort_rm.bam.bai
│	├── VarScan_ERR687879_chr17.log
│	└── VarScan_ERR687879_chr17.vcf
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

#### BWA-mem
```bash
bwa mem ref/chr17.fa ERR687879_1.fastq ERR687879_2.fastq > ERR687879_aln.sam
```

#### Samtools
```bash
samtools view -Sb -o ERR687879_aln.bam ERR687879_aln.sam
samtools sort ERR687879_aln.bam -o ERR687879_aln_sort.bam
samtools rmdup ERR687879_aln_sort.bam ERR687879_aln_sort_rm.bam 
samtools index ERR687879_aln_sort.bam
```
#### Varscan
```bash
samtools mpileup -B -f ref/chr17.fa \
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
#### Variant Annotation
We can use [wANNOVAR](http://wannovar.wglab.org) to annotate SNPs calling result (vcf files).
So please download the vcf files from the FTP or use demo_vcf here to run the wANNOVAR.