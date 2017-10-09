Click [here](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Algorithms) for information about the algorithms.

- **```--demultiplex``` or ```-d```: Single or paired-end demultiplex.**

  *Required commands:*
    - ```--reads``` or ```-r```: Input .fastq file. Specify 2 files separated by a space for paired-end demultiplex. 1st file will be considered as forwards and 2nd file will be considered as reversed. If the input files end with .gz or .gzip, they will be automatically treated as gzipped files.
    - ```--sample``` or ```-s```: Sample .txt file containing barcode, enzyme, and sample information. First column is sample name, second column is forwards barcode, third column is enzyme name, fourth column is reversed enzyme (optional), and fifth column is reversed barcode (optional). Separate the columns by space. Be sure to use ```--checkreversed``` to check for barcodes or enzymes in reversed reads (if applicable).

  *Optional commands:*
    - ```--index``` or ```-i```: Index files for the input .fastq files. Specify the same number of files as ```--reads```. The first file will be considered as forwards, and if there is a 2nd file, the 2nd file will be considered as reversed. By default, the UMI length is 12 bp. The index files are necessary for deduplicating.
    - ```--output``` or ```-o```: Output directory. Defaults to the directory of the first input file.
    - ```--gzip``` or ```-gz```: Gzip the output files.
    - ```--pairmerge``` or ```-m```: Merge paired-ends reads according to their quality score after demultiplexing. By default uses algorithm 1 for finding the best merge location.
    - ```--altmerge```: Use an alternative algorithm for finding the best merge location (algorithm 2).
    - ```--maxeditb```: Maximum number of edits between two sequences to count as match for barcodes/enzymes. Defaults to 1.
	- ```--maxedita```: Maximum number of edits between two sequences to count as match for adapters. Defaults to 1.
	- ```--maxeditm```: Maximum number of edits between two sequences to count as match for merging paired-end reads. Defaults to 1.
	- ```--maxeditbp```: Percentage of number of edits between two sequences to count as match for barcodes/enzymes.
	- ```--maxeditap```: Percentage of number of edits between two sequences to count as match for adapters.
	- ```--maxeditmp```: Percentage of number of edits between two sequences to count as match for merging paired-end reads.
    - ```--indelsb```: Allow insertions and deletions, in addition to substitutions, for barcode/enzyme matching.
	- ```--indelsa```: Allow insertions and deletions, in addition to substitutions, for adapter matching.
    - ```--keepfirst``` or ```-k```: Keep the first encountered read when there are duplicates.
    - ```--keepbest``` or ```-K```: Keep the read with best quality score when there are duplicates.
    - ```--savedup```: Save removed duplicates as gzipped files.
    - ```--umi```: Specify a number after to use that number as the UMI sequence length. By default the length is 12 bp.
    - ```--keepbarcode```: Keep barcode and random (1st gen UMI) sequences after demultiplexing. By default they are removed.
    - ```--keepenzyme```: Keep enzyme sequences after demultiplexing. By default they are removed.
    - ```--qfilter```: Threshold for removing sequences with lower quality. By default uses algorithm 1.
    - ```--altqfilter```: Use algorithm 2 when removing reads with lower quality.
    - ```--minlen```: Minimum length of a read. Reads with a shorter length are removed. Defaults to 0.
    - ```--maxlen```: Maximum length of a read. Reads with a longer length are removed. Defaults to 2^31 (very big number).
    - ```--non```: Remove reads that contains 'N'. Specify a decimal percentage after to remove reads that contain at least that percentage of 'N'. If no percentage is specified then the read will be removed if it contains at least one 'N'.
    - ```--fadapterstart``` or ```-a```: Specify any number of adapters and they will all be treated as 5' adapters for forwards reads. Add a '^' before a sequence to signify that it is anchored to the 5' end.
    - ```--fadapterend``` or ```-A```: Specify any number of adapters and they will all be treated as 3' adapters for forwards reads. Add a '$' after a sequence to signify that it is anchored to the 3' end.
    - ```--radapterstart``` or ```-z```: Specify any number of adapters and they will all be treated as 3' adapters for reversed reads. Add a '^' before a sequence to signify that it is anchored to the 3' end.
    - ```--radapterend``` or ```-Z```: Specify any number of adapters and they will all be treated as 5' adapters for reversed reads. Add a '$' after a sequence to signify that it is anchored to the 5' end.
    - ```--altadapter```: Use algorithm 2 to determine the adapter location.
    - ```--minoverlapa```: Minimum overlap at the ends of each read when removing adapters. Defaults to 2^31 (very big number).
	- ```--minoverlapb```: Minimum overlap at the ends of each read when matching for barcode. Defaults to 2^31 (very big number).
    - ```--qtrim``` or ```-q```: Threshold for quality trim. Specify one number to trim the 3' end, and two numbers to trim 5' and 3' ends respectively. Default is no trimming (both numbers equal 0). Uses algorithm 1 by default.
    - ```--altqtrim```: Use an alternative algorithm for quality trimming (algorithm 2).
    - ```--qtrimlen```: Length of quality trim's search area. Defaults to 1 if using algorithm 1 for trimming. Defaults to 2^31 (very big number) if using algorithm 2 for trimming.
    - ```--maxoffsetb```: The barcode and enzyme matching can start at an offset position from 0 up to maxoffsetb (depends on which offset makes the barcode/enzyme match better). Default is 0.
	- ```--maxoffseta```: The adapter matching can start at an offset position from 0 up to maxoffseta (depends on which offset makes the adapter match better). Default is 0.
    - ```--ntrim```: Trims 'N' at the ends of each read. Specify a percentage after to trim with that percentage. Otherwise, the default percentage of 0.5 (50%) will be used.
	- ```--nowildcard```: Do not allow undetermined ('N') base pairs to match any other base pairs. If this command is not specified, then 'N' will match any other base pair.
	- ```--singlematch```: Only allow a single barcode match for a read. If there are multiple matches then the read is undetermined.
	- ```--removeuntrimmed```: Remove reads that are not quality trimmed.
	- ```--removenoadapter```: Remove reads that does not contain any adapters.
	- ```--removenomerge```: Remove reads that are not merged.
    - ```--checkreversed```: Check reversed reads for enzymes and barcodes (if applicable). Be sure to use this when providing a sample file that also contains reversed barcodes or enzymes.
    - ```--cleardir```: Completely clears the output directory! Be very careful so that it doesn't delete anything important!
    - ```--savetemp```: Save the temporary .gz files that are generated after demultiplexing and before removing duplicates. By default these will be deleted after removing the duplicates and generating the final output files.
    - ```--printprocessed```: Interval to print the number of reads processed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 80,000,000 reads.
    - ```--printduplicate```: Interval to print the number of duplicates removed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 5,000,000 duplicates.

