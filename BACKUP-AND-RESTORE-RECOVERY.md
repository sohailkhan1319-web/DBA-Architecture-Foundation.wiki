************************************************************BACKUP AND RESTORE/RECOVERY************************************************************

Backup is a copy of database files used for recovery during failure or data loss.

                                                                      BACKUP

                             HOT BACKUP                                                                       COLD BACKUP                                                                           Taken while database is OPEN                                                     Taken while database is CLOSED
                       Also called ONLINE backup                                                        Also called OFFLINE backup
                       Requires ARCHIVELOG mode                                                         ARCHIVELOG mode not required
                       Users can access database during backup                                          Users cannot access database
                       No downtime                                                                      Downtime required
                       Recovery process is complex                                                      Recovery process is simple
                       Generates more redo logs                                                         Less redo generation
                       Mostly used in production                                                        Mostly used in test/dev environments
                       RMAN commonly used                                                               OS copy can be used easily
                       Backup is inconsistent                                                           Backup is consistent


                                                                      HOT BACKUP

                          PHYSICAL HOT BACKUP                                                                     LOGICAL HOT BACKUP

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
