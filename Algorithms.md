### Algorithms:
- [Quality Trim](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Quality-Trim)
- [Quality Filter](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Quality-Filter)
- [Trim 'N'](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Trim-'N')
- [Remove Adapters](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Remove-Adapters)
- [Merge Paired-Ends](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Merge-Paired-Ends)
- [Match Barcode and Enzyme](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Match-Barcode-and-Enzyme)
- [Searching and Matching](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Searching-and-Matching)
- [Deduplicate (UMI)](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Deduplicate-UMI)
- [Saving Memory When Storing DNA](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Saving-Memory-When-Storing-DNA)

### Order of Operations:
1. Remove reads with 'N' or with a large percent of it being 'N' (```--non```).
2. Match and keep or remove barcode and enzyme (```--keepbarcode``` and ```--keepenzyme```).
3. Trim 'N' (```--ntrim```).
4. Quality trim (```-q```).
5. Remove adapters (```-a``` and ```-A``` and ```-z``` and ```-Z```).
6. Merge paired-ends (```-m```).
7. Remove reads with length less than or greater than thresholds (```--minlen``` and ```--maxlen```).
8. Output!
9. Read each output file and deduplicate each file's reads (```-k``` and ```-K```).
10. Output again!

### Other Implementation Details:
- Greatly increased buffer size for less input/output operations at the cost of memory.