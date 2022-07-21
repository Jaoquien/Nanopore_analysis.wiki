# Nanopore polishing
The first round of polishing consisted in a polishing step using [Medaka](https://github.com/nanoporetech/medaka) 1.6.1 (_linux Andrea, in the server that Quim normally uses he had a problem with bcftools_) with the long-reads. Example script:

`medaka_consensus -i ./barcode01/*.fastq -d ./barcode01/flye_barcode01/assembly.fasta -o ./barcode01/medaka_barcode01 -t 18 -m r941_min_hac_g507
`
* `-i` indicates the directory where the *.fastq to be used are placed
* `-d` indicates the directory where the assembly of interest is placed
* `-o` indicates the output directory
* `-t` indicates the number of threats/cpus to be used to this process
* `-m` indicates the mode in which medaka will run. It includes the Flow Cell chemistry (r941), the sequence model, the type of basecalling and the nearest version

# Illumina (hybrid) polishing
The second round of polishing consisted of **1)** a mapping of the short-reads using [BWA](https://github.com/lh3/bwa) 0.7.17 and **2)** polishing with [Polypolish](https://github.com/rrwick/Polypolish) 0.5.0.

### BWA
First we create the index of the assembly:

`bwa index ./assemblies/flye_barcode01.fasta`

Then, we generate two sam files, one for R1 Illumina reads and one for R2 Illumina reads:

`bwa mem -t 8 -a ./assemblies/flye_barcode01.fasta ./illumina/MC-2-37_R1.fastq.gz > align_MC-2-37_R1.sam`

`bwa mem -t 8 -a ./assemblies/flye_barcode01.fasta  ./illumina/MC-2-37_R2.fastq.gz > align_MC-2-37_R2.sam`

* `mem` is recommended for query sequences longer than ~70bp
* `-t` indicates the number of threads/cpus used
* `-a` indicates the path of the assembly
* Then we indicate the path of the *.fastq

### Polypolish
Once we have aligned the Illumina reads and we have two sam files, we can perform the polishing step:

`polypolish ./assemblies/flye_barcode01.fasta align_MC-2-37_R1.sam align_MC-2-37_R2.sam > polypolish_flye_barcode01.fasta`

* First, we give the path to the assembly
* Then, the paths for both sam files

### Other (failed) approaches
We decided to follow the approach of BWA + Polypolish after trying other workflows that failed due to technical problems (_try them in Andrea's linux_):
* [Minimap2](https://github.com/lh3/minimap2) 2.24 + [Racon](https://github.com/isovic/racon) 1.5.0
* [Bowtie2](https://github.com/BenLangmead/bowtie2) 2.4.5 + [Pilon](https://github.com/broadinstitute/pilon) 1.24