# Nanopore polishing
The first round of polishing consisted of a polishing step using [Medaka](https://github.com/nanoporetech/medaka) 1.6.1 (_linux Andrea, in the server that Quim normally uses he had a problem with bcftools_) with the long-reads. Example script:

`medaka_consensus -i ./barcode01/*.fastq -d ./barcode01/flye_barcode01/assembly.fasta -o ./barcode01/medaka_barcode01 -t 18 -m r941_min_hac_g507
`
* `-i` indicates the directory where the *.fastq to be used are placed
* `-d` indicates the directory where the assembly of interest is placed
* `-o` indicates the output directory
* `-t` indicates the number of threats/cpus to be used to this process
* `-m` indicates the mode in which medaka will run. It includes the Flow Cell chemistry (r941), the sequence model, the type of basecalling and the nearest version

# Illumina (hybrid) polishing

