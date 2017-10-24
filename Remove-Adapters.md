Removes specified adapters from the 5' and 3' ends of the forwards and reversed reads. Adapters can be anchored or not anchored.

Ex.

**5' adapter for forwards read:**
```
******----  <- Read (* is bp to be removed)
   ---      <- Adapter (matches here)
```

**3' adapter for forwards read:**
```
----******  <- Read (* is bp to be removed)
    ---     <- Adapter (matches here)
```

**Anchored 5' adapter for forwards read:**
```
***-------  <- Read (* is bp to be removed)
---         <- Adapter (matches here)
```

### Algorithm 1:
This algorithm searches for the best match location, and if there are many, use the longest match found. Then it will remove the adapter and any bp from the adapter location to the 5' or 3' ends (depends on which end is specified in the command). For adapters for the 5' end, matching is handled with the reverse of the read and adapter. Then the index is reversed and the adapter is removed along with everything between it and the 5' end. The sequence used to be searched will be padded with 'N' to allow the adapter to hang off the ends (semi-global alignment). Now, the dynamic programming array is initialized and checked differently to allow semi-global alignment.

### Algorithm 2 ```--altadapter``` (not recommended **at all**!):
This algorithm allows semi-global alignment. The algorithm searches for the match with the most number of bp that match, if there are many, then search for the match with the least edit distance from the adapter sequence, and if there are still many, then use the first location found.