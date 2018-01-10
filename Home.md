**FastQParse**, a Java toolkit for processing DNA reads for the GBS (Genotyping by Sequencing) pipeline.

### Description:
FastQParse handles the initial processing for the GBS pipeline. The processed reads can then be analyzed. FastQParse can integrate the many steps in the preprocessing into one single command and support fastq files with UMI. This simplifies the initial processing steps, while providing all of the needed functions. 

### Features:
- Demultiplex single or paired-end reads (two matching algorithms)
- Deduplicate (UMI)
- Support for UMI index files
- Merge paired-end reads (two matching algorithms)
- Quality trim (two trimming algorithms)
- Remove adapters (5' or 3' and anchored or not anchored, two matching algorithms)
- Gzip input/output
- Support for different types of mismatches (Hamming, Levenshtein, or Bayesian probability)
- Remove reads with low average quality or high expected error rate
- Comprehensive stats when demultiplexing (.stats file)
- Dump removed reads to other files
- Do most of the above in one step (automatically "chains" demultiplex, quality trim, remove adapters, merge paired ends, etc. together)
- Or use quality trim, remove adapters, merge paired ends, and deduplicate as "standalone" features (ex. only remove adapters in one file)
- Parallel processing using multi-threading
- And more...

### License:
MIT License