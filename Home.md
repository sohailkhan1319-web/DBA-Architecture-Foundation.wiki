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
