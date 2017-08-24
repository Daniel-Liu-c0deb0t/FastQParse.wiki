Removes low quality reads.

### Algorithm 1:
Averages all of the quality scores for each read and checks if it is lower than the threshold (```--qfilter```). Reads with average quality score lower than the threshold will be removed.

### Algorithm 2 ```--altqfilter```:
The number of expected number of bp to be wrong will be calculated for each read (sum of all bp error rates). Reads with a higher expected number of bp to be wrong than the threshold (```--qfilter```) will be removed.