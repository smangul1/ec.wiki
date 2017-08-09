
T1 | S1 | T2 | S2 | T3 | S3 | 
---| ---| ---| ---| ---| ---| 
genome in the bottle | simulated WGS | real TCR | simulated TCR and BCR | real virus | simulated virus | 
to download | ready | ready | ready | ready | to simulate |

# T1 - new - is available 24 PE samples

```
/u/home/s/serghei/project/1000G/subset_24/WGS_fastq
```

## S1 - new

```
All the data are simulated (NOTE: paired-end) and stored here.
t1, t2 - the filenames are self-explanatory

/u/scratch2/n/ngcrawfo/ERROR_CORRECTION/wgs_simulation/datasets2
```

### S1 - is no longer exist! If yo uhave results from S1 please delete



## T2 
```
/u/home/n/ngcrawfo/project-zarlab/igor/VIRAL_CORRECTION/tools/data/datasets_no_barcodes_no_index Files:
SRR1543964.fastq
SRR1543965.fastq
SRR1543966.fastq
SRR1543967.fastq
SRR1543968.fastq
SRR1543969.fastq
SRR1543970.fastq
SRR1543971.fastq
SRR1543972.fastq
SRR1543973.fastq
```
## S2
```
a) /u/home/n/ngcrawfo/project-zarlab/igor/imrep_revision/data/simulation/IGH
b) /u/home/n/ngcrawfo/project-zarlab/igor/imrep_revision/data/simulation/TRA
```
# T3 
```
1 sample, 29M reads
/u/home/s/serghei/project/EC_survey/T3/
This is paired-end data (composed of 2 files). In case tools don't accept paired-end -> merge the reads into one file
```

