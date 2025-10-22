
_**TERMINAL 1**_

[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cd /u02
[oracle@localhost u02]$ ll]
\bash: ll]: command not found...
[oracle@localhost u02]$ ll
total 0
[oracle@localhost u02]$ vi rman.sh
[oracle@localhost u02]$ cat rman.sh
export  ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_SID=prod
export PATH=$PATH:$ORACLE_HOME/bin
rman target / << EOF
run
{
backup database plus archivelog;
}
EOF

[oracle@localhost u02]$ chmod -R 775 /u02
[oracle@localhost u02]$ chown -R oracle:oinstall /u02
[oracle@localhost u02]$ ./rman.sh

Recovery Manager: Release 19.0.0.0.0 - Production on Wed Oct 22 23:44:00 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=626023680)

RMAN> 2> 3> 4> 

Starting backup at 22-OCT-25
current log archived
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=82 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1214187155
input archived log thread=1 sequence=6 RECID=2 STAMP=1215205121
input archived log thread=1 sequence=7 RECID=3 STAMP=1215206124
input archived log thread=1 sequence=8 RECID=4 STAMP=1215206187
input archived log thread=1 sequence=9 RECID=5 STAMP=1215206523
input archived log thread=1 sequence=10 RECID=6 STAMP=1215206566
input archived log thread=1 sequence=11 RECID=7 STAMP=1215212926
input archived log thread=1 sequence=12 RECID=8 STAMP=1215212945
input archived log thread=1 sequence=13 RECID=9 STAMP=1215213021
input archived log thread=1 sequence=14 RECID=10 STAMP=1215215044
channel ORA_DISK_1: starting piece 1 at 22-OCT-25
channel ORA_DISK_1: finished piece 1 at 22-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T234405_nhl7qfgl_.bkp tag=TAG20251022T234405 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:07
Finished backup at 22-OCT-25

Starting backup at 22-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 22-OCT-25
channel ORA_DISK_1: finished piece 1 at 22-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T234412_nhl7qnx9_.bkp tag=TAG20251022T234412 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:45
Finished backup at 22-OCT-25

Starting backup at 22-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=15 RECID=11 STAMP=1215215098
channel ORA_DISK_1: starting piece 1 at 22-OCT-25
channel ORA_DISK_1: finished piece 1 at 22-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T234458_nhl7s2fy_.bkp tag=TAG20251022T234458 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 22-OCT-25

Starting Control File and SPFILE Autobackup at 22-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215215099_nhl7s3x9_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 22-OCT-25

RMAN> 

Recovery Manager complete.
[oracle@localhost u02]$ rman target /
bash: rman: command not found...
Similar command is: 'man'
[oracle@localhost u02]$ crontab -l
no crontab for oracle
[oracle@localhost u02]$ crontab -e
no crontab for oracle - using an empty one
crontab: no changes made to crontab
[oracle@localhost u02]$ date
Wed Oct 22 23:49:18 IST 2025
[oracle@localhost u02]$ crontab -e
no crontab for oracle - using an empty one
crontab: no changes made to crontab
[oracle@localhost u02]$ date
Wed Oct 22 23:49:49 IST 2025
[oracle@localhost u02]$ crontab -e
no crontab for oracle - using an empty one
crontab: installing new crontab
[oracle@localhost u02]$ date
Wed Oct 22 23:52:58 IST 2025
[oracle@localhost u02]$ crontab -e
crontab: installing new crontab
[oracle@localhost u02]$ date
Wed Oct 22 23:53:36 IST 2025
[oracle@localhost u02]$ date
Wed Oct 22 23:54:16 IST 2025
[oracle@localhost u02]$ 


_**TERMINAL 2 **_


[oracle@localhost u02]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost u02]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Wed Oct 22 23:42:39 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Wed Oct 22 23:43:16 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=626023680)

RMAN> list backup;

using target database control file instead of recovery catalog
specification does not match any backup in the repository

RMAN> list backup;

specification does not match any backup in the repository

RMAN> list backup;


