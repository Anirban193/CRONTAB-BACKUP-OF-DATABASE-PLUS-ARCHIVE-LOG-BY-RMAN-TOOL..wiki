
_**HOW TO TAKE BACKUP BY RMAN TOOL IN CRONTAB OF DATABASE PLUS ARCHIVELOG:**_

_**TERMINAL 1**_

[oracle@localhost ~]$ ifconfig
enp0s3: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.31.36  netmask 255.255.255.0  broadcast 192.168.31.255
        inet6 2409:40e0:11bd:a768:ae23:410e:4b6e:f637  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::9b00:de3f:19d2:4d6b  prefixlen 64  scopeid 0x20<link>
        ether 08:00:27:65:98:75  txqueuelen 1000  (Ethernet)
        RX packets 290  bytes 238627 (233.0 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 196  bytes 19971 (19.5 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 16  bytes 1364 (1.3 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 16  bytes 1364 (1.3 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

virbr0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 192.168.122.1  netmask 255.255.255.0  broadcast 192.168.122.255
        ether 52:54:00:7e:0b:b3  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

[oracle@localhost ~]$ cat /etc/oratab
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
MYDB:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ ps -ef|grep pmon
oracle    8779  3487  0 20:57 pts/0    00:00:00 grep --color=auto pmon
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Wed Oct 22 20:58:20 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size		    8896880 bytes
Variable Size		  905969664 bytes
Database Buffers	  620756992 bytes
Redo Buffers		    7876608 bytes
Database mounted.
Database opened.
SQL> !rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Wed Oct 22 21:16:47 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=626023680)

RMAN> list backup;

using target database control file instead of recovery catalog

List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
1       158.33M    DISK        00:00:02     22-OCT-25      
        BP Key: 1   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T211524
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T211524_nhkz0nyh_.bkp

  List of Archived Logs in backup set 1
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2013577    11-OCT-25 2132174    11-OCT-25
  1    6       2132174    11-OCT-25 2238696    22-OCT-25
  1    7       2238696    22-OCT-25 2241163    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
2       Full    1.14G      DISK        00:00:44     22-OCT-25      
        BP Key: 2   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T211532
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T211532_nhkz0w8p_.bkp
  List of Datafiles in backup set 2
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2241184    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3       Full 2241184    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 2241184    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  7       Full 2241184    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
3       5.00K      DISK        00:00:00     22-OCT-25      
        BP Key: 3   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T211627
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T211627_nhkz2mrc_.bkp

  List of Archived Logs in backup set 3
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    8       2241163    22-OCT-25 2241211    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
4       Full    10.20M     DISK        00:00:01     22-OCT-25      
        BP Key: 4   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T211628
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215206188_nhkz2oc0_.bkp
  SPFILE Included: Modification time: 22-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2241224      Ckp time: 22-OCT-25

RMAN> delete backup;

allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=85 device type=DISK

List of Backup Pieces
BP Key  BS Key  Pc# Cp# Status      Device Type Piece Name
------- ------- --- --- ----------- ----------- ----------
1       1       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T211524_nhkz0nyh_.bkp
2       2       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T211532_nhkz0w8p_.bkp
3       3       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T211627_nhkz2mrc_.bkp
4       4       1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215206188_nhkz2oc0_.bkp

Do you really want to delete the above objects (enter YES or NO)? yes
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T211524_nhkz0nyh_.bkp RECID=1 STAMP=1215206124
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T211532_nhkz0w8p_.bkp RECID=2 STAMP=1215206132
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T211627_nhkz2mrc_.bkp RECID=3 STAMP=1215206187
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215206188_nhkz2oc0_.bkp RECID=4 STAMP=1215206189
Deleted 4 objects


RMAN> list backup;

specification does not match any backup in the repository

RMAN> list backup;

specification does not match any backup in the repository

RMAN> list backup;


List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
5       158.35M    DISK        00:00:02     22-OCT-25      
        BP Key: 5   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T212203
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T212203_nhkzf3pd_.bkp

  List of Archived Logs in backup set 5
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2013577    11-OCT-25 2132174    11-OCT-25
  1    6       2132174    11-OCT-25 2238696    22-OCT-25
  1    7       2238696    22-OCT-25 2241163    22-OCT-25
  1    8       2241163    22-OCT-25 2241211    22-OCT-25
  1    9       2241211    22-OCT-25 2241471    22-OCT-25

RMAN> list backup;


List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
5       158.35M    DISK        00:00:02     22-OCT-25      
        BP Key: 5   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T212203
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T212203_nhkzf3pd_.bkp

  List of Archived Logs in backup set 5
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2013577    11-OCT-25 2132174    11-OCT-25
  1    6       2132174    11-OCT-25 2238696    22-OCT-25
  1    7       2238696    22-OCT-25 2241163    22-OCT-25
  1    8       2241163    22-OCT-25 2241211    22-OCT-25
  1    9       2241211    22-OCT-25 2241471    22-OCT-25

RMAN> list backup;


List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
5       158.35M    DISK        00:00:02     22-OCT-25      
        BP Key: 5   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T212203
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T212203_nhkzf3pd_.bkp

  List of Archived Logs in backup set 5
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2013577    11-OCT-25 2132174    11-OCT-25
  1    6       2132174    11-OCT-25 2238696    22-OCT-25
  1    7       2238696    22-OCT-25 2241163    22-OCT-25
  1    8       2241163    22-OCT-25 2241211    22-OCT-25
  1    9       2241211    22-OCT-25 2241471    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
6       Full    1.14G      DISK        00:00:32     22-OCT-25      
        BP Key: 6   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T212210
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T212210_nhkzfby0_.bkp
  List of Datafiles in backup set 6
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2241491    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3       Full 2241491    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 2241491    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  7       Full 2241491    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
7       5.00K      DISK        00:00:00     22-OCT-25      
        BP Key: 7   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T212246
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T212246_nhkzgg3g_.bkp

  List of Archived Logs in backup set 7
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    10      2241471    22-OCT-25 2241532    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
8       Full    10.20M     DISK        00:00:00     22-OCT-25      
        BP Key: 8   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T212247
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215206567_nhkzghl0_.bkp
  SPFILE Included: Modification time: 22-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2241545      Ckp time: 22-OCT-25

RMAN> list backup;


List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
5       158.35M    DISK        00:00:02     22-OCT-25      
        BP Key: 5   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T212203
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T212203_nhkzf3pd_.bkp

  List of Archived Logs in backup set 5
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2013577    11-OCT-25 2132174    11-OCT-25
  1    6       2132174    11-OCT-25 2238696    22-OCT-25
  1    7       2238696    22-OCT-25 2241163    22-OCT-25
  1    8       2241163    22-OCT-25 2241211    22-OCT-25
  1    9       2241211    22-OCT-25 2241471    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
6       Full    1.14G      DISK        00:00:32     22-OCT-25      
        BP Key: 6   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T212210
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T212210_nhkzfby0_.bkp
  List of Datafiles in backup set 6
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2241491    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  3       Full 2241491    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 2241491    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  7       Full 2241491    22-OCT-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
7       5.00K      DISK        00:00:00     22-OCT-25      
        BP Key: 7   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T212246
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T212246_nhkzgg3g_.bkp

  List of Archived Logs in backup set 7
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    10      2241471    22-OCT-25 2241532    22-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
8       Full    10.20M     DISK        00:00:00     22-OCT-25      
        BP Key: 8   Status: AVAILABLE  Compressed: NO  Tag: TAG20251022T212247
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215206567_nhkzghl0_.bkp
  SPFILE Included: Modification time: 22-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2241545      Ckp time: 22-OCT-25


_**TERMINAL 2**_


[oracle@localhost ~]$ ll /
total 36
lrwxrwxrwx.   1 root   root         7 Oct 11 00:41 bin -> usr/bin
dr-xr-xr-x.   5 root   root      4096 Oct 14 14:40 boot
drwxr-xr-x.  20 root   root      3360 Oct 22 20:43 dev
drwxr-xr-x. 178 root   root     12288 Oct 22 20:44 etc
drwxr-xr-x.   4 root   root        41 Oct 11 01:12 home
lrwxrwxrwx.   1 root   root         7 Oct 11 00:41 lib -> usr/lib
lrwxrwxrwx.   1 root   root         9 Oct 11 00:41 lib64 -> usr/lib64
drwxr-xr-x.   3 root   root        25 Oct 11 01:05 media
drwxr-xr-x.   2 root   root         6 Apr 11  2018 mnt
drwxr-xr-x.   5 root   root        65 Oct 11 01:37 opt
dr-xr-xr-x. 350 root   root         0 Oct 22 20:43 proc
dr-xr-x---.  17 root   root      4096 Oct 15 10:59 root
drwxr-xr-x.  57 root   root      1660 Oct 22 20:46 run
lrwxrwxrwx.   1 root   root         8 Oct 11 00:41 sbin -> usr/sbin
drwxr-xr-x.   2 root   root         6 Apr 11  2018 srv
dr-xr-xr-x.  13 root   root         0 Oct 22 20:43 sys
drwxrwxrwt.  19 root   root      4096 Oct 22 20:57 tmp
drwxr-xr-x.   3 oracle oinstall    17 Oct 11 01:14 u01
drwxr-xr-x.   2 root   root         6 Oct 15 10:33 u02
drwxr-xr-x.  13 root   root      4096 Oct 11 00:41 usr
drwxr-xr-x.  24 root   root      4096 Oct 11 01:01 var
[oracle@localhost ~]$ cd /u02
[oracle@localhost u02]$ ll
total 0
[oracle@localhost u02]$ vi rman.sh
[oracle@localhost u02]$ ll
total 0
[oracle@localhost u02]$ su root
Password: 
[root@localhost u02]# vi rman.sh
[root@localhost u02]# ll
total 0
[root@localhost u02]# vi rman.sh
[root@localhost u02]# ll
total 4
-rw-r--r--. 1 root root 185 Oct 22 21:11 rman.sh
[root@localhost u02]# chown -R oracle:oinstall /u02
[root@localhost u02]# chmod -R 775 /u02
[root@localhost u02]# ll
total 4
-rwxrwxr-x. 1 oracle oinstall 185 Oct 22 21:11 rman.sh
[root@localhost u02]# cd ..
[root@localhost /]# ll /
total 36
lrwxrwxrwx.   1 root   root         7 Oct 11 00:41 bin -> usr/bin
dr-xr-xr-x.   5 root   root      4096 Oct 14 14:40 boot
drwxr-xr-x.  20 root   root      3360 Oct 22 20:43 dev
drwxr-xr-x. 178 root   root     12288 Oct 22 20:44 etc
drwxr-xr-x.   4 root   root        41 Oct 11 01:12 home
lrwxrwxrwx.   1 root   root         7 Oct 11 00:41 lib -> usr/lib
lrwxrwxrwx.   1 root   root         9 Oct 11 00:41 lib64 -> usr/lib64
drwxr-xr-x.   3 root   root        25 Oct 11 01:05 media
drwxr-xr-x.   2 root   root         6 Apr 11  2018 mnt
drwxr-xr-x.   5 root   root        65 Oct 11 01:37 opt
dr-xr-xr-x. 351 root   root         0 Oct 22 20:43 proc
dr-xr-x---.  17 root   root      4096 Oct 22 21:05 root
drwxr-xr-x.  57 root   root      1660 Oct 22 20:46 run
lrwxrwxrwx.   1 root   root         8 Oct 11 00:41 sbin -> usr/sbin
drwxr-xr-x.   2 root   root         6 Apr 11  2018 srv
dr-xr-xr-x.  13 root   root         0 Oct 22 20:43 sys
drwxrwxrwt.  19 root   root      4096 Oct 22 21:05 tmp
drwxr-xr-x.   3 oracle oinstall    17 Oct 11 01:14 u01
drwxrwxr-x.   2 oracle oinstall    21 Oct 22 21:11 u02
drwxr-xr-x.  13 root   root      4096 Oct 11 00:41 usr
drwxr-xr-x.  24 root   root      4096 Oct 11 01:01 var
[root@localhost /]# rman target /
bash: rman: command not found...
Similar command is: 'man'
[root@localhost /]# . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[root@localhost /]# rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Wed Oct 22 21:13:23 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-00554: initialization of internal recovery manager package failed
RMAN-04005: error from target database: 
ORA-01017: invalid username/password; logon denied
[root@localhost /]# su oracle
[oracle@localhost /]$ . oraenv
ORACLE_SID = [prod] ? 
The Oracle base remains unchanged with value /u01/app/oracle
[oracle@localhost /]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Wed Oct 22 21:14:04 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=626023680)

RMAN> list backup;

using target database control file instead of recovery catalog
specification does not match any backup in the repository

RMAN> exit


Recovery Manager complete.
[oracle@localhost /]$ ./rman.sh
bash: ./rman.sh: No such file or directory
[oracle@localhost /]$ cd /u02
[oracle@localhost u02]$ ./rman.sh

Recovery Manager: Release 19.0.0.0.0 - Production on Wed Oct 22 21:15:22 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=626023680)

RMAN> 2> 3> 4> 

Starting backup at 22-OCT-25
current log archived
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=77 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1214187155
input archived log thread=1 sequence=6 RECID=2 STAMP=1215205121
input archived log thread=1 sequence=7 RECID=3 STAMP=1215206124
channel ORA_DISK_1: starting piece 1 at 22-OCT-25
channel ORA_DISK_1: finished piece 1 at 22-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T211524_nhkz0nyh_.bkp tag=TAG20251022T211524 comment=NONE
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
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_nnndf_TAG20251022T211532_nhkz0w8p_.bkp tag=TAG20251022T211532 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:55
Finished backup at 22-OCT-25

Starting backup at 22-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=8 RECID=4 STAMP=1215206187
channel ORA_DISK_1: starting piece 1 at 22-OCT-25
channel ORA_DISK_1: finished piece 1 at 22-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_22/o1_mf_annnn_TAG20251022T211627_nhkz2mrc_.bkp tag=TAG20251022T211627 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 22-OCT-25

Starting Control File and SPFILE Autobackup at 22-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_22/o1_mf_s_1215206188_nhkz2oc0_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 22-OCT-25

RMAN> 

Recovery Manager complete.
[oracle@localhost u02]$ crontab -e
no crontab for oracle - using an empty one
crontab: no changes made to crontab
[oracle@localhost u02]$ crontab -l
no crontab for oracle
[oracle@localhost u02]$ crontab -e
no crontab for oracle - using an empty one
crontab: installing new crontab
[oracle@localhost u02]$ crontab -l
22 21 * * * /u02/rman.sh > /u02/output.log
[oracle@localhost u02]$ 




