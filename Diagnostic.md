[ausearch]: #ausearch '```&#10;$ ausearch&#10;```&#10;Display audit logs'
[bpftrace]: #bpftrace '```&#10;$ bpftrace&#10;```&#10;New open-source tracer for analyzing production performance problems and troubleshooting software&#10;"An introduction to `bpftrace` for Linux". _opensource.com_'
[date]: #date '```&#10;$ date&#10;```&#10;Print the current date and time, specifying a format.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 51'
[df]: #df '```&#10;$ df&#10;```&#10;Display usage of partitions and logical devices&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 49'
[du]: #du '```&#10;$ du $DIRS&#10;```&#10;Display disk utilization information for `$DIRS`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 153'
[free]: #free '```&#10;$ free&#10;```&#10;Display amount of free and used memory&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 114'
[glances]: #glances '```&#10;$ glances&#10;```&#10;Cross-platform monitoring tool, written in Python&#10;Olushile, Paul. _Linux 5 Performance Monitoring and Tuning_.'
[hwclock]: #hwclock '```&#10;$ hwclock&#10;```&#10;Access the BIOS clock&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 340'
[loadaverage]: #loadaverage '```&#10;$ loadaverage&#10;```&#10;Display system load average (cf. `uptime`)&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 291'
[logger]: #logger '```&#10;$ logger&#10;```&#10;Create a one-time file entry specified by the user&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 342'
[logrotate]: #logrotate '```&#10;$ logrotate&#10;```&#10;Rename ("rotate") log files on a cyclic basis using /etc/logrotate.conf to determine behavior&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 445'
[lsb_release]: #lsb_release '```&#10;$ lsb_release&#10;```&#10;&#10;Print distribution-specific information'
[man]: #man '```&#10;$ man&#10;```&#10;Format and display system manual pages&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 75'
[mpstat]: #mpstat '```&#10;$ mpstat&#10;```&#10;utility for monitoring CPU performance&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 635-637'
[nproc]: #nproc '```&#10;$ nproc&#10;```&#10;Display number of CPU processors or cores&#10;Olushile, Paul. _Linux 5 Performance Monitoring and Tuning_.'
[ntpdate]: #ntpdate '```&#10;$ ntpdate&#10;```&#10;Set the time of the local system to match a remote NTP host&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 336'
[printenv]: #printenv '```&#10;$ printenv&#10;```&#10;Display environment variables&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 331'
[rsyslogd]: #rsyslogd '```&#10;$ rsyslogd&#10;```&#10;Responsible for logging of application and system events&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 249'
[sar]: #sar '```&#10;$ sar&#10;```&#10;Displays the same information as `iostat`, but displayed as it occurs over time (typically at 10-minute intervals)&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 291'
[sysbench]: #sysbench '```&#10;$ sysbench&#10;```&#10;Multi-threaded benchmark tool for database systems'
[syslogd]: #syslogd '```&#10;$ syslogd&#10;```&#10;Responsible for logging of application and system events&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 249'
[time]: #time '```&#10;$ time&#10;```&#10;Determine how long it takes to run a command&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 302'
[timedatectl]: #timedatectl '```&#10;$ timedatectl&#10;```&#10;Display system clock&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 71'
[tty]: #tty '```&#10;$ tty&#10;```&#10;Determine terminal device file for current session&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 121'
[uname]: #uname '```&#10;$ uname&#10;```&#10;Print the current Unix system name&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 221'
[uptime]: #uptime '```&#10;$ uptime&#10;```&#10;Display current time, how long the system has been running, how many users are currently logged on, and the system load averages for the past 1, 5, and 15 minutes&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 114'
[vmstat]: #vmstat '```&#10;$ vmstat&#10;```&#10;provides more detail than `free`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 293'

#### `ausearch`
Display audit logs from {startdate} to {enddate}
```sh
ausearch --start startdate--end enddate
```
Search audit logs for today for logins of UID 500
```sh
ausearch --start today --loginuid500
```

