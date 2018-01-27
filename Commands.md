Click [here](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Algorithms) for information about the algorithms.

- **```--demultiplex``` or ```-d```: Single or paired-end demultiplex.**

  *Required commands:*
    - ```-r```: Input .fastq file. Specify 2 files separated by a space for paired-end demultiplex. 1st file will be considered as forwards and 2nd file will be considered as reversed. If the input files end with .gz or .gzip, they will be automatically treated as gzipped files.
    - ```-s```: Sample .txt file containing barcode, enzyme, and sample information. First column is sample name, second column is forwards barcode, third column is enzyme name, fourth column is reversed enzyme (optional), and fifth column is reversed barcode (optional). Separate the columns by space. Be sure to use ```-R``` to check for barcodes or enzymes in reversed reads (if applicable).

  *Optional commands:*
    - ```-p```: Allow reads to be processed in parallel (using multiple threads). Specifying a number after the command will set the batch size to that number. Otherwise, the batch size is 2048. Make sure multiple cores are available so the threads can take full advantage of each core.
	- ```-i```: Index files for the input .fastq files. Specify the same number of files as ```-r```. The first file will be considered as forwards, and if there is a 2nd file, the 2nd file will be considered as reversed. By default, the UMI length is 12 bp. The index files are necessary for deduplicating.
    - ```-o```: Output directory. Defaults to the directory of the first input file.
    - ```-gz```: Gzip the output files.
    - ```-m```: Merge paired-ends reads according to their quality score after demultiplexing. By default uses algorithm 1 for finding the best merge location.
    - ```-eB```: Maximum number of edits between two sequences to count as match for barcodes/enzymes. Defaults to 1. Specify a percentage to use a percentage to calculate the allowable number of edits.
	- ```-eA```: Maximum number of edits between two sequences to count as match for adapters. Defaults to 1. Specify a percentage to use a percentage to calculate the allowable number of edits.
	- ```-eM```: Maximum number of edits between two sequences to count as match for merging paired-end reads. Defaults to 1. Specify a percentage to use a percentage to calculate the allowable number of edits.
    - ```-iB```: Allow insertions and deletions, in addition to substitutions, for barcode/enzyme matching.
	- ```-iA```: Allow insertions and deletions, in addition to substitutions, for adapter matching.
	- ```-pB```: Use probability based matching for barcodes. Using this will turn off regular, edit based matching. Specifying a percentage after will change the prior probability to that value. Otherwise, the default probability of 50% is used. This probability is essentially the estimated chance that a certain barcode would appear in the read.
	- ```-pA```: Use probability based matching for adapters. Using this will turn off regular, edit based matching. Specifying a percentage after will change the prior probability to that value. Otherwise, the default probability of 50% is used. This probability is essentially the estimated chance that a certain adapter would appear in the read.
	- ```-pM```: Use probability based matching when merging paired end reads. Using this will turn off regular, edit based matching. Specifying a percentage after will change the prior probability to that value. Otherwise, the default probability of 50% is used. This probability is essentially the estimated chance that an overlap would appear in the read, so it can be merged.
    - ```-dF```: Keep the first encountered read when there are duplicates.
    - ```-dB```: Keep the read with best quality score when there are duplicates.
    - ```--savedup```: Save removed duplicates as gzipped files.
    - ```--umi```: Specify a number after to use that number as the UMI sequence length. If this command is not specified, the default UMI length is 12 bp. This command is only applicable when index files are also specified.
    - ```-kB```: Keep barcode and random (1st gen UMI) sequences after demultiplexing. By default they are removed.
    - ```-kE```: Keep enzyme sequences after demultiplexing. By default they are removed.
    - ```-Q```: Threshold for removing sequences with lower quality. By default uses algorithm 1 (averages the quality scores for each read, so reads with the average score less than the threshold will be removed).
    - ```--altqfilter```: Use algorithm 2 when removing reads with lower quality (sums the quality scores that are converted into error percentages, which are numbers between 0 and 1, so reads with the sum greater than the threshold will be removed).
    - ```--min```: Minimum length of a read. Reads with a shorter length are removed. Defaults to 0.
    - ```--max```: Maximum length of a read. Reads with a longer length are removed. Defaults to 2^31 (very big number).
    - ```-N```: Remove reads that contains 'N'. Specify a decimal percentage after to remove reads that contain at least that percentage of 'N'. If no percentage is specified then the read will be removed if it contains at least one 'N'.
    - ```-a```: Specify any number of adapters and they will all be treated as 5' adapters for forwards reads. Add a '^' before a sequence to signify that it is anchored to the 5' end.
    - ```-A```: Specify any number of adapters and they will all be treated as 3' adapters for forwards reads. Add a '$' after a sequence to signify that it is anchored to the 3' end.
    - ```-z```: Specify any number of adapters and they will all be treated as 3' adapters for reversed reads. Add a '^' before a sequence to signify that it is anchored to the 3' end.
    - ```-Z```: Specify any number of adapters and they will all be treated as 5' adapters for reversed reads. Add a '$' after a sequence to signify that it is anchored to the 5' end.
    - ```-oA```: Minimum overlap at the ends of each read when removing adapters. Defaults to 3.
    - ```-oB```: Minimum overlap at the ends of each read when matching for a barcode. Defaults to 2^31 (very big number).
    - ```-oM```: Minimum overlap at the ends of each read when matching for a merge location. Defaults to 3.
    - ```-q```: Threshold for quality trim. Specify one number to trim the 3' end, and two numbers to trim 5' and 3' ends respectively. Default is no trimming (both numbers equal 0). Uses algorithm 1 by default.
    - ```--altqtrim```: Use an alternative algorithm for quality trimming (algorithm 2). This alternative algorithm is similar to Cutadapt's trimming algorithm.
    - ```--qtrimlen```: Length of quality trim's search area. Defaults to 1 if using algorithm 1 for trimming. Defaults to 2^31 (very big number) if using algorithm 2 for trimming.
    - ```-fB```: The barcode and enzyme matching can start at an offset position from 0 up to the max offset (depends on which offset makes the barcode/enzyme match better). Default is 0.
	- ```-fA```: The adapter matching can start at an offset position from 0 up to the max offset (depends on which offset makes the adapter match better). Default is 0.
    - ```-n```: Trims 'N' at the ends of each read. Specify a percentage after to trim with that percentage. Otherwise, the default percentage of 0.5 (50%) will be used.
	- ```-w```: Allow undetermined ('N') base pairs to match any other base pairs. If this command is not specified, then 'N' will not match any other base pair.
	- ```-S```: Only allow a single barcode match for a read. If there are multiple matches then the read is undetermined.
	- ```-nQ```: Remove reads that are not quality trimmed.
	- ```-nA```: Remove reads that does not contain any adapters.
	- ```-nM```: Remove reads that are not merged.
    - ```-R```: Check reversed reads for enzymes and barcodes (if applicable). Be sure to use this command when providing a sample file that also contains reversed barcodes or enzymes.
    - ```--cleardir```: Completely clears the output directory before running demultiplex! Be very careful so that it doesn't delete anything important!
    - ```--savetemp```: Save the temporary .gz files that are generated after demultiplexing and before removing duplicates. By default these will be deleted after removing the duplicates and generating the final output files.
    - ```--printprocessed```: Interval to print the number of reads processed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 80,000,000 reads. If reads are to be processed in parallel, then nothing will be printed.
    - ```--printduplicate```: Interval to print the number of duplicates removed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 5,000,000 duplicates.

