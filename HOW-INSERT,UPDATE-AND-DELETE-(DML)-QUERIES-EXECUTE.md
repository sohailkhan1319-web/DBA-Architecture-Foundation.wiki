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