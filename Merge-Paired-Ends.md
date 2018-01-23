Merge paired-ends reads according to their quality. Bp that are equal should increase the final quality score, while bp that are different should decrease the final quality score. The algorithms below are used to determine where the reads match so they can be merged.

Ex.

Base pairs to be merged are marked with '*'.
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

### Edit Based:
Goes through all of the possible merge positions and finds the position with the maximum number of matches, and if there are many, find the position with the minimum edit distance, and if there are still many, use the first position found.

### Probability Based ```-pM```:
Finds the merge location that has the highest probability of matching and merges at that location. This algorithm also allows semi-global alignment.