- **```--dedup``` or ```-D```: Remove duplicates of one file.**

  *Required commands:*
    - ```-r```: Input .fastq file. If the input file ends with .gz or .gzip, they will be automatically treated as a gzipped file.
    - ```-i```: Index file for the input .fastq file. Specify the same number of files as ```-r```. The index files are necessary for deduplicating.

  *Optional commands:*
    - ```-o```: Output directory. Defaults to the directory of the input file.
    - ```-gz```: Gzip the output file.
    - ```-O```: Overwrite the input file.
    - ```-dF```: Keep the first encountered read when there are duplicates. Default action is keep first.
    - ```-dB```: Keep the read with best quality score when there are duplicates.
    - ```--savedup```: Save removed duplicates as gzipped files.
    - ```--umi```: Specify a number after to use that number as the UMI sequence length. If this command is not specified, the default UMI length is 12 bp. This command is only applicable when index files are also specified.
    - ```--printprocessed```: Interval to print the number of reads processed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 80,000,000 reads.
    - ```--printduplicate```: Interval to print the number of duplicates removed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 5,000,000 duplicates.

- **```--pairmerge``` or ```-m```: Merge paired-end reads of two files.**

  *Required commands:*
    - ```-r```: Input .fastq files. 1st file will be considered as forwards and 2nd file will be considered as reversed. If the input files end with .gz or .gzip, they will be automatically treated as gzipped files.

  *Optional commands:*
    - ```-p```: Allow reads to be processed in parallel (using multiple threads). Specifying a number after the command will set the batch size to that number. Otherwise, the batch size is 2048. Make sure multiple cores are available so the threads can take full advantage of each core.
    - ```-o```: Output directory. Defaults to the directory of the first input file.
    - ```-gz```: Gzip the output file.
    - ```-eM```: Maximum number of edits between two sequences to count as match for merging paired-end reads. Defaults to 1. Specify a percentage to use a percentage to calculate the allowable number of edits.
    - ```-oM```: Minimum overlap at the ends of each read when matching for a merge location. Defaults to 3.
    - ```-pM```: Use probability based matching when merging paired end reads. Using this will turn off regular, edit based matching. Specifying a percentage after will change the prior probability to that value. Otherwise, the default probability of 50% is used. This probability is essentially the estimated chance that an overlap would appear in the read, so it can be merged.
    - ```-w```: Allow undetermined ('N') base pairs to match any other base pairs. If this command is not specified, then 'N' will not match any other base pair.
    - ```-nM```: Remove reads that are not merged.
    - ```--printprocessed```: Interval to print the number of reads processed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 80,000,000 reads. If reads are to be processed in parallel, then nothing will be printed.

