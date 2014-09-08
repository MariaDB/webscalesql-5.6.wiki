This is documentation about how RocksDB Storage Engine supports RocksDB's Column Families.

# Assigning indexes to Column Families

Each index can be assigned a column family. Column Family is specified in the COMMENT field of the index:

```
create table t1 (
  col1 int,
  ...
  INDEX (col1) COMMENT 'column_family_name'
```

# Specifying Column Family parameters
RocksDB supports different parameters for column families.
At the moment, RocksDB-SE allows to specify these per-column family options:
* write_buffer_size
* target_file_size_base


# Listing column families
TODO

# Implementation details

Column families are created on demand. That is, when one creates a table with ``INDEX(...) COMMENT 'cf_name'``, RocksDB-SE will check whether column family named ``cf_name`` exists, and if not, column family will be created.

At the moment, the only place that stores information about which indexes are in which column families is the COMMENT field in table definitions.

There is currently no way to delete a column family. One may drop all indexes that use the column family, but this will not cause the column family to be dropped.