- **```--dedup``` or ```-D```: Remove duplicates of one file.**

  *Required commands:*
    - ```--reads``` or ```-r```: Input .fastq file. If the input file ends with .gz or .gzip, they will be automatically treated as a gzipped file.
    - ```--index``` or ```-i```: Index file for the input .fastq file. Specify the same number of files as ```--reads```. If UMI support is needed, also use the ```--umi``` command. The index files are necessary for deduplicating.

  *Optional commands:*
    - ```--output``` or ```-o```: Output directory. Defaults to the directory of the input file.
    - ```--gzip``` or ```-gz```: Gzip the output file.
    - ```--overwrite``` or ```-O```: Overwrite the input file.
    - ```--keepfirst``` or ```-k```: Keep the first encountered read when there are duplicates. Default action is keep first.
    - ```--keepbest``` or ```-K```: Keep the read with best quality score when there are duplicates.
    - ```--savedup```: Save removed duplicates as gzipped files.
    - ```--umi```: Enable matching for UMI with a random UMI length of 12 bp. Specify a number after to use that number as the UMI sequence length.
    - ```--printprocessed```: Interval to print the number of reads processed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 80,000,000 reads.
    - ```--printduplicate```: Interval to print the number of duplicates removed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 5,000,000 duplicates.

- **```--pairmerge``` or ```-m```: Merge paired-end reads of two files.**

  *Required commands:*
    - ```--reads``` or ```-r```: Input .fastq files. 1st file will be considered as forwards and 2nd file will be considered as reversed. If the input files end with .gz or .gzip, they will be automatically treated as gzipped files.

  *Optional commands:*
    - ```--output``` or ```-o```: Output directory. Defaults to the directory of the first input file.
    - ```--gzip``` or ```-gz```: Gzip the output file.
	- ```--maxeditm```: Maximum number of edits between two sequences to count as match for merging paired-end reads. Defaults to 1.
	- ```--maxeditmp```: Percentage of number of edits between two sequences to count as match for merging paired-end reads.
    - ```--altmerge```: Use an alternative algorithm for finding the best merge location (algorithm 2).
	- ```--nowildcard```: Do not allow undetermined ('N') base pairs to match any other base pairs. If this command is not specified, then 'N' will match any other base pair.
	- ```--removenomerge```: Remove reads that are not merged.
    - ```--printprocessed```: Interval to print the number of reads processed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 80,000,000 reads.

