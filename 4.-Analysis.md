### Prokka
`prokka --outdir prokka_medaka_barcode01 --prefix medaka_barcode01 ./medaka/medaka_barcode01.fasta`

### Busco
`busco --auto-lineage-prok -i  ./assemblies/flye_barcode01.fasta -o busco_flye_barcode01 -m genome -c 18`

### CheckM
`checkm lineage_wf -t 10 -x fasta ./polypolish ./checkm_polypolish > checkm_polypolish.txt `

### Abricate
`abricate --db card ./assemblies/*.fasta > card.tab`

`abricate --db ncbi ./assemblies/*.fasta > ncbi.tab`

`abricate --db plasmidfinder ./assemblies/*.fasta > plasmidfinder.tab`