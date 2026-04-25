                 ┌────────────────────────────┐
                 │     SQL Query Issued       │
                 └─────────────┬──────────────┘
                               │
                               ▼
              ┌────────────────────────────────┐
              │     Library Cache Check        │
              │   (Shared Pool / Hash Value)   │
              └─────────────┬──────────────────┘
                            │
            ┌───────────────┴───────────────┐
            │                               │
            ▼                               ▼
   ┌─────────────────┐            ┌──────────────────┐
   │   CACHE HIT     │            │   CACHE MISS     │
   │ (Soft Parsing)  │            │ (Hard Parsing)   │
   └──────┬──────────┘            └────────┬─────────┘
          │                                │
          │                                ▼
          │               ┌─────────────────────────────┐
          │               │        PARSING PHASE        │
          │               └─────────────┬───────────────┘
          │                             │
          │             ┌──────────────┴──────────────┐
          │             ▼                             ▼
          │     Syntax Check                 Semantic Check
          │   (Grammar validation)     (Table, column, privilege)
          │                             │
          │                             ▼
          │               ┌─────────────────────────────┐
          │               │      OPTIMIZER             │
          │               │ (Execution Plan Creation)  │
          │               └─────────────┬───────────────┘
          │                             │
          │               ┌─────────────▼──────────────┐
          │               │ Store in Library Cache     │
          │               │ (SQL + Execution Plan)     │
          │               └─────────────┬──────────────┘
          │                             │
          └──────────────┬──────────────┘
                         ▼
              ┌────────────────────────────┐
              │      EXECUTION PHASE       │
              └─────────────┬──────────────┘
                            │
              ┌─────────────▼──────────────┐
              │     Buffer Cache Check     │
              └─────────────┬──────────────┘
                            │
            ┌───────────────┴───────────────┐
            │                               │
            ▼                               ▼
   Cache Hit (Memory)              Cache Miss (Disk)
            │                               │
            ▼                               ▼
     Return Result                Read Datafiles → Load
                                into Buffer Cache → Return


******HARD PARCING - ****** 
                            Hard parsing happens when a query is executed for the first time and its hash value is not found in the Library Cache. This is also called a Library Cache miss.

In this case, Oracle first checks the Library Cache, but since no matching hash value is found, hard parsing is triggered.

First, the SQL statement goes through a syntax check, which validates the SQL structure and spelling. After that, it goes through a semantic check in the data dictionary, where Oracle verifies whether the required objects like tables and columns exist, and also checks user privileges.

Once both checks are successful, the query is passed to the optimizer, which generates multiple execution plans and selects the best one based on cost. This execution plan is then stored in the Library Cache.

After parsing, the server process checks the Database Buffer Cache to see if the required data blocks are available.

If the data is found in the cache (cache hit), the result is returned immediately to the user. If not (cache miss), the server process reads the data from the datafiles on disk, loads it into the buffer cache, and then returns the result to the user.