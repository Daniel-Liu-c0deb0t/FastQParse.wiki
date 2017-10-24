The program supports both Hamming distance (substitutions only) and Levenshtein distance (insertions, deletions, and substitutions, ```-iA``` or ```-iB```) for matching and searching. For both distance metrics, the weight of the operations is 1 edit.

### Matching:
The [Wagner-Fischer](https://en.wikipedia.org/wiki/Wagner%E2%80%93Fischer_algorithm) dynamic programming algorithm is used to find the Levenshtein distance. The algorithm is modified to only use two rows when calculating the edit distance to save memory. For Hamming distance, a very simple algorithm to count the number of differences is used.

### Searching:
A variant of the Wagner-Fischer algorithm is used for Levenshtein distance calculation. For Hamming distance, a simple try every single position for a match algorithm is used. Because indels can change the length of the sequence the program is trying to match, searching instead of matching is used for finding the barcode and enzyme. Algorithm 1 for finding adapter locations in a read also uses this search.
By initializing the dynamic programming array's first row with zeros, using Ukkonen's cutoff trick (saves time through the property of diagonal monotonicity), and two column arrays, the algorithm can handle searching with indels efficiently.
To handle semi-global alignment, both the last row and the last column of the dynamic programming array is checked for matches. The origin, or the starting index, of each cell in the dynamic programming is also saved so that the algorithm knows the starting locations of each match.
5' adapters and the reads that need to be checked are reversed, so that the algorithm for matching 3' adapters can be reused. Each matched index needs to be reversed back to an ending index for the match, in the read.
Before using the more time consuming algorithm to calculate the Levenshtein distance, the faster Hamming distance algorithm is used first.
The algorithm for calculating Levenshtein distance is very similar to [Cutadapt's](http://cutadapt.readthedocs.io/en/stable/) matching algorithm.