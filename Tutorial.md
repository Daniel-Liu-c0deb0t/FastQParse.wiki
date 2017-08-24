### How to run the compiled binaries (.jar):
```
java -jar FastQParse.jar
```
And then add [commands](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Commands) right after, each separated by a single space.

### Recipes:
These are common use cases.

#### Demultiplex and Output .gz Files
```
java -jar FastQParse.jar -d -r /input/file.fastq.gz -o /output/dir/
-s /sample/file.txt -gz
```

#### Demultiplex, Merge Paired-Ends, and Output .gz Files
```
java -jar FastQParse.jar -d -r /input/file1.fastq /input/file2.fastq -o /output/dir/
-s /sample/file.txt -gz -m
```

#### Filter Low Quality Reads, Trim 'N', Quality Trim, Remove Adapters, Demultiplex Paired-Ends, and Output .gz Files
```
java -jar FastQParse.jar -d -r /input/file1.fastq.gz /input/file2.fastq.gz -o /output/dir/
-s /sample/file.txt -gz --qfilter 20 --ntrim -q 10 -a ATCG -z GTCA
```
The quality filter by average quality score threshold will be 20. 'N' will be trimmed with a default threshold of 50% (to specify a custom threshold, add a percentage as a decimal after). The 3' end of forwards reads and the 5' end of reversed reads will be trimmed by a quality score threshold of 10. The 5' adapter to remove for forwards reads is 'ATCG', and the 3' adapter to remove for reversed reads is 'GTCA'.

#### Demultiplex and Dedup UMI (keep best quality read in case of duplicate)
```
java -jar FastQParse.jar -d -r /input/file.fastq -i /index/file.fastq -o /output/dir/
-s /sample/file.txt -K
```
The random UMI length will be 12 by default.

#### Sample File Example 1
```
SampleName1  ATCG      PstI
SampleName2  GTCA      PstI
SampleName3  ATCGATCG  PstI
```
Column names, from left to right: sample name, sample barcode, enzyme name.

#### Sample File Example 2
```
SampleName1  ATCG      PstI  PstI  GTCA
SampleName2  GTCA      PstI  PstI  ATCG
SampleName3  ATCGATCG  PstI  PstI  GTCAGTCA
```
Column names, from left to right: sample name, forwards read barcode, forwards read enzyme name, reversed read enzyme name, reversed read barcode. To actually make the program match reversed enzymes and barcodes, specify ```--checkreversed``` as one of the commands.

### Other Information:
- Removed reads will be put into the undetermined file. The only exception to this is deduplicated reads. They are deleted unless ```--savedup``` is specified.
- All percentages should be decimals. (50% would be 0.5, 100% would be 1)