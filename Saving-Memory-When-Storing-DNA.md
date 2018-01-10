In order to keep memory usage as low as possible during deduplicating (already processed sequences needs to be saved when deduplicating), FastQParse compresses a single DNA character (2 bytes in memory) into 3 bits, which is then saved in a Java BitSet instead of a string.

Actually, there is a better compression algorithm, but it is not implemented in FastQParse yet.