#### `date`
[date -&#100;]:                 #date                          '```&#10;$ date -d $DATE&#10;$ date --date $DATE&#10;```&#10;Display `$DATE`, which should be quoted&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 53'
[date -&#102;]:                 #date                          '```&#10;$ date -f $DATEFILE&#10;$ date --file $DATEFILE&#10;```&#10;Like `-d`, but printed once for each line of `$DATEFILE`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 53'
[date -&#73;]:                  #date                          '```&#10;$ date -I&#10;$ date --iso-8601&#10;```&#10;Display in ISO-8601 format&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 53'
[date -&#114;]:                 #date                          '```&#10;$ date -r $FILE&#10;$ date --reference $FILE&#10;```&#10;Display the time `$FILE` was last modified.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 53'
[date -&#82;]:                  #date                          '```&#10;$ date -R&#10;$ date --rfc-822&#10;```&#10;Display the date in RFC 822 format&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 53'
[date -&#115;]:                 #date                          '```&#10;$ date -s $DATE&#10;$ date --set $DATE&#10;```&#10;Set date to `$DATE`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 53'
[date -&#117;]:                 #date                          '```&#10;$ date -u&#10;$ date --utc&#10;```&#10;Print or set UTC time'


[date +%&#97;]:                 #date                          '```&#10;$ date +%a&#10;```&#10;Abbreviated weekday&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#65;]:                 #date                          '```&#10;$ date +%A&#10;```&#10;Full weekday&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#98;]:                 #date                          '```&#10;$ date +%b&#10;```&#10;Abbreviated month name&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#66;]:                 #date                          '```&#10;$ date +%B&#10;```&#10;Full month name&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#99;]:                 #date                          '```&#10;$ date +%c&#10;```&#10;Country-specific date and time format (default is `%a %b %e %T %Z %Y`)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#68;]:                 #date                          '```&#10;$ date +%D&#10;```&#10;Date in `%m/%d/%y` format&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#100;]:                #date                          '```&#10;$ date +%d&#10;```&#10;Day of month (01-31)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 51'
[date +%&#101;]:                #date                          '```&#10;$ date +%e&#10;```&#10;Day of month (1-31); pad single digits with a space.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#70;]:                 #date                          '```&#10;$ date +%F&#10;```&#10;ISO 8601 date format (`%Y-%m-%d`)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#103;]:                #date                          '```&#10;$ date +%g&#10;```&#10;Week-based year within century (00-99)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#71;]:                 #date                          '```&#10;$ date +%G&#10;```&#10;Week-based year, including the century (0000-9999)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#72;]:                 #date                          '```&#10;$ date +%H&#10;```&#10;Hour in 24-hour format (00-23)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#104;]:                #date                          '```&#10;$ date +%h&#10;```&#10;Same as `%b`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#73;]:                 #date                          '```&#10;$ date +%I&#10;```&#10;Hour in 12-hour format (01-12)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#106;]:                #date                          '```&#10;$ date +%j&#10;```&#10;Julian day of year (001-366)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#107;]:                #date                          '```&#10;$ date +%k&#10;```&#10;Hour in 24-hour format (0-23); single digits are preceded by a space&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#108;]:                #date                          '```&#10;$ date +%l&#10;```&#10;Hour in 12-hour format (1-12); single digits are preceded by a space&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#77;]:                 #date                          '```&#10;$ date +%M&#10;```&#10;Minute (00-59)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#109;]:                #date                          '```&#10;$ date +%m&#10;```&#10;Month of year (01-12)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 51'
[date +%&#110;]:                #date                          '```&#10;$ date +%n&#10;```&#10;insert a newline&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 51'
[date +%&#78;]:                 #date                          '```&#10;$ date +%N&#10;```&#10;Number of nanoseconds within the current second&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#112;]:                #date                          '```&#10;$ date +%p&#10;```&#10;String to indicate AM or PM&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#82;]:                 #date                          '```&#10;$ date +%R&#10;```&#10;Time in `%H:%M` format&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#114;]:                #date                          '```&#10;$ date +%r&#10;```&#10;Time in `%I:%M:%SS %p` format&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#115;]:                #date                          '```&#10;$ date +%s&#10;```&#10;Date and seconds since the Epoch&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#83;]:                 #date                          '```&#10;$ date +%S&#10;```&#10;Second (00-61); 61 permits leap seconds and double leap seconds.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#116;]:                #date                          '```&#10;$ date +%t&#10;```&#10;insert a tab&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 51'
[date +%&#84;]:                 #date                          '```&#10;$ date +%T&#10;```&#10;Time in `%H:%M:%S` format&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#85;]:                 #date                          '```&#10;$ date +%U&#10;```&#10;Week number in year (00-53); start week on Sunday&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#117;]:                #date                          '```&#10;$ date +%u&#10;```&#10;Weekday as a decimal number (1-7, Sunday = 1)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#86;]:                 #date                          '```&#10;$ date +%V&#10;```&#10;ISO-8601 week number (01-53)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#119;]:                #date                          '```&#10;$ date +%w&#10;```&#10;Day of week (Sunday = 0)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#87;]:                 #date                          '```&#10;$ date +%W&#10;```&#10;Week number in year (00-53); start week on Sunday&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#120;]:                #date                          '```&#10;$ date +%x&#10;```&#10;Country-specific date format&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#88;]:                 #date                          '```&#10;$ date +%X&#10;```&#10;Country-specific time format&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#89;]:                 #date                          '```&#10;$ date +%Y&#10;```&#10;Four-digit year (e.g. 1996)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#121;]:                #date                          '```&#10;$ date +%y&#10;```&#10;Last two digits of year (00-99)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'
[date +%&#90;]:                 #date                          '```&#10;$ date +%Z&#10;```&#10;Time-zone name&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 52'

<code>&nbsp;</code>   <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`d`][date -&#100;] <code>&nbsp;</code> [`f`][date -&#102;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`r`][date -&#114;] [`s`][date -&#115;] <code>&nbsp;</code> [`u`][date -&#117;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`I`][date -&#73;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`R`][date -&#82;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

Metacharacters

<code>&nbsp;</code>   [`a`][date +%&#97;] [`b`][date +%&#98;] [`c`][date +%&#99;] [`d`][date +%&#100;] [`e`][date +%&#101;] <code>&nbsp;</code> [`g`][date +%&#103;] [`h`][date +%&#104;] <code>&nbsp;</code> [`j`][date +%&#106;] [`k`][date +%&#107;] [`l`][date +%&#108;] [`m`][date +%&#109;] [`n`][date +%&#110;] <code>&nbsp;</code> [`p`][date +%&#112;] <code>&nbsp;</code> [`r`][date +%&#114;] [`s`][date +%&#115;] [`t`][date +%&#116;] [`u`][date +%&#117;] <code>&nbsp;</code> [`w`][date +%&#119;] [`x`][date +%&#120;] [`y`][date +%&#121;] <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;[`A`][date +%&#65;] [`B`][date +%&#66;] <code>&nbsp;</code> [`D`][date +%&#68;] <code>&nbsp;</code> [`F`][date +%&#70;] [`G`][date +%&#71;] [`H`][date +%&#72;] [`I`][date +%&#73;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`M`][date +%&#77;] [`N`][date +%&#78;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`R`][date +%&#82;] [`S`][date +%&#83;] [`T`][date +%&#84;] [`U`][date +%&#85;] [`V`][date +%&#86;] [`W`][date +%&#87;] [`X`][date +%&#88;] [`Y`][date +%&#89;] [`Z`][date +%&#90;] 


Set only the year using `"next year"` or `"last year"`
```sh
date -s "next year"
date -s "last year"
```
Set only the day
```sh
date -s "next day"
date -s "monday"
```
Display the date fifty days into the future [devconnected.com][https://devconnected.com/user-administration-complete-guide-on-linux/#Setting_an_account_expiration_date_easily]
```sh
date -d '+50days' +%F
```

#### `df`
<!-- `df` options -->
[df -&#97;]:                    #df                            '```&#10;$ df -&#97;&#10;$ df --all&#10;```&#10;Provide information about all filesystems, even ones marked in /etc/mnttab to be ignored&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 57'
[df -&#66;]:                    #df                            '```&#10;$ df -&#66; $N&#10;$ df --block-size $N&#10;```&#10;Show space as `$N`-byte blocks. Historically, the default has been 512 B, but Linux uses 1,024 B.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 58'
[df -&#104;]:                   #df                            '```&#10;$ df -&#104;&#10;$ df --human-readable&#10;```&#10;Human-readable output&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 57'
[df -&#72;]:                    #df                            '```&#10;$ df -&#72;&#10;$ df --si&#10;```&#10;Like `-h`, but use base 10 for sizes, not base 2.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 57'
[df -&#105;]:                   #df                            '```&#10;$ df -&#105;&#10;$ df --inodes&#10;```&#10;Show number of used and available inodes in a format similar to `df -k`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 57'
[df -&#107;]:                   #df                            '```&#10;$ df -&#107;&#10;$ df --kilobytes&#10;```&#10;Print allocation in kilobytes&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 57'
[df -&#108;]:                   #df                            '```&#10;$ df -&#108;&#10;$ df --local&#10;```&#10;Report only on local filesystems&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 57'
[df -&#109;]:                   #df                            '```&#10;$ df -&#109;&#10;$ df --megabytes&#10;```&#10;Use 1,048,576-byte (1-MB) blocks instead of the default.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 57'
[df -&#111;]:                   #df                            '```&#10;$ df -&#111; $OPTIONS&#10;```&#10;Supply a comma-delimited list of suboptions.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 57'
[df -&#80;]:                    #df                            '```&#10;$ df -&#80;&#10;$ df --portability&#10;```&#10;POSIX-conformant output but using 1024-byte blocks. (Set `POSIXLY_CORRECT` environment variable to force GNU `df` to use 512-byte blocks)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 57'
[df -&#116;]:                   #df                            '```&#10;$ df -&#116; $TYPE&#10;$ df --type $TYPE&#10;```&#10;Show only `$TYPE` filesystems.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 57'
[df -&#84;]:                    #df                            '```&#10;$ df -&#84;&#10;$ df --print-type&#10;```&#10;Print type of each filesystem in addition to the sizes.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 58'
[df -&#120;]:                   #df                            '```&#10;$ df -&#120; $TYPE&#10;$ df --exclude-type $TYPE&#10;```&#10;Show only filesystems that are not of type `$TYPE`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 58'

<code>&nbsp;</code>   [`a`][df -&#97;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`h`][df -&#104;] [`i`][df -&#105;] <code>&nbsp;</code> [`k`][df -&#107;] [`l`][df -&#108;] [`m`][df -&#109;] <code>&nbsp;</code> [`o`][df -&#111;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`t`][df -&#116;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`x`][df -&#120;] <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> [`B`][df -&#66;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`H`][df -&#72;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`P`][df -&#80;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`T`][df -&#84;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

#### `du`
<!-- `du` options -->
[du -&#48;]:                    #du                            '```&#10;$ du -0&#10;$ du --null&#10;```&#10;End each output line with a binary zero (NUL) character instead of a newline&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 68'
[du -&#97;]:                    #du                            '```&#10;$ du -a&#10;$ du --all&#10;```&#10;Print usage for all files, not just subdirectories&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 67'
[du -&#98;]:                    #du                            '```&#10;$ du -b&#10;$ du --bytes&#10;```&#10;Print sizes in bytes&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 67'
[du -&#66;]:                    #du                            '```&#10;$ du -B $SIZE&#10;$ du --block-size $SIZE&#10;```&#10;Use a block size of `$SIZE` bytes&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 67'
[du -&#99;]:                    #du                            '```&#10;$ du -c&#10;$ du --total&#10;```&#10;In addition to normal output, print grand total of all arguments&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 68&#10;--------------------------&#10;Produce a grand total for all listed items&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 153'
[du -&#68;]:                    #du                            '```&#10;$ du -D&#10;$ du --dereference-args&#10;```&#10;Follow symbolic links, but only if they are command-line arguments&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 68'
[du -&#104;]:                   #du                            '```&#10;$ du -h&#10;$ du --human-readable&#10;```&#10;Print sizes in human-readable format&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 67&#10;-------------------------&#10;Display results in human-readable format&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 153'
[du -&#107;]:                   #du                            '```&#10;$ du -k&#10;$ du --kilobytes&#10;```&#10;Print information in units of kilobytes&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 67'
[du -&#76;]:                    #du                            '```&#10;$ du -L&#10;$ du --dereference&#10;```&#10;For symbolic links, process the file or directory to which the link refers, not the link itself&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 67'
[du -&#108;]:                   #du                            '```&#10;$ du -l&#10;$ du --count-links&#10;```&#10;Count the size of all files, whether or not they have already appeared&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 68'
[du -&#109;]:                   #du                            '```&#10;$ du -m&#10;$ du --megabytes&#10;```&#10;Print sizes in megabytes&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 68'
[du -&#80;]:                    #du                            '```&#10;$ du -P&#10;$ du --no-dereference&#10;```&#10;Do not follow any symbolic links (default)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 68'
[du -&#115;]:                   #du                            '```&#10;$ du -s&#10;$ du --summarize&#10;```&#10;Print only the grand total for each named directory&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 67&#10;-----------------------------&#10;Print a summary for each of the `$DIRS` specified, instead of totals for each subdirectory found recursively&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 153'
[du -&#83;]:                    #du                            '```&#10;$ du -S&#10;$ du --separate-dirs&#10;```&#10;Do not include the sizes of subdirectories when totaling the size of parent directories&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 68&#10;--------------------------&#10;Exclude subdirectories from counts and totals, limiting totals to `$DIRS`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 153'
[du -&#120;]:                   #du                            '```&#10;$ du -x&#10;$ du --one-file-system&#10;```&#10;Restrict file size evaluations to files on the same filesystem as the command-line `$FILE` parameter&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 67'
[du -&#88;]:                    #du                            '```&#10;$ du -X $FILE&#10;$ du --exclude-from $FILE&#10;```&#10;Exclude files that match any pattern in `$FILE`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 68'

[`0`][du -&#48;]   [`a`][du -&#97;] [`b`][du -&#98;] [`c`][du -&#99;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`h`][du -&#104;] <code>&nbsp;</code> <code>&nbsp;</code> [`k`][du -&#107;] [`l`][du -&#108;] [`m`][du -&#109;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`s`][du -&#115;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`x`][du -&#120;] <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> [`B`][du -&#66;] <code>&nbsp;</code> [`D`][du -&#68;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`L`][du -&#76;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`P`][du -&#80;] <code>&nbsp;</code> <code>&nbsp;</code> [`S`][du -&#83;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`X`][du -&#88;] <code>&nbsp;</code> <code>&nbsp;</code> 

#### `free`
Display amount of free and used memory in the system [<sup>ref</sup>][L5PMT-memory]
```sh
free -m
```
#### `glances`
Cross-platform monitoring tool, written in Python. [<sup>ref</sup>][L5PMT-glances]

Config                | Description
---                   | ---
/etc/default/glances  | Change value of `RUN` to `"True"` in order to have glances run on startup [<sup>ref</sup>][L5PMT-glances]

#### `hwclock`
Connection to an NTP server is necessary for a variety of services.

Linux systems have two clocks:
1. hardware clock/real-time clock (RTC)
2. system clock

Manually synchronize hardware clock to system clock (generally only required if **no NTP server is available**)
```bash
hwclock --hctosys
```
#### `ioping`
Displays disk latency in the same way that `ping` shows network latency [<sup>ref</sup>][L5PMT-disk]
#### `iotop`
#### `lsb_release`
Display version of Ubuntu
```sh
lsb_release -sc
```
#### `ldd`
Display dependencies of `$PROGRAM`
```sh
ldd $PROGRAM
```
#### `lscpu`
Display CPU architecture information [<sup>ref</sup>][L5PMT-cpu]
#### `mpstat`
Report processor-related statistics (part of "sysstat" package). [<sup>ref</sup>][L5PMT-network]
```sh
mpstat -P all
```
#### `netstat`
```sh
netstat -tulpn
```
#### `nproc`
Display number of CPU processors or cores [<sup>ref</sup>][L5PMT-cpu]
#### `ntpdate`
Synchronize system clock to that of an online Network Time Protocol server
```sh
ntpdate -upool.ntp.org
```
#### `pmap`
Report memory map of a process (part of "sysstat" package). [<sup>ref</sup>][L5PMT-network]
#### `sar`
<!-- `sar` options -->
[sar -&#65;]:                   #sar                           '```&#10;$ sar -&#65;&#10;```&#10;display the most information: equivalent to all options'
[sar -&#98;]:                   #sar                           '```&#10;$ sar -&#98;&#10;```&#10;display input/output statistics'
[sar -&#66;]:                   #sar                           '```&#10;$ sar -&#66;&#10;```&#10;display swap statistics'
[sar -&#100;]:                  #sar                           '```&#10;$ sar -&#100;&#10;```&#10;display input/output statistics for each block device on the system'
[sar -&#102;]:                  #sar                           '```&#10;$ sar -&#102;&#10;```&#10;display information from the specified $FILE (typically within /var/log/sa)'
[sar -&#110;]:                  #sar                           '```&#10;$ sar -&#110; ALL&#10;```&#10;report all network statistics'
[sar -&#111;]:                  #sar                           '```&#10;$ sar -&#111;&#10;```&#10;save output to $FILE in binary'
[sar -&#80;]:                   #sar                           '```&#10;$ sar -&#80;&#10;```&#10;specify statistics for a single CPU (0-indexed)'
[sar -&#113;]:                  #sar                           '```&#10;$ sar -&#113;&#10;```&#10;display statistics for the processor queue'
[sar -&#114;]:                  #sar                           '```&#10;$ sar -&#114;&#10;```&#10;display memory and swap statistics'
[sar -&#82;]:                   #sar                           '```&#10;$ sar -&#82;&#10;```&#10;display memory statistics'
[sar -&#117;]:                  #sar                           '```&#10;$ sar -&#117;&#10;```&#10;display CPU statistics (default when no options are specified)'
[sar -&#118;]:                  #sar                           '```&#10;$ sar -&#118;&#10;```&#10;display kernel-related statistics'
[sar -&#87;]:                   #sar                           '```&#10;$ sar -&#87;&#10;```&#10;display swapping statistics'

<code>&nbsp;</code>   <code>&nbsp;</code> [`b`][sar -&#98;] <code>&nbsp;</code> [`d`][sar -&#100;] <code>&nbsp;</code> [`f`][sar -&#102;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`n`][sar -&#110;] [`o`][sar -&#111;] <code>&nbsp;</code> [`q`][sar -&#113;] [`r`][sar -&#114;] <code>&nbsp;</code> <code>&nbsp;</code> [`u`][sar -&#117;] [`v`][sar -&#118;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;[`A`][sar -&#65;] [`B`][sar -&#66;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`P`][sar -&#80;] <code>&nbsp;</code> [`R`][sar -&#82;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`W`][sar -&#87;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

#### `sosreport`
**SOS** is an open-source data collection tool that can be used to collect system configuration details and diagnostic information from a Unix-like operating system. It is installed by default on Ubuntu Server. <sup>[howtoforge.com](https://www.howtoforge.com/how-to-install-and-use-sosreport-on-ubuntu-1804/ "howtoforge.com: \"How to install and use sosreport on Ubuntu\"")</sup>

Collect system configuration details (without arguments, the report will be generated and stored in `$TMPDIR`)
```sh
sosreport
```
Specify alternative temporary directory
```sh
sosreport --tmp-dir /opt
```
Specify alternative compression (`xz` by default)
```sh
sosreport --compression-type gzip
```
Generate report for only specific plugins
```sh
sosreport -o apache --batch
```
#### `sysbench`
Benchmark CPU by calculating prime numbers <sup>[YouTube](https://youtu.be/KkMWXVx-Ul8 "How to Benchmark your Linux system, Hak5 1502.1")</sup>
```sh
sysbench --test=cpu --cpu-max-prime=20000 run
```
File I/O benchmarking <sup>[YouTube](https://youtu.be/KkMWXVx-Ul8 "How to Benchmark your Linux system, Hak5 1502.1")</sup>
```sh
sysbench --test=fileio --file-total-size=10G --file-test-mode=rndrw --init-rng=on --max-time=300 --max-requests=0 run
```
#### `syslog`
System logging facility used for messages from the kernel
#### `uname`
<!-- `uname` options -->
[uname -&#97;]:                 #uname                         '```&#10;$ uname -a&#10;$ uname --all&#10;```&#10;Report the information supplied by all the other options&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 221'
[uname -&#109;]:                #uname                         '```&#10;$ uname -m&#10;$ uname --machine&#10;```&#10;Hardware name&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 221'
[uname -&#110;]:                #uname                         '```&#10;$ uname -n&#10;$ uname --nodename&#10;```&#10;Node name&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 221'
[uname -&#112;]:                #uname                         '```&#10;$ uname -p&#10;$ uname --processor&#10;```&#10;Host processor type&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 221'
[uname -&#114;]:                #uname                         '```&#10;$ uname -r&#10;$ uname --kernel-release&#10;```&#10;Operating system release&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 221'
[uname -&#115;]:                #uname                         '```&#10;$ uname -s&#10;$ uname --kernel-name&#10;```&#10;System name (default when no options provided)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 221'
[uname -&#118;]:                #uname                         '```&#10;$ uname -v&#10;$ uname --kernel-version&#10;```&#10;Operating system version&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 221'
[uname -&#105;]:                #uname                         '```&#10;$ uname -i&#10;$ uname --hardware-platform&#10;```&#10;Hardware platform name&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 221'
[uname -&#111;]:                #uname                         '```&#10;$ uname -o&#10;$ uname --operating-system&#10;```&#10;Operating system name&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 221'

<code>&nbsp;</code> [`a`][uname -&#97;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`i`][uname -&#105;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`m`][uname -&#109;] [`n`][uname -&#110;] [`o`][uname -&#111;] [`p`][uname -&#112;] <code>&nbsp;</code> [`r`][uname -&#114;] [`s`][uname -&#115;] <code>&nbsp;</code> <code>&nbsp;</code> [`v`][uname -&#118;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

#### `uptime`
[<sup>ref</sup>][L5PMT-cpu]
### `vmstat`

Output header | Description [<sup>ref</sup>][Eckert]
---           | ---
`r`           | number of processes waiting to be run
`b`           | number of sleeping processes
`swpd`        | amount of swap memory used (KB)
`free`        | free physical memory (KB)
`buff`        | memory used by buffers (KB)
`cache`       | memory used as cache
`si`          | memory swapped in to the disk (KB/s)
`so`          | memory swapped out to the disk (KB/s)
`bi`          | blocks per second sent to block devices
`bo`          | blocks per second received from block devices
`in`          | number of interrupts sent to the CPU per second
`cs`          | number of context changes sent to the CPU per second
`us`          | CPU user time
`sy`          | CPU system time
`id`          | CPU idle time
`wa`          | time spent waiting for I/O
`st`          | time stolen from a virtual machine
