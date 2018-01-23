The program supports Hamming distance (substitutions only), Levenshtein distance (insertions, deletions, and substitutions, ```-iA``` or ```-iB```), and probability (Bayesian) for searching. For both of the distance metrics, the weight of each operation is 1 edit.
Searching, or matching, is attempting to find the pattern string within a text string. The search can be "fuzzy," meaning that there can be differences (also known as errors or edits) between the pattern and the actual text.

### Edit Based:
This is slightly different from computing edit distance, as the algorithm is searching for locations within text that approximately matches the pattern. The number of edits for those matching locations are computed, and the matching location with the least amount of edits is used. There is a threshold for the number of edits to allow, and this threshold can be a percentage to treat longer patterns and shorter patterns differently and more fairly.
A variant of the [Wagner-Fischer](https://en.wikipedia.org/wiki/Wagner%E2%80%93Fischer_algorithm) algorithm is used for Levenshtein distance calculation. The variant (Myer's bit vector algorithm) uses bit operations to update the dynamic programming array, which is very efficient. The algorithm works best on shorter patterns, which is the case for most barcodes and adapters.
For Hamming distance, the [Bitap algorithm](https://en.wikipedia.org/wiki/Bitap_algorithm) is used, which also utilizes bit operations to speed up the matching.

To allow semi-global alignment (lets the patterns hang off the ends of the text), special characters, that matches any base pair, are added to the string.

3' patterns (such as adapters) and the reads that need to be checked are reversed, so that the algorithm for matching 5' patterns can be reused. Each matched index needs to be reversed back to an ending index for the match, in the read.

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