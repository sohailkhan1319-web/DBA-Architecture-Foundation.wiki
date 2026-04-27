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

