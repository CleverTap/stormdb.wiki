> Required reading: [Data Consistency](Data-Consistency)

When the database is opened, it checks for existing data.

There are two possible scenarios here:
1. All the data previously written is intact
1. There's some corruption, or impartial writes to either the WAL file or the data file

StormDB cannot operate normally under the second scenario.

As a result, the WAL file and the data file are reconstructed. Reconstruction happens by reading both the files (WAL and data) sequentially from the start, and verifying the CRC32 checksum for every block. If a checksum occurs, the entire block is discarded (which means a total of 128 records are lost).

Once recovery completes, the index is build, and the database can continue with regular operations.