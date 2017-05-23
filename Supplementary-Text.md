
## Generating Edit Distance graphs for the tools

1. Keep all the results of all the tools in the directory **compressed**
2. Decompress the output into directory **expanded**:
```
for x in `ls compressed`; do python expand.py compressed/$x > expanded/$x; done
```
3. Produce plots using the following command:
```
for x in `ls expanded | grep tra`; do  Rscript draw.R expanded/$x plots/$x.pdf $x TRA; done
```


## Generating tables for Read Level gain (corrected/untouched/undercorrected/overcorrected)

For example, for **corrected** statistics on TRA datasets, execute the following command:
```
echo -e ",bfc-18,bfc-default,bless,coral-18,coral-default,echo-18,echo-default,fiona,lighter,musket,pollux,quake,racer,reptile,soapec" > TRA/corrected.tab; a=`for x in bfc-18 bfc-default bless coral-18 coral-default echo-18 echo-default fiona lighter musket pollux quake racer reptile soapec; do echo ../$x.TRA.\^corrected; done | tr '\n' ' '`; paste $a | tr ' ' '\t' | cut -f1,2,4,6,8,10,12,14,16,18,20,22,24,26,28,30 | tr '\t' ','>> TRA/corrected.tab
```