List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
13      269.42M    DISK        00:00:02     22-OCT-25      
        BP Key: 13   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T234405
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T234405_nhl7qfgl_.bkp

  List of Archived Logs in backup set 13
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2013577    11-OCT-25 2132174    11-OCT-25
  1    6       2132174    11-OCT-25 2238696    22-OCT-25
  1    7       2238696    22-OCT-25 2241163    22-OCT-25
  1    8       2241163    22-OCT-25 2241211    22-OCT-25
  1    9       2241211    22-OCT-25 2241471    22-OCT-25
  1    10      2241471    22-OCT-25 2241532    22-OCT-25
  1    11      2241532    22-OCT-25 2342287    22-OCT-25
  1    12      2342287    22-OCT-25 2343289    22-OCT-25
  1    13      2343289    22-OCT-25 2348734    22-OCT-25
  1    14      2348734    22-OCT-25 2387279    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
14      Full    1.16G      DISK        00:00:35     22-OCT-25      
        BP Key: 14   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T234412
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T234412_nhl7qnx9_.bkp
  List of Datafiles in backup set 14
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2387301    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3       Full 2387301    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 2387301    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  7       Full 2387301    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
15      23.50K     DISK        00:00:00     22-OCT-25      
        BP Key: 15   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T234458
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T234458_nhl7s2fy_.bkp

  List of Archived Logs in backup set 15
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    15      2387279    22-OCT-25 2387346    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
16      Full    10.20M     DISK        00:00:00     22-OCT-25      
        BP Key: 16   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T234459
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215215099_nhl7s3x9_.bkp
  SPFILE Included: Modification time: 22-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2387359      Ckp time: 22-OCT-25

RMAN> delete backup;

allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=60 device type=DISK

List of Backup Pieces
BP Key  BS Key  Pc# Cp# Status      Device Type Piece Name
------- ------- --- --- ----------- ----------- ----------
13      13      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T234405_nhl7qfgl_.bkp
14      14      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T234412_nhl7qnx9_.bkp
15      15      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T234458_nhl7s2fy_.bkp
16      16      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215215099_nhl7s3x9_.bkp

Do you really want to delete the above objects (enter YES or NO)? yes
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T234405_nhl7qfgl_.bkp RECID=13 STAMP=1215215045
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T234412_nhl7qnx9_.bkp RECID=14 STAMP=1215215052
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T234458_nhl7s2fy_.bkp RECID=15 STAMP=1215215098
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215215099_nhl7s3x9_.bkp RECID=16 STAMP=1215215099
Deleted 4 objects


RMAN> list backup;


List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
17      269.47M    DISK        00:00:03     22-OCT-25      
        BP Key: 17   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T235402
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T235402_nhl8b31y_.bkp

  List of Archived Logs in backup set 17
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2013577    11-OCT-25 2132174    11-OCT-25
  1    6       2132174    11-OCT-25 2238696    22-OCT-25
  1    7       2238696    22-OCT-25 2241163    22-OCT-25
  1    8       2241163    22-OCT-25 2241211    22-OCT-25
  1    9       2241211    22-OCT-25 2241471    22-OCT-25
  1    10      2241471    22-OCT-25 2241532    22-OCT-25
  1    11      2241532    22-OCT-25 2342287    22-OCT-25
  1    12      2342287    22-OCT-25 2343289    22-OCT-25
  1    13      2343289    22-OCT-25 2348734    22-OCT-25
  1    14      2348734    22-OCT-25 2387279    22-OCT-25
  1    15      2387279    22-OCT-25 2387346    22-OCT-25
  1    16      2387346    22-OCT-25 2387665    22-OCT-25

RMAN> list backup;


List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
17      269.47M    DISK        00:00:03     22-OCT-25      
        BP Key: 17   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T235402
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T235402_nhl8b31y_.bkp

  List of Archived Logs in backup set 17
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2013577    11-OCT-25 2132174    11-OCT-25
  1    6       2132174    11-OCT-25 2238696    22-OCT-25
  1    7       2238696    22-OCT-25 2241163    22-OCT-25
  1    8       2241163    22-OCT-25 2241211    22-OCT-25
  1    9       2241211    22-OCT-25 2241471    22-OCT-25
  1    10      2241471    22-OCT-25 2241532    22-OCT-25
  1    11      2241532    22-OCT-25 2342287    22-OCT-25
  1    12      2342287    22-OCT-25 2343289    22-OCT-25
  1    13      2343289    22-OCT-25 2348734    22-OCT-25
  1    14      2348734    22-OCT-25 2387279    22-OCT-25
  1    15      2387279    22-OCT-25 2387346    22-OCT-25
  1    16      2387346    22-OCT-25 2387665    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
