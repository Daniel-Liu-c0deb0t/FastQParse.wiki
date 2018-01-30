Removes low quality reads.

### Average:
Averages all of the quality scores for each read and checks if it is lower than the threshold (```-Q```). Reads with average quality score lower than the threshold will be removed.

### Error Sum ```--alt-quality-filter```:
The number of bp expected to be wrong will be calculated for each read (sum of all bp error rates). Reads with a higher expected number of bp to be wrong than the threshold (```-Q```) will be removed.