- **```--filter``` or ```-f```: Combination of quality trim, remove adapters, and other features on one file.**

  *Required commands:*
    - ```--reads``` or ```-r```: Input .fastq file. If the input file ends with .gz or .gzip, they will be automatically treated as a gzipped file.

  *Optional commands:*
    - ```--output``` or ```-o```: Output directory. Defaults to the directory of the input file.
    - ```--gzip``` or ```-gz```: Gzip the output file.
    - ```--overwrite``` or ```-O```: Overwrite the input file.
    - ```--qfilter```: Threshold for removing sequences with lower quality. By default uses algorithm 1.
    - ```--altqfilter```: Use algorithm 2 when removing reads with lower quality.
	- ```--maxedita```: Maximum number of edits between two sequences to count as match for adapters. Defaults to 1.
	- ```--maxeditap```: Percentage of number of edits between two sequences to count as match for adapters.
    - ```--indelsa```: Allow insertions and deletions, in addition to substitutions, for adapter matching.
    - ```--minlen```: Minimum length of a read. Reads with a shorter length are removed. Defaults to 0.
    - ```--maxlen```: Maximum length of a read. Reads with a longer length are removed. Defaults to 2^31 (very big number).
    - ```--non```: Remove reads that contains 'N'. Specify a decimal percentage after to remove reads that contain at least that percentage of 'N'. If no percentage is specified then the read will be removed if it contains at least one 'N'.
    - ```--fadapterstart``` or ```-a```: Specify any number of adapters and they will all be treated as 5' adapters for forwards reads. Add a '^' before a sequence to signify that it is anchored to the 5' end.
    - ```--fadapterend``` or ```-A```: Specify any number of adapters and they will all be treated as 3' adapters for forwards reads. Add a '$' after a sequence to signify that it is anchored to the 3' end.
    - ```--altadapter```: Use algorithm 2 to determine the adapter location.
    - ```--minoverlapa```: Minimum overlap at the ends of each read when removing adapters. Defaults to 2^31 (very big number).
    - ```--qtrim``` or ```-q```: Threshold for quality trim. Specify one number to trim the 3' end, and two numbers to trim 5' and 3' ends respectively. Default is no trimming (both numbers equal 0). Uses algorithm 1 by default.
    - ```--altqtrim```: Use an alternative algorithm for quality trimming (algorithm 2).
    - ```--qtrimlen```: Length of quality trim's search area. Defaults to 1 if using algorithm 1 for trimming. Defaults to 2^31 (very big number) if using algorithm 2 for trimming.
    - ```--ntrim```: Trims 'N' at the ends of each read. Specify a percentage after to trim with that percentage. Otherwise, the default percentage of 0.5 (50%) will be used.
	- ```--maxoffseta```: The adapter matching can start at an offset position from 0 up to maxoffseta (depends on which offset makes the adapter match better). Default is 0.
	- ```--nowildcard```: Do not allow undetermined ('N') base pairs to match any other base pairs. If this command is not specified, then 'N' will match any other base pair.
	- ```--removeuntrimmed```: Remove reads that are not quality trimmed.
	- ```--removenoadapter```: Remove reads that does not contain any adapters.
    - ```--printprocessed```: Interval to print the number of reads processed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 80,000,000 reads.