# Current results
| Dataset | Bless (Harry) | Fiona (Russel) | pollux ((Russel) ) | BFC | Lighter | Musket | Racer | Reptile | Quake | SOAPdenovo2 Corrector | ECHO | Coral | RECKONER | SGA | 
| --- |  --- |   --- |   --- |   --- |   --- |   --- |   --- |   --- |   --- |   --- |   --- |    --- |  --- |  -- | 
| T1-NEW! | In progress: Ben |   /u/scratch2/r/rlittman/T1_tests/merged_files/fiona_T1 | /u/scratch2/r/rlittman/T1_tests/merged_files/pollux_T1 |  To do: Doug |   /u/scratch2/r/rlittman/T1_tests/merged_files/lighter_T1 |  /u/scratch2/r/rlittman/T1_tests/merged_files/musket_T1 | To Do: Linus |   To Do: Linus |  In progress: Ben | To do: Doug | Russell: in Progress| To do: Doug | /u/scratch2/b/btstatz/ec/T1/RECKONER | To do: Ben | 
| S1-NEW! |  Harry - Done  |  Fiona: Parth DONE /u/home/p/parthing/project-zarlab/s1/fiona_output |   t1:/u/scratch2/r/rlittman/S1_tests_new/t1/pollux t2:/u/scratch2/r/rlittman/S1_tests_new/t2/pollux | To do: Doug |  Lighter: Parth DONE /u/home/p/parthing/project-zarlab/s1/lighter_output |   Musket: Parth DONE /u/home/p/parthing/project-zarlab/s1/musket_output | To Do: Linus | To Do: Linus | Taylor & German: in progress| --- | t1: /u/scratch2/r/rlittman/S1_tests_new/t1/merged_files/echo_S1_t1/output t2: /u/scratch2/r/rlittman/S1_tests_new/t1/merged_files/echo_S1_t2/output
| T2 | In progress: Ben | Fiona Done: /u/home/p/parthing/project-zarlab/t2/fiona_output |Pluux DONE: /u/home/p/parthing/project-zarlab/t2/pollux_output| Doug: /u/scratch2/d/douglasy/T2/bfc | Arvin: /u/scratch2/a/arvin/T2/lighter | Arvin: /u/scratch2/a/arvin/T2/musket | Kevin: /u/scratch2/k/kahsieh/rr/t2/racer_output | Kevin: /u/scratch2/k/kahsieh/rr/t2/reptile_output | In progress: Ben | Doug: /u/scratch2/d/douglasy/T2/soapec | ECHO : TODO Ben | Doug: /u/scratch2/d/douglasy/T2/coral | Brian: /u/scratch2/b/blhill/ec_results/reckoner/t2 | Brian: /u/scratch2/b/blhill/ec_results/sga/t2 |
| S2 | German/Taylor IGH:/u/scratch2/g/gshabane/ec/data/S2_IGH/bless_corrected_reads TRA:/u/scratch2/t/taylorsh/ec/data/S2/TRA/bless_corrected_reads| IGH:/u/scratch2/r/rlittman/S2_tests/IGH/fiona TRA:/u/scratch2/r/rlittman/S2_tests/TRA/fiona ERROR: the previous corrected files were empty. German & Taylor: IGH:/u/scratch2/g/gshabane/ec/data/S2_IGH/fiona_corrected_reads TRA:/u/scratch2/t/taylorsh/ec/data/S2/TRA/fiona_corrected_reads| IGH:/u/scratch2/r/rlittman/S2_tests/IGH/pollux TRA:/u/scratch2/r/rlittman/S2_tests/TRA/pollux  ERROR: the previous corrected files were empty. German & Taylor: IGH:/u/scratch2/g/gshabane/ec/data/S2_IGH/pollux_corrected_reads TRA:/u/scratch2/t/taylorsh/ec/data/S2/TRA/pollux_corrected_reads| Doug: /u/scratch2/d/douglasy/IGH/bfc /u/scratch2/d/douglasy/TRA/bfc| Arvin: /u/scratch2/a/arvin/S2/lighter ERROR: the previous corrected files were empty. German & Taylor: IGH:/u/scratch2/g/gshabane/ec/data/S2_IGH/lighter_corrected_reads TRA: /u/scratch2/t/taylorsh/ec/data/S2/TRA/lighter_corrected_reads | Arvin: /u/scratch2/a/arvin/S2/musket ERROR: the previous corrected files were empty. German & Taylor: IGH:/u/scratch2/g/gshabane/ec/data/S2_IGH/musket_corrected_reads TRA: /u/scratch2/t/taylorsh/ec/data/S2/TRA/musket_corrected_reads | German & Taylor: IGH:/u/scratch2/g/gshabane/ec/data/S2_IGH/racer_corrected_reads TRA:/u/scratch2/t/taylorsh/ec/data/S2/TRA/racer_corrected_reads | Kevin: /u/scratch2/k/kahsieh/rr/s2_igh/reptile_output, /u/scratch2/k/kahsieh/rr/s2_tra/reptile_output | To do: Linus | Doug: /u/scratch2/d/douglasy/IGH/soapec /u/scratch2/d/douglasy/TRA/soapec | TRA:/u/scratch2/r/rlittman/S2_tests/TRA/echo/output IGH:/u/scratch2/r/rlittman/S2_tests/IGH/echo/output | Doug: /u/scratch2/d/douglasy/IGH/coral	/u/scratch2/d/douglasy/TRA/coral| Brian: /u/scratch2/b/blhill/ec_results/reckoner/s2/igh /u/scratch2/b/blhill/ec_results/reckoner/s2/tra | Brian: /u/scratch2/b/blhill/ec_results/sga/s2/igh /u/scratch2/b/blhill/ec_results/sga/s2/tra |
| T3 | bless(only fastq) | /u/scratch2/r/rlittman/T3_tests/fiona_T3| /u/scratch2/r/rlittman/T3_tests/pollux_T3 | Doug: /u/scratch2/d/douglasy/T3/bfc | /u/scratch2/r/rlittman/T3_tests/Lighter | Arvin: /u/scratch2/a/arvin/T3/musket ERROR: Directory Empty|  --- | To do: Linus (only supports fastq) |--- | Doug: /u/scratch2/d/douglasy/T3/soapec  | echo(only fastq) | Doug: /u/scratch2/d/douglasy/T3/coral | Reckoner(only fastq) | Brian: /u/scratch2/b/blhill/ec_results/sga/t3 |


# Data location on Hoffman

## Data uploaded to ? Google Drive

We need to uplaod results of each tool to Google Drive (?)

# Samples to fail
### S2

```
/u/home/n/ngcrawfo/project-zarlab/igor/imrep_revision/data/simulation/IGH/sim_rl_50_cov_16.fastq
/u/home/n/ngcrawfo/project-zarlab/igor/imrep_revision/data/simulation/IGH/sim_rl_50_cov_32.fastq
/u/home/n/ngcrawfo/project-zarlab/igor/imrep_revision/data/simulation/TRA/sim_rl_75_cov_64.fastq
```
