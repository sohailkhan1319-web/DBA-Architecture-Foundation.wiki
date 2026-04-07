Welcome to the DBA-Architecture-Foundation wiki!

1. Oracle database architecture divided into two parts ---- Logical  , Physical

**Logical** - we call it an instance, which is a combination of the SGA and background processes.

**Physical** - we have the storage of our database, including datafiles,controlfiles,redologfile.

**SGA** - The SGA (System Global Area) includes components such as the shared pool (which contains the SQL area , library cache , data dictionary cache and Optimizer), database buffer cache, redo log buffer, Java pool, large pool, and streams pool.

**Backgroug Processes**- The main background processes are SMON (System Monitor), PMON (Process Monitor), DBWn (Database Writer), ARCn (Archiver), CKPT (Checkpoint), and LGWR (Log Writer).

**SQL Area** --- The SQL area stores SQL statements.
**Library Cache** ---- The library cache is used to check and reuse parsed SQL and performs syntax validation.
**Data Dictionary** ----- The data dictionary is used for semantic checking, such as validating table names, column names, and user permissions.
**Optimizer** ---- The optimizer generates multiple execution plans and selects the most efficient one.