- **```--filter``` or ```-f```: Combination of quality trim, remove adapters, and other features on one file.**

  *Required commands:*
    - ```-r```: Input .fastq file. If the input file ends with .gz or .gzip, they will be automatically treated as a gzipped file.

  *Optional commands:*
    - ```-p```: Allow reads to be processed in parallel (using multiple threads). Specifying a number after the command will set the batch size to that number. Otherwise, the batch size is 2048. Make sure multiple cores are available so the threads can take full advantage of each core.
    - ```-o```: Output directory. Defaults to the directory of the input file.
    - ```-gz```: Gzip the output file.
    - ```-O```: Overwrite the input file.
    - ```-Q```: Threshold for removing sequences with lower quality. By default uses algorithm 1 (averages the quality scores for each read, so reads with the average score less than the threshold will be removed).
    - ```--altqfilter```: Use algorithm 2 when removing reads with lower quality (sums the quality scores that are converted into error percentages, which are numbers between 0 and 1, so reads with the sum greater than the threshold will be removed).
	- ```-eA```: Maximum number of edits between two sequences to count as match for adapters. Defaults to 1. Specify a percentage to use a percentage to calculate the allowable number of edits.
    - ```-iA```: Allow insertions and deletions, in addition to substitutions, for adapter matching.
    - ```-pA```: Use probability based matching for adapters. Using this will turn off regular, edit based matching. Specifying a percentage after will change the prior probability to that value. Otherwise, the default probability of 50% is used. This probability is essentially the estimated chance that a certain adapter would appear in the read.
	- ```--min```: Minimum length of a read. Reads with a shorter length are removed. Defaults to 0.
    - ```--max```: Maximum length of a read. Reads with a longer length are removed. Defaults to 2^31 (very big number).
    - ```-N```: Remove reads that contains 'N'. Specify a decimal percentage after to remove reads that contain at least that percentage of 'N'. If no percentage is specified then the read will be removed if it contains at least one 'N'.
    - ```-a```: Specify any number of adapters and they will all be treated as 5' adapters for forwards reads. Add a '^' before a sequence to signify that it is anchored to the 5' end.
    - ```-A```: Specify any number of adapters and they will all be treated as 3' adapters for forwards reads. Add a '$' after a sequence to signify that it is anchored to the 3' end.
    - ```-oA```: Minimum overlap at the ends of each read when removing adapters. Defaults to 3.
    - ```-q```: Threshold for quality trim. Specify one number to trim the 3' end, and two numbers to trim 5' and 3' ends respectively. Default is no trimming (both numbers equal 0). Uses algorithm 1 by default.
    - ```--altqtrim```: Use an alternative algorithm for quality trimming (algorithm 2). This alternative algorithm is similar to Cutadapt's trimming algorithm.
    - ```--qtrimlen```: Length of quality trim's search area. Defaults to 1 if using algorithm 1 for trimming. Defaults to 2^31 (very big number) if using algorithm 2 for trimming.
    - ```-n```: Trims 'N' at the ends of each read. Specify a percentage after to trim with that percentage. Otherwise, the default percentage of 0.5 (50%) will be used.
	- ```-fA```: The adapter matching can start at an offset position from 0 up to the max offset (depends on which offset makes the adapter match better). Default is 0.
	- ```-w```: Allow undetermined ('N') base pairs to match any other base pairs. If this command is not specified, then 'N' will not match any other base pair.
	- ```-nQ```: Remove reads that are not quality trimmed.
	- ```-nA```: Remove reads that does not contain any adapters.
    - ```--printprocessed```: Interval to print the number of reads processed. Will also print the elapsed time since the start of the currently running process and the current memory usage. Default interval is every 80,000,000 reads. If reads are to be processed in parallel, then nothing will be printed.