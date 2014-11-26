# Notes
* A consistent read is done using a snapshot.
* A current read is done using the latest committed version of a row and latest means **right now**, not the snapshot from statement start.
* A locking read is done as part of the WHERE clause processing for INSERT ... SELECT, UPDATE, DELETE and SELECT ... FOR UPDATE statements.

# Features
* Read committed and repeatable read will be provided.
* Read committed and repeatable read provide consistent read for SELECT statements via a snapshot per statement for read committed and snapshot per transaction for repeatable read.
* Rows matched for locking-reads are locked until commit or rollback.
* When a row is locked by a concurrent transaction the lock attempt will wait until unlock or timeout. With read committed the waiter will re-evaluate the search condition for the row to confirm it still is matched. With repeatable read the behavior has yet to be decided when the row is changed and the waiter will proceed when the row is not changed (for example, the other transaction rolled back).

TODO:
* Determine whether locking reads use consistent or current reads.
* Determine whether early unlock can be done for rows when the row does not match non-index predicates.
* Determine what is done for repeatable read when there is a Snapshot isolation write conflict (see below).

# Background