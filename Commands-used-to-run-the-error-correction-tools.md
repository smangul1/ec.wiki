| Tools |  Dataset | Commands |
| --- | --- | --- |
| Lighter |  T3 | /u/home/r/rlittman/Lighter/lighter -r  /u/home/r/rlittman/scratch/T3/lane2_NoIndex_L002_R1_assigned2barcodes.fasta -r /u/home/r/rlittman/scratch/T3/lane2_NoIndex_L002_R2_assigned2barcodes.fasta -K 15 3400 -t 8 |
| Lighter | S1 New | /u/home/a/arvin/bin/lighter -r ~/project-zarlab/s1/$INFILE.fastq -K 19 3000000000 |
| Musket | S1 new | /u/home/a/arvin/bin/musket -k 19 3000000000 -o $OUTFILE $INFILE | 
| Musket | T3 |  |
| Bless | T3 | ./bless -read1 $FORWARD_FASTQ -read2 $REVERSE_FASTQ -load prefix -prefix $PREFIX -kmerlength $KMER_LENGTH |
| Bless | S1 | . /u/local/Modules/default/init/modules.sh; module load openmpi; module load gcc/4.9.3; /u/home/h/harryyan/project-eeskin/serghei/v1p02/bless -read1 /u/scratch2/n/ngcrawfo/ERROR_CORRECTION/wgs_simulation/datasets2/t1/rl_50_cov_4.1.fastq -read2 /u/scratch2/n/ngcrawfo/ERROR_CORRECTION/wgs_simulation/datasets2/t1/rl_50_cov_4.2.fastq  -prefix /u/home/h/harryyan/project-eeskin/serghei/S1/t1/rl_50_cov_4_ -kmerlength 18 
| Fiona | T3 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/fiona-0.2.8-Linux-x86_64/bin/fiona -g 3400 /u/home/r/rlittman/project-zarlab/T3_tests/combined_T3.fasta output.fasta |
| Fiona | S1 new | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/fiona-0.2.8-Linux-x86_64/bin/fiona -g 3000000000  /u/home/p/parthing/project-zarlab/s1/concatenated/$INFILE.fastq /u/home/p/parthing/project-zarlab/s1/fiona_output/$OUTPUT.fastq |
| Fiona | T1 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/fiona-0.2.8-Linux-x86_64/bin/fiona -g 3400 /u/home/p/parthing/project-zarlab/fiona/t1/data/$INFILE.fastq /u/home/p/parthing/project-zarlab/fiona/t1/fiona_out_t1_$OUTFILE.fastq |
| Fiona | T2 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/fiona-0.2.8-Linux-x86_64/bin/fiona -g 3400 /u/home/p/parthing/project-zarlab/t2/$INFILE.fastq  /u/home/p/parthing/project-zarlab/t2/fiona_output/$OUTFILE.fastq
| Pollux | T1 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/pollux/pollux -p -i /u/home/p/parthing/project-zarlab/pollux/t1/data/$INFILE1.fastq /u/home/p/parthing/project-zarlab/pollux/t1/data/$INFILE2.fastq -o /u/home/p/parthing/project-zarlab/pollux/t1/results/pollux_out_file.fastq
| Pollux | T2 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/pollux/pollux -i /u/home/p/parthing/project-zarlab/t2/$INFILE.fastq -o /u/home/p/parthing/project-zarlab/t2/pollux_output/$OUTFILE.fastq | Pollux | T3 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/pollux/pollux -p -i /u/home/s/serghei/project/EC_survey/T3/lane2_NoIndex_L002_R1_assigned2barcodes.fasta /u/home/s/serghei/project/EC_survey/T3/lane2_NoIndex_L002_R2_assigned2barcodes.fasta -o output |
| BFC | T3 |  |
| | T2 | /u/home/d/douglasy/bfc/bfc -s 405000 -t 1 -k 18 $INFILE > $OUTFILE |
| | S2 | /u/home/d/douglasy/bfc/bfc -s 405000 -t 1 -k 18 $INFILE > $OUTFILE |
| RACER | T3| /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/racer/RACER /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R_merged_assigned2barcodes.fasta racer_T3 3400 |
| Quake | T3 | |
| coral | T3 | /u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/coral-1.4.1/coral -fasta /u/scratch/r/rlittman/T3/lane2_NoIndex_L002_R_merged_assigned2barcodes.fasta -o coral_T3 |
| | T2 | /u/home/d/douglasy/coral-1.4.1/coral -fq $INFILE -o $OUTFILE -p 1 -k 18|
| | S2 | /u/home/d/douglasy/coral-1.4.1/coral -fq $INFILE -o $OUTFILE -p 1 -k 18|
| ECHO | T3 |  |
| REPTILE | T3 |  |
| SOAPec | T2 | Note: you must copy the file to be corrected into your output directory and set working directory as output directory. <br> /u/home/d/douglasy/SOAPec_src_v2.03/src/Kmerfreq_HA/KmerFreq_HA -t 1 -k 18 -l <(echo $INFILE) -L 1000  <br> /u/home/d/douglasy/SOAPec_src_v2.03/src/Corrector_HA/Corrector_HA -o 3 -t 1 -k 18 output.freq.gz <(echo $INFILE) <br> mv $INFILE.cor.single.fq soap_temp <br> rm output* <br> rm $INFILE* <br> mv soap_temp $OUTFILE
| | S2 | Same as above |
