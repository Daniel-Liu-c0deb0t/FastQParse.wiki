Deduplicating basically just removes reads with duplicate random UMI in the index files. Deduplicating paired-ends files will remove the forwards and reversed reads if the forwards index file's UMI is a duplicate. The first read out of all the duplicates can be kept (```-dF```), or the best quality read out of all the duplicates can be kept (```-dB```).

### Keeping the First Read Out of Duplicate Reads:
Save each UMI sequence in a HashSet, and any read that comes after that has the same UMI sequence (can be found very fast using the HashSet) will be removed.

### Keeping the Highest ("Best") Quality Read Out of Duplicate Reads:
Save each UMI sequence along with all of the read information (actual sequence data, rest of the index sequence, the descriptions, the qualities) in a HashMap. If there is a duplicate, compare the qualities, and the better quality UMI sequence and its read information is kept. After processing the whole file, the HashMap will contain the best quality unique UMI reads.

A HashSet or HashMap basically assigns a number (hash) to each key (in this case, string of characters) that is saved in them. It is part of Java's standard library.

### Things to Note:
- The sequence data is stored as bits when they are saved in the HashSet and HashMap to save memory. More information about storing DNA [here](https://github.com/Daniel-Liu-c0deb0t/FastQParse/wiki/Saving-Memory-When-Storing-DNA).
- Quality scores are stored as an array of bytes instead of in a String because quality scores are small numbers.
- Deduplicating is done after demultiplex, on each individual demultiplexed file, to make sure that not too many reads are saved in the memory (it is slower though).
- The program will automatically garbage collect using ```System.gc()``` after processing each file to save memory (lots of garbage is generated after the HashMap or HashSet goes out of scope).
- TreeMap, HashMap, and a custom Trie class were all tested, and HashMap was the most efficient in both memory usage and speed of inserting an element and checking for an element.
- When finding the best quality, a second method that goes through the files twice to save memory was tested (with TreeMap, HashMap, and a custom Trie class), but the time it takes to read the files again outweighs the memory saved.