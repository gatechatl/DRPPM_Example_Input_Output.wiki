Downloaded reference from https://www.gencodegenes.org/human/ from hg38
Downloaded RSEM
https://github.com/deweylab/RSEM

Download STAR

https://github.com/alexdobin/STAR

apt-get install perl-doc

sudo apt install bowtie2

sudo apt install bowtie

Download fasta, gtf, and gff references from gencode

https://www.gencodegenes.org/human/

To create the index:
STAR --runThreadN 8 --runMode genomeGenerate --genomeDir FASTA/star --genomeFastaFiles FASTA/GRCh38.primary_assembly.genome.fa --sjdbGTFfile GFF/gencode.v35.primary_assembly.annotation.gff3 

