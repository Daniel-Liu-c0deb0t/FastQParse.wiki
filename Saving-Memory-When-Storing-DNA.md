In order to keep memory usage as low as possible during deduplication (already processed sequences needs to be saved when deduplicating), FastQParse compresses a single DNA character (2 bytes in memory) to 3 bits, which is then saved in a BitSet instead of a string.

Actually, there is a better compression algorithm, but it is not implemented in FastQParse yet.