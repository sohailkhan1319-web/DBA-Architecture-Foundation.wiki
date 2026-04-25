
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/dda8fc46-726a-43c2-a260-79a8785de22c" />


____________________________________________________Welcome to the DBA-Architecture-Foundationwiki!______________________________________________________

1. Oracle database architecture divided into two parts ---- Logical  , Physical

**Logical** - we call it an instance, which is a combination of the SGA and background processes.

**Physical** - we have the storage of our database, including datafiles,controlfiles,redologfile.

**SGA** - The SGA (System Global Area) includes components such as the shared pool (which contains the SQL area , library cache , data dictionary cache  and Optimizer), database buffer cache, redo log buffer, Java pool, large pool, and streams pool.

**Backgroug Processes**- The main background processes are SMON (System Monitor), PMON (Process Monitor), DBWn (Database Writer), ARCn (Archiver), CKPT (Checkpoint), and LGWR (Log Writer).

**SQL Area** --- The SQL area stores SQL statements.
**Library Cache** ---- The library cache is used to check and reuse parsed SQL and performs syntax validation.
**Data Dictionary** ----- The data dictionary is used for semantic checking, such as validating table names, column names, and user permissions.
**Optimizer** ---- The optimizer generates multiple execution plans and selects the most efficient one.

**Data Buffer Cache** ---- The database buffer cache temporarily stores data blocks. These blocks are categorized into four types: free blocks, pinned                          blocks, clean (or unmodified) blocks, and dirty blocks.
                           Free blocks are available for use, pinned blocks are currently in use, clean blocks are not modified, and dirty blocks have  been modified but not yet written to disk.

**Cache Hit And Cache Miss** ----- In the database buffer cache, there are two possible outcomes when a query requests a data block: 
                                   A cache hit occurs when the requested data block is already present in the buffer cache, allowing fast access.
                                   A cache miss occurs when the data block is not in the cache, requiring it to be read from disk.

**DDl and DML statements** ----- DML statements are used to manipulate data, such as SELECT, INSERT, UPDATE, and DELETE, whereas DDL statements are used  to define or modify the database structure, such as CREATE, ALTER, DROP, and TRUNCATE.
                                 DML → INSERT, UPDATE, DELETE (modify data)
                                 DDL → CREATE, ALTER, DROP (structure)
                                 DQL → SELECT (retrieve data)

**Redolog Buffer Cache** ------  The redo log buffer temporarily stores all changes made by DML and DDL statements.
                                 When a COMMIT is issued, these changes are written to the redo log files along with a System Change Number (SCN)

**User Process and Server Process** -----  The user process is a client-side process that sends SQL requests to the database, while the server process                            receives those requests, processes them by interacting with the SGA and database files, and returns the results back to the user

                                  __________________________________BACKGROUND PROCESSES__________________________________

> DBWn
> LGWR
> CKPT
> SMON
> PMON
> ARCn

____DBWn____ ---- In Oracle Database, DBWn (Database Writer)—like DBW0, DBW1, DBW2—is a background process that writes changed (dirty blocks) from the   buffer cache   (memory) to data files (disk). The “n” means there can be multiple DB Writer processes for better performance. It does not write all data, only the modified data, and works when needed, such as when memory is full or during checkpoints, to keep data safe and free up space.
 
**__CKPT (Checkpoint Process)__**  In Oracle Database is a background process that updates checkpoint information (like SCN) in the datafile headers and control files, and signals DBWR to write dirty buffers to disk.

**Checkpoint information typically includes:**

                                             SCN (System Change Number)
                                             Redo log sequence number
                                             Checkpoint position (in redo log)
                                             Timestamp of checkpoint

In Oracle Database, there are two types of checkpoints: Incremental and Full checkpoint.

Feature                        Incremental Checkpoint                     Full (Complete) Checkpoint

Execution                       Continuous (background)                   Occurs at specific events
Data Writing                    Gradual (some dirty buffers)              Maximum/all dirty buffers
Trigger                         Automatic (based on workload)             Manually Shutdown, log switch, offline(datafile/Tablespace)
Performance Impact              Low (smooth I/O)                          High (heavy I/O spike)
Header Update                   Control file + Datafile                   Control file + Datafile
Purpose                         Reduce recovery time gradually            Ensure full consistency

**LGWR(Log Writer)** - In Oracle Database lgwr is a background process that writes redo entries from the redo log buffer to the redo log files.
                       LGWR writes redo entries along with SCN, which helps in recovery and consistency.
 **When LGWR Writes**

                       On COMMIT (most important)
                       When redo log buffer is 1/3rd full
                       Before DBWR writes dirty buffers to datafiles
                       At least every 3 seconds
