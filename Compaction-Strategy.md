> Required reading: TBD

Since the WAL file may contain duplicated records for keys, StormDB compacts the database periodically.

The general strategy is:
1. Flush the current WAL buffer
1. Create a new WAL file with an extension of `.next`
1. Point all new writes to go to the new WAL file created
1. Loop over the old WAL file and the data file to produce `data.next`
1. Move the old WAL and current data file to `{}.del`
1. Rename the new WAL file to the current WAL file (remove the `.next` extension)
1. Rename `data.next` to the data file
1. Delete the `*.del` (these represent the old WAL and data files)