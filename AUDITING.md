                                                                        AUDITING
Auditing in Oracle Database is a security mechanism used to track and record database activities such as user logins, SQL operations like SELECT, INSERT, UPDATE, DELETE, and changes to database objects or privileges.

Oracle provides different types of auditing such as:

Standard Auditing (basic auditing of actions)
Fine-Grained Auditing (FGA) (tracks specific conditions or rows)
Unified Auditing (modern centralized auditing framework in Oracle 12c and above)

Most audit data is stored in database views/tables like:
DBA_AUDIT_TRAIL
DBA_FGA_AUDIT_TRAIL
UNIFIED_AUDIT_TRAIL


************************************************************************PRACTICAL************************************************************************

                                                            HOW TO CHECK AUDIT TRAIL LOCATION

SQL> show parameter audit;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
audit_file_dest 		     string	 /u01/app/oracle/admin/prod/adu
						 mp
audit_sys_operations		     boolean	 TRUE
audit_syslog_level		     string
audit_trail			     string	 DB
unified_audit_common_systemlog	     string
unified_audit_sga_queue_size	     integer	 1048576
unified_audit_systemlog 	     string

                                         BEFORE STARTING AUDITING, THE AUDIT_TRAIL PARAMETER MUST BE SET TO DB,EXTENDED

SQL> show parameter audit;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
audit_file_dest 		     string	 /u01/app/oracle/admin/prod/adu
						 mp
audit_sys_operations		     boolean	 TRUE
audit_syslog_level		     string
audit_trail			     string	 DB
unified_audit_common_systemlog	     string
unified_audit_sga_queue_size	     integer	 1048576
unified_audit_systemlog 	     string

SQL> alter system set audit_trail=DB,EXTENDED scope=spfile;
alter system set audit_trail=DB,EXTENDED scope=spfile
*
ERROR at line 1:
ORA-32001: write to SPFILE requested but no SPFILE is in use


SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string

SQL> create spfile from pfile;

File created.

SQL> shu immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORACLE instance started.

Total System Global Area 1862268160 bytes
Fixed Size		    8897792 bytes
Variable Size		 1124073472 bytes
Database Buffers	  721420288 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> show parameter spfile;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
spfile				     string	 /u01/app/oracle/product/19.0.0
						 /dbhome_1/dbs/spfileprod.ora
SQL> alter system set audit_trail=DB,EXTENDED scope=spfile;

System altered.

SQL> show parameter audit;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
audit_file_dest 		     string	 /u01/app/oracle/admin/prod/adu
						 mp
audit_sys_operations		     boolean	 TRUE
audit_syslog_level		     string
audit_trail			     string	 DB, EXTENDED
unified_audit_common_systemlog	     string
unified_audit_sga_queue_size	     integer	 1048576
unified_audit_systemlog 	     string


                                                  NOW WE NEED TO ENABLE SESSION AUDITING FOR A PARTICULAR USER

SQL> AUDIT SESSION BY poco;

Audit succeeded.

SQL> desc dba_audit_session;
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 OS_USERNAME														    VARCHAR2(255)
 USERNAME														    VARCHAR2(128)
 USERHOST														    VARCHAR2(128)
 TERMINAL														    VARCHAR2(255)
 TIMESTAMP														    DATE
 ACTION_NAME														    VARCHAR2(28)
 LOGOFF_TIME														    DATE
 LOGOFF_LREAD														    NUMBER
 LOGOFF_PREAD														    NUMBER
 LOGOFF_LWRITE														    NUMBER
 LOGOFF_DLOCK														    VARCHAR2(40)
 SESSIONID													   NOT NULL NUMBER
 RETURNCODE													   NOT NULL NUMBER
 CLIENT_ID														    VARCHAR2(128)
 SESSION_CPU														    NUMBER
 EXTENDED_TIMESTAMP													    TIMESTAMP(6) WITH TIME ZONE
 PROXY_SESSIONID													    NUMBER
 GLOBAL_UID														    VARCHAR2(32)
 INSTANCE_NUMBER													    NUMBER
 OS_PROCESS														    VARCHAR2(16)

SQL> SELECT username,returncode,ACTION_NAME,TO_CHAR(timestamp, 'DD-MON-YYYY HH24:MI:SS') AS login_time from dba_audit_session where username = 'POCO' ORDER BY timestamp;

USERNAME	     RETURNCODE ACTION_NAME		     LOGIN_TIME
-------------------- ---------- ---------------------------- --------------------
POCO			      0 LOGON			     28-APR-2026 12:14:16
POCO			      0 LOGOFF BY CLEANUP	     29-APR-2026 12:20:34
POCO			      0 LOGON			     29-APR-2026 13:43:15
POCO			      0 LOGOFF			     29-APR-2026 13:56:19

                                                          NOW WE NEED TO ENABLE TABLE AUDITING.