**SMON (System Monitor)** - Is a background process in Oracle Database responsible mainly for instance recovery and system maintenance.

                            In case of a crash or abnormal shutdown, SMON performs instance recovery in two phases:

                            First, it reads the redo log files and archived logs and applies all committed transactions to the datafiles (roll forward).
                            Then, it identifies any uncommitted transactions and rolls them back using undo data.

                            This ensures the database is brought back to a consistent state.

                            Additionally, SMON also cleans up temporary segments and performs space management tasks when required.

**PMON (Process Monitor)** - Is a background process in Oracle Database responsible for process recovery.

When a user process fails, PMON cleans up the failed session, releases resources such as memory and locks, and rolls back any uncommitted transactions. It also frees up resources in memory structures like the database buffer cache and helps restart failed server processes and register the instance with the listener.

**ARCn (Archiver process)** - Is a background process in Oracle Database responsible for archiving redo log files.

                              When the database is running in ARCHIVELOG mode and a redo log file becomes full, ARCn copies the contents of the redo log    file to archived log files for backup and recovery purposes.

                             These archived logs are essential for:
                             Media recovery
                             Point-in-time recovery


PFILE (Parameter File)
                             It is a text file (init.ora)
                             Can be manually edited
                             Changes require a database restart to take effect
                             Less flexible and used mostly for basic configuration or recovery
                             PFILE is manual and static

SPFILE (Server Parameter File)
                            It is a binary file (spfile.ora)
                            Cannot be edited manually (managed using SQL commands)
                            Changes can be made using:
                            ALTER SYSTEM SET parameter=value SCOPE=SPFILE/BOTH;
                            SPFILE is automatic and dynamic
___*******NOTE*******___   Both PFILE and SPFILE are stored in the default Oracle home location $ORACLE_HOME/dbs
(/u01/app/oracle/product/19.0.0/dbhome_1/dbs/(init.ora) , (spfile.ora)

In Oracle Database, datafiles are organized into different tablespaces:

**SYSTEM ** Tablespace stores metadata like users, privileges, and data dictionary.
**SYSAUX**  Is an auxiliary tablespace that stores monitoring data like AWR snapshots.
**USERS**   Tablespace stores user data such as tables and indexes.
**TEMP**    Tablespace is used for temporary operations like sorting, grouping, and joins.
**UNDO**    Tablespace stores old data for rollback and read consistency, and works based on undo retention.

If undo data is overwritten before a query finishes, it can lead to ORA-01555 (snapshot too old error).

**NOTE**   Undo retention (default ~15 minutes, depends on configuration)
           Happens when:
           Query runs too long
           Undo data is overwritten before query completes
Reason:
 
          Undo retention expired OR space is insufficient

**PGA (Program Global Area)**
                              PGA is a private memory area allocated for each server process
                              It is created outside the SGA (instance memory)
                              Used only by a single user/session
**Contains:**
                              sorting area (ORDER BY, GROUP BY)
                              SQL work areas
                              session-specific processing data
                              PGA is mainly used in dedicated server mode

**UGA (User Global Area)**
                              UGA stores session-related information
                              Its location depends on server type:
                              Dedicated server process → UGA is inside PGA
                              Shared server process → UGA is inside SGA (Large Pool)

**DATAFILES & TABLESPACES**   In Oracle Database, datafiles are physical files stored on disk, while tablespaces are logical structures used to organize data.
                              A tablespace can have multiple datafiles, and a database can have up to 1022 datafiles (based on DB configuration like DB_FILES parameter).
                              The maximum size of a datafile depends on block size, for example:

                              8 KB block → 32 GB
                              4 KB → 16 GB
                              16 KB → 64 GB

                             There are two types of tablespaces:
                             Smallsize → multiple datafiles
                             Bigsize → single large datafile (can go up to TB range)

**Row-Level Lock (TX Lock)**
                             Applied on individual rows
                             Triggered by: INSERT, UPDATE, DELETE
                             Lock type: TX (Transaction Lock)
                     Prevents:
                             Other sessions from modifying same rows
                     Allows:
                             Reads using read consistency (UNDO)

**Table-Level Lock (TM Lock)**
                                Applied on entire table
                      Lock type: TM (DML Enqueue Lock)
Occurs:
                            Automatically during DML
                            Explicitly using LOCK TABLE
Lock modes:
            RS (Row Share)
            RX (Row Exclusive)
            S (Share)
            SRX (Share Row Exclusive)
            X (Exclusive)
Prevents:
            Conflicting DML / DDL operations

**Deadlock**
              Situation where sessions block each other cyclically
Example:
             Session 1 → Row A → waits for Row B
             Session 2 → Row B → waits for Row A
Oracle action:
              Detects automatically
              Kills one transaction
Error:
              ORA-00060: deadlock detected
