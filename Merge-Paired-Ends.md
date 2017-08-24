Merge paired-ends reads according to their quality. Bp that are equal should increase the final quality score, while bp that are different should decrease the final quality score. The algorithms below are used to determine where the reads match so they can be merged.

Ex.

Bp to be merged are marked with '*'.
```
---*****--  <- Forwards read
   *****    <- Reversed read

  *****     <- Forwards read
--*****---  <- Reversed read

-----*****       <- Forwards read
     *****-----  <- Reversed read

**********  <- Forwards read
**********  <- Reversed read

----------            <- Forwards read
          ----------  <- Reversed read
```

### Algorithm 1:
Goes through all of the possible merge positions and finds the position with the maximum number of matches, and if there are many, find the position with the minimum edit distance, and if there are still many, use the first position found.

### Algorithm 2 ```--altmerge```:
Goes through all of the possible merge positions, but calculate the position with the maximum score. The score is calculated in a way similar to how PEAR does it, but assumes that 'N' always increases the score by 0.5, and the percentage of 'A', 'T', 'C', and 'G' are equivalent.