Assembly using Nanopore's FastQ reads was performed using [Flye](https://github.com/fenderglass/Flye) 2.9. Example script:

`flye --nano-hq ./barcode01/barcode01.fastq -g 4.6g -o ./barcode01/flye_barcode01 -t 16`

* `--nano-hq` indicates that we are working with reads obtained from high quality Guppy
* Then we have to give to Flye the directory that contains the *.fastq reads
* `-g` is the approximate genome size of the species that we are working with
* `-o` indicates the output directory
* `-t` indicates the number of threads/cpus working for this script

In some cases we had to modify further the script to get better assemblies, for that we have added new flags:

`flye --nano-hq ./reads_nanopore/barcode03/barcode03.fastq -g 4.6g -m 1000 --asm-coverage 45 -o ./reads_nanopore/barcode03/flye_barcode03_2 -t 16
`
* `-m` indicates the minimum overlap between reads
* `--asm-coverage` indicates the minimum coverage for the assembly

Modifying these flags we try to create more contiguous assemblies





















