SQL> audit table;

Audit succeeded.

SQL> audit select,insert,update,delete on scott.emp by access;

Audit succeeded.

SQL> desc dba_audit_trails;
ERROR:
ORA-04043: object dba_audit_trails does not exist


SQL> desc dba_audit_trail; 
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 OS_USERNAME														    VARCHAR2(255)
 USERNAME														    VARCHAR2(128)
 USERHOST														    VARCHAR2(128)
 TERMINAL														    VARCHAR2(255)
 TIMESTAMP														    DATE
 OWNER															    VARCHAR2(128)
 OBJ_NAME														    VARCHAR2(128)
 ACTION 													   NOT NULL NUMBER
 ACTION_NAME														    VARCHAR2(28)
 NEW_OWNER														    VARCHAR2(128)
 NEW_NAME														    VARCHAR2(128)
 OBJ_PRIVILEGE														    VARCHAR2(32)
 SYS_PRIVILEGE														    VARCHAR2(40)
 ADMIN_OPTION														    VARCHAR2(1)
 GRANTEE														    VARCHAR2(128)
 AUDIT_OPTION														    VARCHAR2(40)
 SES_ACTIONS														    VARCHAR2(19)
 LOGOFF_TIME														    DATE
 LOGOFF_LREAD														    NUMBER
 LOGOFF_PREAD														    NUMBER
 LOGOFF_LWRITE														    NUMBER
 LOGOFF_DLOCK														    VARCHAR2(40)
 COMMENT_TEXT														    VARCHAR2(4000)
 SESSIONID													   NOT NULL NUMBER
 ENTRYID													   NOT NULL NUMBER
 STATEMENTID													   NOT NULL NUMBER
 RETURNCODE													   NOT NULL NUMBER
 PRIV_USED														    VARCHAR2(40)
 CLIENT_ID														    VARCHAR2(128)
 ECONTEXT_ID														    VARCHAR2(64)
 SESSION_CPU														    NUMBER
 EXTENDED_TIMESTAMP													    TIMESTAMP(6) WITH TIME ZONE
 PROXY_SESSIONID													    NUMBER
 GLOBAL_UID														    VARCHAR2(32)
 INSTANCE_NUMBER													    NUMBER
 OS_PROCESS														    VARCHAR2(16)
 TRANSACTIONID														    RAW(8)
 SCN															    NUMBER
 SQL_BIND														    NVARCHAR2(2000)
 SQL_TEXT														    NVARCHAR2(2000)
 OBJ_EDITION_NAME													    VARCHAR2(128)
 DBID															    NUMBER
 RLS_INFO														    CLOB
 CURRENT_USER														    VARCHAR2(128)

SQL> select os_username,username,SESSIONID,TIMESTAMP,SCN,SQL_TEXT from dba_audit_trail;

OS_USERNAME	     USERNAME		   SESSIONID TIMESTAMP	      SCN SQL_TEXT
-------------------- -------------------- ---------- --------- ---------- ------------------------------------------------------------
oracle		     SOHAIL		      140010 28-APR-26
oracle		     SOHAIL		      140010 28-APR-26	  1044919
oracle		     SOHAIL		      140010 28-APR-26	  1044925
oracle		     SOHAIL		      140010 28-APR-26	  1045204
oracle		     SOHAIL		      140010 28-APR-26	  1045218
oracle		     SOHAIL		      150004 28-APR-26
oracle		     SOHAIL		      150004 28-APR-26
oracle		     LONDON		      150012 28-APR-26
oracle		     LONDON		      150012 28-APR-26	  1047738
oracle		     LONDON		      150012 28-APR-26
oracle		     POCO		      160007 28-APR-26
oracle		     POCO		      160007 28-APR-26	  1050861
oracle		     POCO		      160007 28-APR-26	  1050947
oracle		     POCO		      160007 29-APR-26
oracle		     POCO		      160025 29-APR-26
oracle		     POCO		      160025 29-APR-26
oracle		     SOHAIL		      160029 29-APR-26
oracle		     SOHAIL		      160029 29-APR-26	  1061924 select * from scott.emp
oracle		     SOHAIL		      160029 29-APR-26	  1061930 select * from scott.emp
oracle		     SOHAIL		      160029 29-APR-26	  1062288 update scott.emp set sal=200 where EMPNO=7369
oracle		     SOHAIL		      160029 29-APR-26	  1062316 delete scott.emp where ENAME='FORD'


