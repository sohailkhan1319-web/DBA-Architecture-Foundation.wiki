************************************************************BACKUP AND RESTORE/RECOVERY************************************************************

Backup is a copy of database files used for recovery during failure or data loss.

                                                                      ****BACKUP****

                             ****HOT BACKUP****                                                                  ****COLD BACKUP****                                                                           Taken while database is OPEN                                                     Taken while database is CLOSED
                       Also called ONLINE backup                                                        Also called OFFLINE backup
                       Requires ARCHIVELOG mode                                                         ARCHIVELOG mode not required
                       Users can access database during backup                                          Users cannot access database
                       No downtime                                                                      Downtime required
                       Recovery process is complex                                                      Recovery process is simple
                       Generates more redo logs                                                         Less redo generation
                       Mostly used in production                                                        Mostly used in test/dev environments
                       RMAN commonly used                                                               OS copy can be used easily
                       Backup is inconsistent                                                           Backup is consistent


                                                                      ****HOT BACKUP****

                       ****PHYSICAL HOT BACKUP****                                                           ****LOGICAL HOT BACKUP****

                         Taken while DB is OPEN                                                             Taken while DB is OPEN
                         Uses RMAN                                                                          Uses EXPDP 
                         Backs up physical files                                                            Backs up logical objects
                         Includes datafiles                                                                 Includes tables/schemas
                         Includes control files & redo logs                                                 Does not include redo/control files
                         Used for disaster recovery                                                         Used for migration/export
                         Requires ARCHIVELOG mode                                                           ARCHIVELOG not mandatory
                         Can restore full database                                                          Cannot restore crashed database
                         Faster recovery                                                                    Slower for large restore
                         Production standard backup                                                         Mainly for object-level backup


********************************************************************RESTORE & RECOVER********************************************************************

                      ****RESTORE****                                                                     ****RECOVER****
                     
                   Retrieves backup files                                                            Applies redo logs
                   Replaces damaged/missing files                                                    Makes database transaction consistent
                   Uses backup pieces                                                                Uses archive/redo logs
                   First step in recovery process                                                    Second step after restore
                   Physical file operation                                                           Logical redo application
                   Can restore datafiles/control files                                               Recovers committed transactions 
                   Does not make DB current                                                          Brings DB to latest state


                                                                ****RECOVERY (RMAN)****

Complete recovery restores the database to the latest committed transaction with no data loss, whereas incomplete recovery restores the database only up to a specific point in time or SCN.

                     ****COMPLETE RECOVERY****                                                       ****INCOMPLETE RECOVERY****

                     No data loss                                                                    Possible data loss
                     Recovers till latest transaction                                                Recovers till specific point
                     Needs all archive logs                                                          Missing logs acceptable
                     OPEN normally                                                                   OPEN RESETLOGS required
                     Full synchronization                                                            Partial recovery

                                          ****DIFFERENCE BETWEEN CONSISTENT BACKUP AND INCONSISTENT BACKUP****

                   ****CONSISTENT BACKUP****                                                              ****INCONSISTENT BACKUP****
  
                 Backup taken after proper DB shutdown                                               Backup taken while DB is running
                 Also called Cold Backup                                                             Also called Hot Backup
                 Database is in consistent state                                                     Database may be in inconsistent state
                 All datafiles synchronized                                                          Files may not be synchronized
                 No active transactions                                                              Active transactions may exist
                 No recovery required after restore                                                  Recovery required after restore
                 ARCHIVELOG mode not mandatory                                                       ARCHIVELOG mode required
                 Easier restore process                                                              Requires redo/archive logs
                 Example: Cold backup, EXPDP with CONSISTENT=Y                                       Example: RMAN hot backup


                                                              ****INCREMENTAL BACKUP****

                              Incremental backup stores only changed blocks instead of taking full database backup every time

``Reduces:``
             Backup size
             Backup time
             Storage usage
             Taken using RMAN

                                                         ****TYPES OF INCREMENTAL BACKUP****

Level 0 Backup
Level 1 Differential Backup
Level 1 Cumulative Backup

     ****LEVEL 0 BACKUP****                              ****LEVEL 1 DIFFERENTIAL BACKUP****                       ****LEVEL 1 CUMULATIVE BACKUP****

 Base backup for incremental strategy                    Backs up blocks changed since last -                   Backs up all changes since last Level 0
 Similar to full backup                                  Level 0 backup OR Level 1 backup                       Backup.
 Required before Level 1 backup                          EXAMPLE - Sunday(Level 0) -                            EXAMPLE - Sunday(Level 0) - 
                                                                   Monday (Level 1) -                                     Monday(Level 1 cumulative) -
                                                                   Tuesday (Level 1)                                      Tuesday(Level 1 cumulative) 
                                                         Tuesday backup contains:-                              Tuesday backup contains:
                                                         Changes since Monday only                              All changes since Sunday Level 0


                                              ******DIFFERENCE BETWEEN DIFFERENTIAL & CUMULATIVE****** 


                   ****DIFFERENTIAL****                                                                ****CUMULATIVE****

                 Changes since last Level 1/0                                                    Changes since last Level 0
                 Smaller backup                                                                  Larger backup
                 Slower recovery                                                                 Faster recovery
                 Less storage                                                                    More storage


                                                             ******RMAN RETENTION POLICY******

                       RMAN retention policy defines how long backups should be retained and which backups become obsolete. 

                                                                TYPES OF RETENTION POLICY

                   REDUNDANCY                                                                                           RECOVERY WINDOW

           Keeps a specified number of backups.                                                    Keeps backups needed to recover the database
           Older backups become obsolete automatically.                                            within a specified number of days.
           Simple to manage                                                                        Better recovery flexibility
           No guaranteed time-based recovery                                                       Uses more storage
           CONFIGURE RETENTION POLICY TO REDUNDANCY 2;                                             Older backups become obsolete. 
           EXAMPLE - Backup 1    Obsolete                                                       CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 7 DAYS;
                     Backup 2    KEEP                                                           EXAMPLE - If today = May 9
                     Backup 3    KEEP                                                                     Recovery window 7 days means:
                                                                                                          May 2 ←————→ May 9
                                                                                                          Recovery possible within this range.

                                                ******** OBSOLETE VS EXPIRED BACKUP IN RMAN********

                            OBSOLETE BACKUP                                                            EXPIRED BACKUP

               Backup no longer needed by retention policy                               Backup physically missing from disk/tape
               CHECK by RMAN retention policy                                            CHECK by CROSSCHECK command
               Backup file may still exist physically                                    Backup file does not exist physically
               Safe to delete                                                            Needs catalog synchronization
               Logical status                                                            Physical status
               Deleted using DELETE OBSOLETE                                             Deleted using DELETE EXPIRED
