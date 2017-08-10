# Format of the input data 
- /1 /2

# Storage, Google Drive
- to have one directory. 
# SE vs PE
- PE : input _1.fastq _2.fastq
- SE: input merged fasta (using cat f1 f2 >f_input) OUTPUT : out_fastq
# Output file name 
```
sample.fastq
sample_fiona.fastq

Note : I will write the names of the tools to be used
```

# Tools to remove 
- Quake 
 
# Reproducibility scripts

- Russell. Email Russell in case you are interested to contribute 
# Peer review  

- Before Person 1 transfers to shared directory he/she needs to get OK from Person2. Person 2 needs to 

1. Chech the number of reads in EC file = original file . wc -l 
2. Check the log file to make sure it looks OK with no errors
3. Check the run.sh file to make sure the kmer size is correct and the input files are correct etc
4. Check the read names to make sure they are identical to original read names

# File compression 
- remove the redundant reads i.e. the reads which were not changed 
# Wrapper 
- write for each tool a wrapper. For example like Kevin did 
https://github.com/smangul1/ec/blob/master/scripts/run_racer.sh

- Please coordinate here --

Pollux: Russell
```
input : 
1. fastq
2. kmer size/ genome length 

output :
1. single fastq file with all reads compressed! In case the output of the tools is  fasta - convert to fastq 
```

# STEPS ----
- Make sure the read names in EC files are correct i.e. /1 /2
- merge into a single file. 