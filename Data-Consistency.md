Since StormDB addresses key-value pairs using an offset based strategy, the file contents must be perfectly aligned. If this is not the case (for example, partial writes, force kill) the entire database would be irrecoverable.

> Required reading: [Blocks](../Blocks)

To ensure that data is readable even in the face of all odds, StormDB implements two strategies:
1. A CRC32 checksum added at the end of each block (WAL and data files)
2. Appends a dummy key-value pair (aka sync marker)
    - In the data file, this marker is placed _before_ every block
    - In the WAL file, this marker is placed _after_ every block written (since it iterates from tail to head for the WAL file)


## Data file
```
+---------------------|--------------|----------+
| sync marker kv pair | 128 kv pairs | checksum |
+---------------------|--------------|----------+
```

## WAL file
```
+--------------+----------+---------------------+
| 128 kv pairs | checksum | sync marker kv pair |
+--------------+----------+---------------------+
```