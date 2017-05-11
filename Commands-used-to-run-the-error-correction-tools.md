| Tools |  Dataset | Commands |
| --- | --- | --- |
| Lighter |  T3 | /u/home/r/rlittman/Lighter/lighter -r  /u/home/r/rlittman/scratch/T3/lane2_NoIndex_L002_R1_assigned2barcodes.fasta -r /u/home/r/rlittman/scratch/T3/lane2_NoIndex_L002_R2_assigned2barcodes.fasta -K 15 3400 -t 8 |
| Musket | T3 | /u/home/a/arvin/bin/musket -k 15 3.4 lane2_NoIndex_L002_R* -o output.fasta |
| Bless | T3 | /u/home/h/harryyan/scratch/serghei/bless/bless/ -read1 /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R1_assigned2barcodes.fasta -read2  /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R2_assigned2barcodes.fasta -prefix /u/scratch/r/rlittman/T3/ -kmerlength 15|
| Fiona | T3 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/fiona-0.2.8-Linux-x86_64/bin/fiona -g 3400 /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R* Fiona_T3 output.fasta |
| Pollux | T3 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/pollux/pollux -p -i /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R1_assigned2barcodes.fasta -i  /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R2_assigned2barcodes.fasta -o /u/scratch/r/rlittman/T3/Pollux_T3 |
| BFC | T3 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/bfc/bfc/ -s 3.4k -k 15 /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R* bfc_T3 |
| | T2 | /u/home/d/douglasy/bfc/bfc -s 405000 -t 1 -k 18 $INFILE > $OUTFILE |
| | S2 | /u/home/d/douglasy/bfc/bfc -s 405000 -t 1 -k 18 $INFILE > $OUTFILE |
| RACER | T3| /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/racer/RACER /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R_merged_assigned2barcodes.fasta racer_T3 3400 |
| Quake | T3 | /u/home/a/arvin/bin/Quake/bin/quake.py -f /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R1_assigned2barcodes.fasta /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R2_assigned2barcodes.fasta -k 15 -p 4 |
| coral | T3 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/coral-1.4.1/coral -fasta /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R_merged_assigned2barcodes.fasta -o coral_T3 |
| | T2 | /u/home/d/douglasy/coral-1.4.1/coral -fq $INFILE -o $OUTFILE -p 1 -k 18|
| | S2 | /u/home/d/douglasy/coral-1.4.1/coral -fq $INFILE -o $OUTFILE -p 1 -k 18|
| ECHO | T3 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/echo_v1_12/ErrorCorrection.py -o output/lane2_NoIndex_L002_R* lane2_NoIndex_L002_R* |
| REPTILE | T3 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/reptile-v1.1 lane2_NoIndex_L002_R* , /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/reptile-v1.1/utils/reptile_merger/reptile_merger /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R* REPTILE_T3_generate_errors.e2382845 REPTILE_T3_corrected |
| SOAPec | T2 | Note: you must copy the file to be corrected into your output directory and set working directory as output directory. <br> /u/home/d/douglasy/SOAPec_src_v2.03/src/Kmerfreq_HA/KmerFreq_HA -t 1 -k 18 -l <(echo $INFILE) -L 1000  <br> /u/home/d/douglasy/SOAPec_src_v2.03/src/Corrector_HA/Corrector_HA -o 3 -t 1 -k 18 output.freq.gz <(echo $INFILE) <br> mv $INFILE.cor.single.fq soap_temp <br> rm output* <br> rm $INFILE* <br> mv soap_temp $OUTFILE
| | S2 | Same as above |
| SOAPec | T3 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/SOAPec_v2.01/bin/Corrector_AR -k 15 -p SOAPec_T3 /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R* |