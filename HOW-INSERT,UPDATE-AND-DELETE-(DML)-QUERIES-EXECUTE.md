****************************************************** INSERT , UPDATE AND DELETE EXECUTION PLAN******************************************************


SQL (INSERT / UPDATE / DELETE)
                      │
                      ▼
                PARSING
        (Syntax + Semantic Check)
                      │
                      ▼
              BUFFER CACHE
     (Find block / create new block)
                      │
      ┌───────────────┼───────────────┐
      ▼               ▼               ▼

   INSERT           UPDATE          DELETE
      │               │               │
      ▼               ▼               ▼
 Create Row     Old Data → UNDO   Old Data → UNDO
 (New Data)     New Data Updated  Row Mark Deleted
      │               │               │
      └───────────────┴───────────────┘
                      │
                      ▼
               REDO LOG BUFFER
            (All changes recorded)
                      │
                      ▼
                   LGWR
                      │
                      ▼
              REDO LOG FILES
                      │
                      ▼
                   DBWn
                      │
                      ▼
                  DATAFILES


First, SQL statement comes and parsing happens, including syntax and semantic check.
Then Oracle searches or creates the data block in buffer cache.

For INSERT, a new row is created.
For UPDATE, old data is stored in undo and new data is updated.
For DELETE, old data is stored in undo and the row is marked as deleted.

All changes are recorded in redo log buffer.
Then LGWR writes redo to redo log files, and DBWn writes the data to datafiles.