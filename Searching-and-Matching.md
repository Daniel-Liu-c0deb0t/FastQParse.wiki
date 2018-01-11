The program supports Hamming distance (substitutions only), Levenshtein distance (insertions, deletions, and substitutions, ```-iA``` or ```-iB```), and probability (Bayesian) for matching and searching. For both of the distance metrics, the weight of each operation is 1 edit.

### Matching:
The [Wagner-Fischer](https://en.wikipedia.org/wiki/Wagner%E2%80%93Fischer_algorithm) dynamic programming algorithm is used to find the Levenshtein distance. The algorithm is modified to only use two rows when calculating the edit distance to save memory. For Hamming distance, a very simple algorithm to count the number of differences is used.

### Searching:
A variant of the Wagner-Fischer algorithm is used for Levenshtein distance calculation. For Hamming distance, a simple try every single position for a match algorithm is used. Because indels can change the length of the sequence the program is trying to match, searching instead of matching is used for finding the barcode and enzyme. Algorithm 1 for finding adapter locations in a read also uses this search.
By initializing the dynamic programming array's first row with zeros searching can be done. Using Ukkonen's cutoff trick (saves time through the property of diagonal monotonicity) and only two column arrays, the algorithm can handle searching with indels efficiently.
To handle semi-global alignment, both the last row and the last column of the dynamic programming array is checked for matches. The origin, or the starting index, of each cell in the dynamic programming is also saved so that the algorithm knows the starting locations of each match.
5' adapters and the reads that need to be checked are reversed, so that the algorithm for matching 3' adapters can be reused. Each matched index needs to be reversed back to an ending index for the match, in the read.
The algorithm for calculating Levenshtein distance is similar to [Cutadapt's](http://cutadapt.readthedocs.io/en/stable/) matching algorithm, as similar ideas were used.

### Probability Based:
Probability based searching uses Bayes' Theorem to determine whether a location is a match. The location that is a match and has the highest match probability is the resulting match location. For every single location, two models are used. One assumes that there is a match, and the other assumes that the match is created by random chance. The higher probability of these two is whether the location is or is not a match.
The two (general) formulas are here:

P(contains|match) = P(match|contains) * P(contains) / P(match)

Probability of having an adapter given that the base pairs match

P(not contains|random) = P(random|not contains) * (1 - P(contains)) / P(match)

Probability of not having an adapter given that the base pairs are random

P(contains) is the variable prior probability (estimate percentage of reads that has a match location)

P(match) is the sum of random and matching probability

P(match|contains) is probability of each base pair matching (seems like a match and actually is a match)

P(random|not contains) is probability of all random base pairs (seems like a match but actually is not)

The matching for merging paired end reads is similar, except there are more probabilities involved.

This is similar to [Scythe's](https://github.com/ucdavis-bioinformatics/scythe) probability based 3' adapter trimming algorithm.