18      Full    1.16G      DISK        00:00:33     22-OCT-25      
        BP Key: 18   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T235410
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T235410_nhl8bb7m_.bkp
  List of Datafiles in backup set 18
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  7       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

RMAN> list backup;


List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
17      269.47M    DISK        00:00:03     22-OCT-25      
        BP Key: 17   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T235402
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T235402_nhl8b31y_.bkp

  List of Archived Logs in backup set 17
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2013577    11-OCT-25 2132174    11-OCT-25
  1    6       2132174    11-OCT-25 2238696    22-OCT-25
  1    7       2238696    22-OCT-25 2241163    22-OCT-25
  1    8       2241163    22-OCT-25 2241211    22-OCT-25
  1    9       2241211    22-OCT-25 2241471    22-OCT-25
  1    10      2241471    22-OCT-25 2241532    22-OCT-25
  1    11      2241532    22-OCT-25 2342287    22-OCT-25
  1    12      2342287    22-OCT-25 2343289    22-OCT-25
  1    13      2343289    22-OCT-25 2348734    22-OCT-25
  1    14      2348734    22-OCT-25 2387279    22-OCT-25
  1    15      2387279    22-OCT-25 2387346    22-OCT-25
  1    16      2387346    22-OCT-25 2387665    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
18      Full    1.16G      DISK        00:00:33     22-OCT-25      
        BP Key: 18   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T235410
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T235410_nhl8bb7m_.bkp
  List of Datafiles in backup set 18
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  7       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
19      4.00K      DISK        00:00:00     22-OCT-25      
        BP Key: 19   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T235445
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T235445_nhl8cflo_.bkp

  List of Archived Logs in backup set 19
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    17      2387665    22-OCT-25 2387713    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
20      Full    10.20M     DISK        00:00:01     22-OCT-25      
        BP Key: 20   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T235446
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215215686_nhl8ch5s_.bkp
  SPFILE Included: Modification time: 22-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2387736      Ckp time: 22-OCT-25

RMAN> list backup;


List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
17      269.47M    DISK        00:00:03     22-OCT-25      
        BP Key: 17   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T235402
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T235402_nhl8b31y_.bkp

  List of Archived Logs in backup set 17
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2013577    11-OCT-25 2132174    11-OCT-25
  1    6       2132174    11-OCT-25 2238696    22-OCT-25
  1    7       2238696    22-OCT-25 2241163    22-OCT-25
  1    8       2241163    22-OCT-25 2241211    22-OCT-25
  1    9       2241211    22-OCT-25 2241471    22-OCT-25
  1    10      2241471    22-OCT-25 2241532    22-OCT-25
  1    11      2241532    22-OCT-25 2342287    22-OCT-25
  1    12      2342287    22-OCT-25 2343289    22-OCT-25
  1    13      2343289    22-OCT-25 2348734    22-OCT-25
  1    14      2348734    22-OCT-25 2387279    22-OCT-25
  1    15      2387279    22-OCT-25 2387346    22-OCT-25
  1    16      2387346    22-OCT-25 2387665    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
18      Full    1.16G      DISK        00:00:33     22-OCT-25      
        BP Key: 18   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T235410
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T235410_nhl8bb7m_.bkp
  List of Datafiles in backup set 18
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  7       Full 2387686    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
19      4.00K      DISK        00:00:00     22-OCT-25      
        BP Key: 19   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T235445
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T235445_nhl8cflo_.bkp

  List of Archived Logs in backup set 19
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    17      2387665    22-OCT-25 2387713    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
20      Full    10.20M     DISK        00:00:01     22-OCT-25      
        BP Key: 20   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T235446
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215215686_nhl8ch5s_.bkp
  SPFILE Included: Modification time: 22-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2387736      Ckp time: 22-OCT-25

_**TERMINAL 3**_

[oracle@localhost u02]$ pwd
/u02
[oracle@localhost u02]$ ll
total 4
-rwxrwxr-x. 1 oracle oinstall 185 Oct 22 23:41 rman.sh
[oracle@localhost u02]$ ll
total 8
-rw-r--r--. 1 oracle oinstall 2211 Oct 22 23:54 output.log
-rwxrwxr-x. 1 oracle oinstall  185 Oct 22 23:41 rman.sh
[oracle@localhost u02]$ tail -f output.log
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 22-OCT-25

Starting Control File and SPFILE Autobackup at 22-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215215686_nhl8ch5s_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 22-OCT-25

RMAN> 

Recovery Manager complete.



