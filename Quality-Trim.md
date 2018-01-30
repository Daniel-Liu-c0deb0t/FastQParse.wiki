Trims low quality bp from both ends of each read.

### Local Average:
Start from an end and average nearby lower quality bp with the current bp to reduce the current bp quality. If the reduced quality is less than the quality threshold, then we trim this bp and check the next bp. Otherwise, trimming is completed.

Ex.

Quality scores: 1, 10, 8, 5, 20, 6, 30

Trim from left end with threshold of 10 and radius (```--quality-trim-length```) of 1.
1. For 1: No change during average, and it is trimmed because it is less than the threshold.
2. For 10: Reduced during average (to 1 + 10 + 8 = 19, 19 / 3 < 10), and it is trimmed.
3. For 8: Reduced during average (to 8 + 5 = 13, 13 / 2 < 10), and it is trimmed.
4. For 5: No change during average, and it is trimmed.
5. For 20: Reduced during average (5 + 20 + 6 = 31, 31 / 3 > 10), but the result is still greater than 10, so the trimming stops.
Final quality scores: 20, 6, 30

To trim both ends, this algorithm will be ran twice, once for each end.

### Sum ```--alt-quality-trim```:
This algorithm is similar to [Cutadapt's quality trim algorithm](http://cutadapt.readthedocs.io/en/stable/guide.html#quality-trimming-algorithm), but it supports variable length search area (```--quality-trim-length```). The idea is to sum quality scores minus the threshold nearby to the current bp starting from an end and going towards the center, and keep trimming bases until the sum is greater than or equal to 0.

Ex.

Quality scores: 1, 10, 8, 5, 20, 6, 30

Trim from left end with threshold of 10 and length (```--quality-trim-length```) of 3.
1. For 1: Sum is 1 - 10 = -9, it is trimmed.
2. For 10: Sum is 1 - 10 + 10 - 10 = -9, it is trimmed.
3. For 8: Sum is 1 - 10 + 10 - 10 + 8 - 10 = -11, it is trimmed.
4. For 5: Sum is 10 - 10 + 8 - 10 + 5 - 10 = -7, it is trimmed.
5. For 20: Sum is 8 - 10 + 5 - 10 + 20 - 10 = 3, result is greater than 0, so trimming stops.
Final quality scores: 20, 6, 30

Same with algorithm 1, to trim both ends, this algorithm will be ran twice.

This algorithm is implemented as a sliding window, so the run time is faster.