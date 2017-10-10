The program supports both Hamming distance (substitutions only) and Levenshtein distance (insertions, deletions, and substitutions, ```--indelsa``` or ```--indelsb```) for matching and searching. For both distance metrics, the weight of the operations is 1 edit.

### Matching:
The [Wagner-Fischer](https://en.wikipedia.org/wiki/Wagner%E2%80%93Fischer_algorithm) dynamic programming algorithm is used to find the Levenshtein distance. The algorithm is modified to only use two rows when calculating the edit distance to save memory. For Hamming distance, a very simple algorithm to count the number of differences is used.

### Searching:
For searching with Levenshtein distance, the Seller's variant of the Wagner-Fischer algorithm is used, along with only using two rows to save memory. For Hamming distance, a simple try every single position for a match algorithm is used. Because indels can change the length of the sequence the program is trying to match, searching instead of matching is used for finding the barcode and enzyme. Searching also has an offset which allows some indel cost depending where the match happens. Algorithm 1 for finding adapter locations in a read also uses this search.

Ex.

In normal Wagner-Fischer, the DP array looks like this:
```
----------------------------------------
      C   O   M   P   U   T   E   R
----------------------------------------
  U   0   1   2   3   4   5   6   7   8
  S   1   1   2   3   4   4   5   6   7
  E   2   2   2   3   4   5   5   6   7
  R   3   3   3   3   4   5   6   5   6
      4   4   4   4   4   5   6   6   5
----------------------------------------
```
Where the bottom right value is the edit distance. Note that DP[i][j] is the edit distance between [0, i) of string 1 and [0, j) of string 2 (basically the character at index i or index j is NOT included, which is why the DP array needs to be 1 larger than the strings in each dimension).

The Seller's variant basically makes the first row all 0, so the array would look like this:
```
----------------------------------------
      C   O   M   P   U   T   E   R
----------------------------------------
  U   0   0   0   0   0   0   0   0   0
  S   1   1   1   1   1   0   1   1   1
  E   2   2   2   2   2   1   1   2   2
  R   3   3   3   3   3   2   2   1   2
      4   4   4   4   4   3   3   2   1
----------------------------------------
```
It basically removes the extra insertion cost incurred when the match starts at an offset position. To find the ending position and the actual minimum edit distance, take the minimum of the last row and get its index. The result is that 1 is the edit distance, and the match's end + 1 is at index 8. The first row is the extra cost for starting the match later, and the bottom row is the edit distance from the start to that index.

But what if the program needs to have free offsets up to a certain point, and then after that the offsets start to cost? Then the algorithm will be a combination of the two previous ones.
```
----------------------------------------
      C   O   M   P   U   T   E   R
----------------------------------------
  U   0   0   0   0   1   2   3   4   5
  S   1   1   1   1   1   1   2   3   4
  E   2   2   2   2   2   2   2   3   4
  R   3   3   3   3   3   3   3   2   3
      4   4   4   4   4   4   4   3   2
----------------------------------------
```
That is how the array would look like if the program can have up to 3 insertion edits (offset) for free. After that, insertion edits cost 1. With that algorithm, a list of candidate barcodes and their end positions can be accurately found (```--maxoffset[a or b]``` and ```--maxedit[a or b]``` affect the algorithm). Then the program will try to find an enzyme after each barcode, and for all of the barcode/enzyme pairs, find the one that ends at the largest index. To match the barcode, the program searches in the range, [0, offset + barcode length + max edit), of the current read with an offset specified by ```--maxoffset```. To match the enzyme, the program searches in the range, [barcode end, offset + barcode end + enzyme length + max edit), of the current read with an offset of 0. Note that the offset is included in the enzyme matching to match more reads.

To allow semi-global alignment, the string to be searched used to be padded with extra characters. Now, the string to be searched for can have its first row in the dynamic programming array be initialized with 0s, which will also let the matching algorithm accept semi-global matches. Use ```--minoverlap[a or b]``` to adjust the minimum overlap during semi-global alignment to reduce the number of false positive matches.

Substitution only matches are checked before checking for indel matches when indels are allowed, for faster speed.