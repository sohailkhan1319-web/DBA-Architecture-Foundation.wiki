******************************************************************CRONTAB**********************************************************************************

Crontab is a Linux utility used to schedule jobs to run automatically at specific times.
It commonly used for tasks like backups and monitoring.

* * * * * command
| | | | |
| | | | └── Day of Week (0–7)
| | | └──── Month (1–12)
| | └────── Day of Month (1–31)
| └──────── Hour (0–23)
└────────── Minute (0–59)

                                                      HOW TO MANAGE CRONTAB VIA COMMANDS

crontab -e → edit
crontab -l → list
crontab -r → remove


************************************************************************PRACTICAL************************************************************************

[oracle@localhost /]$ su root
Password: 
[root@localhost /]# 
[root@localhost /]# 
[root@localhost /]# mkdir -p /u02
[root@localhost /]# chown -R oracle:oinstall /u02
[root@localhost /]# chmod -R 775 /u02
[root@localhost /]# su oracle
[oracle@localhost /]$ cd /u02

                                           CREATE A FILE FOR THE JOB IN THE REQUIRED FORMAT BASED ON THE TASK YOU WANT TO RUN (.SH)

[oracle@localhost u02]$ vi rman_full.sh

export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_SID=prod
export PATH=$PATH:$ORACLE_HOME/bin
rman target / << EOF
run
{
backup database plus archivelog;
}
EOF

                                                                    SAVE THE FILE (:WQ!)

NOW CHANGE MODE OF THE FILE - 

                             [oracle@localhost u02]$  -rw-r--r--. 1 oracle oinstall 217 Apr 25 01:25 rman_full.sh
                             [oracle@localhost u02]$ chmod -R 775 /u02/rman_full.sh
                             [oracle@localhost u02]$ ll
                                                     total 4
                                                     -rwxrwxr-x. 1 oracle oinstall 217 Apr 25 01:25 rman_full.sh

                                                        NOW CHECK THE FILE WHETHER IT IS WORKING OR NOT

[oracle@localhost u02]$ ./rman_full.sh

                                      NOW CREATE CRONTAB IN A REQUIRED FORMAT (ALSO MENTION THE NAME OF FILE WHERE YOU WANT LOGS)

[oracle@localhost ~]$ crontab -e

50 1 * * * /u02/rman_full.sh > /u02/rman_backup.log

                                                   CHECK WHETHER THE CRONTAB HAS BEEN SUCCESSFULLY CREATED OR NOT

[oracle@localhost ~]$ crontab -l
50 1 * * * /u02/rman_full.sh > /u02/rman_backup.log

                                     AFTER THE SCHEDULED TIME, CHECK THE COMPLETED LOG FILE AND PHYSICAL FILE OF THE JOB

[oracle@localhost /]$ cd /u02
[oracle@localhost u02]$ ll
total 8
-rw-r--r--. 1 oracle oinstall 435 Apr 25 01:50 rman_backup.log
-rwxrwxr-x. 1 oracle oinstall 185 Apr 25 01:29 rman_full.sh
[oracle@localhost autobackup]$ cd /u01/app/oracle/fast_recovery_area/PROD/autobackup
[oracle@localhost autobackup]$ ll
total 0
drwxr-x---. 2 oracle oinstall 46 Apr 25 01:51 2026_04_25
[oracle@localhost autobackup]$ cd 2026_04_25
[oracle@localhost 2026_04_25]$ ll
total 10208
-rw-r-----. 1 oracle oinstall 10452992 Apr 25 01:51 o1_mf_n_1231465886_nyqn68p0_.bkp
