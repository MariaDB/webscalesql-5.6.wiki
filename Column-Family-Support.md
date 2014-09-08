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
At the moment, RocksDB-SE allows to use


# Listing column families
TODO

# Implementation details
.

