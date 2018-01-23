### Algorithms:
- [Quality Trim](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Quality-Trim)
- [Quality Filter](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Quality-Filter)
- [Trim 'N'](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Trim-'N')
- [Removing Adapters](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Remove-Adapters)
- [Merge Paired-Ends](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Merge-Paired-Ends)
- [Match Barcode and Enzyme](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Match-Barcode-and-Enzyme)
- [Searching and Matching](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Searching-and-Matching)
- [Deduplicate (UMI)](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Deduplicate-UMI)
- [Saving Memory When Storing DNA](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Saving-Memory-When-Storing-DNA)

### Order of Operations for Demultiplex:
1. Remove reads with 'N' or with a large percent of it being 'N' (```-N```).
2. Remove reads with lower overall quality (```-Q```).
3. Match and keep or remove barcode and enzyme (```-kB``` and ```-kE```).
4. Trim 'N' (```-n```).
5. Quality trim (```-q```).
6. Remove adapters (```-a``` and ```-A``` and ```-z``` and ```-Z```).
7. Merge paired-ends (```-m```).
8. Remove reads with length less than or greater than thresholds (```--min``` and ```--max```).
9. Output!
10. Read each output file and deduplicate each file's reads (```-dF``` and ```-dB```).
11. Output again!

### Other Implementation Details:
- Greatly increased buffer size for less input/output operations at the cost of more memory usage.
- Demultiplexing, merging paired-ends, deduplicating, and other filtering algorithms can be ran seperately.
- Demultiplexing, merging paired-ends, and other filtering algorithms can be multi-threaded (parallel processing of reads) by using the ```-p``` command.