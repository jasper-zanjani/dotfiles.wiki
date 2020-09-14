[Alpine Linux]: #alpine-linux "Security-oriented, lightweight Linux distribution used in containers and hardware."
[CentOS]: https://centos.org 'CentOS&#10;Virtually identical to RHEL, but free of charge.&#10;The CentOS Project is owned by Red Hat and employs its lead developers.&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 11'
[Clear Linux]: #clear-linux "Rolling release distro from Intel with a custom package management system based on **bundles**, collections of packages that contain everything an application requires, including dependencies. Clear's update process also has the ability to do **delta downloads**, preserving bandwidth. It does not provide access with unusual licenses, like ZFS, Chrome, or FFmpeg."
[Fedora CoreOS]: #fedora-coreos "Fedora edition built for running containerized workloads securely and at scale. CoreOS systems are meant to be immutable, meaning they are only configured through the provisioning process and not modified in-place."
[Fedora]: #fedora 'Fedora&#10;Used as the initial testbed for software and configuratiosn that later find their way to RHEL&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 11'
[WSL]: WSL "Linux virtual machine shipped with Windows with the ability to install several different distros."
[Yocto]: # 'Yocto&#10;Open-source project that facilitates the construction of custom Linux images for use in embedded and edge devices'
[aclocal]: #aclocal '```&#10;$ aclocal&#10;```&#10;Place m4 macro definitions needed by `autoconf` into a single file. `aclocal` first scans for macro definitions in m4 files in its default directory (/usr/share/aclocal) and in the file acinclude.m4, then in the configure.ac file. IT generates an aclocal.m4 file that contains definitions of all m4 macros required by `autoconf`.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 16'
[add-apt-repository]: #add-apt-repository '```&#10;$ add-apt-repository&#10;```&#10;'
[adduser]: #adduser '```&#10;$ adduser&#10;```&#10;create a new user or update default new user information'
[alias]: #alias '```&#10;$ alias&#10;```&#10;Assign a shorthand `$NAME` for `$CMD`, or display all aliases if not specified. (ref. `$BASH_ALIASES`)&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 74'
[alien]: #alien '```&#10;$ alien&#10;```&#10;Convert between or install package types native to other distributions, including Red Hat .rpm, Stampede .slp, Slackware .tgz, and generic .tar.gz files.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 52'
[alsamixer]: Audio#alsamixer '```&#10;$ alsamixer&#10;```&#10;Command-line mixer'
[amixer]: Audio#amixer '```&#10;$ amixer&#10;```&#10;Command-line mixer for ALSA sound card driver'
[apropos]: #apropos '```&#10;$ apropos $KEYWORDS&#10;```&#10;Look up one or more `$KEYWORDS` in the online manpages (equivalent to `man -k`)'
[apt-cache]: #apt-cache '```&#10;$ apt-cache&#10;```&#10;Display package information regarding the package cache&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 81'
[apt-get]: #apt-get '```&#10;$ apt-get&#10;```&#10;Part of the Advanced Package Tool (APT) management system.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 50'
[apt-key]: #apt-key '```&#10;$ apt-key&#10;```&#10;Manage the list of keys used by apt for authentication.'
[apt]: #apt '```&#10;$ apt&#10;```&#10;'
[ar]: Archive#ar '```&#10;$ ar&#10;```&#10;Maintain a group of files that are combined into a file archive. Used most commonly to create and update library files as used by `ld`.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 16'
[as]: #as '```&#10;$ as&#10;```&#10;Generate an object file from each specified assembly language source file. Primarily intended to assemble the output of the GNU C compiler `gcc` for use by the linker `ld`.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 18'
[at]: #at '```&#10;$ at&#10;```&#10;Schedule one or more commands to be executed at a specific time in the future.&#10;After specifying a future time on the command-line, the `at>` prompt appears, allowing you to specify a series of shell commands which can be terminated with Ctrl+D (EOF)&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 195'
[atq]: #atq '```&#10;$ atq&#10;```&#10;'
[atrm]: #atrm '```&#10;$ atrm&#10;```&#10;'
[ausearch]: #ausearch '```&#10;$ ausearch&#10;```&#10;Display audit logs'
[autoconf]: #autoconf '```&#10;$ autoconf&#10;```&#10;Generate a configuration script from m4 macros defined in a template file, if given, or in a configure.ac or configure.in file in the CWD. The generated script is almost invariably called "configure".&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 21'
[autoheader]: #autoheader '```&#10;$ autoheader&#10;```&#10;Generate a template file of C `#define` statements from m4 macros defined in a template file, if specified, or in configure.ac or configure.in in the CWD. The generated template file is almost invariably called config.h.in or config.hin&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 22'
[automake]: #automake '```&#10;$ automake&#10;```&#10;Create GNU standards-compliant Makefile.in files from Makefile.am template files&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 23'
[autoreconf]: #autoreconf '```&#10;$ autoreconf&#10;```&#10;Update configure scripts by running `autoconf`, `autoheader`, `aclocal`, `automake`, and `libtoolize` as needed&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 21'
[autoscan]: #autoscan '```&#10;$ autoscan&#10;```&#10;Create or maintain a preliminary configure.ac file named configure.scan based on source files in specified directory or CWD.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 21'
[autoupdate]: #autoupdate '```&#10;$ autoupdate&#10;```&#10;Update the configure template file or configure.ac if none is specified&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 21'
[bg]:   #bg '```&#10;$ bg&#10;```&#10;Put current job or `$JOB` in the background&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 74'
[bg]: #bg '```&#10;$ bg&#10;```&#10;Restart a suspended process in the background. Specify the number of the job according to the output of `jobs`, preceded by "%".&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 171'
[biff]: #biff '```&#10;$ biff&#10;```&#10;Turn mail notifications on or off. With no arguments, `biff` indicates the current status&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 27'
[bind]: #bind '```&#10;$ bind&#10;```&#10;Manage the readline library; nonoption arguments have the same form as in a .inputrc file.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 75'
[bison]: #bison '```&#10;$ bison&#10;```&#10;Convert specified "file.y" containing a context-free grammar into tables for subsequent parsing while sending output to a new file named "file.c". Largely compatible with `yacc`, from which it derives its name.&#10;Originated as an adaptation of Bob Corbett\'s reimplementation of `yacc` which was distributed under the Berkeley license. Now maintained as a project of the FSF under a GPL license.'
[bmon]: #bmon '```&#10;$ bmon&#10;```&#10;Terminal-based graphical bandwidth monitor'
[bpftrace]: #bpftrace '```&#10;$ bpftrace&#10;```&#10;New open-source tracer for analyzing production performance problems and troubleshooting software&#10;"An introduction to `bpftrace` for Linux". _opensource.com_'
[brctl]: #brctl '```&#10;$ brctl&#10;```&#10;Create, modify, or view an Ethernet bridge, which connects separate networks into a single network from the perspective of users.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 27'
[break]: #break '```&#10;$ break&#10;```&#10;Exit from a `for`, `while`, `select`, or `until` loop.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 76'
[brew]: #brew '```&#10;$ brew&#10;```&#10;'
[builtin]: #builtin '```&#10;$ builtin&#10;```&#10;Run the shell built-in command `$CMD` with the optional given arguments `$ARGS`, bypassing functions and aliases.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 76'
[bzcat]: Archive#bzcat '```&#10;$ bzcat&#10;```&#10;Page through .bz2 files'
[bzip2]: Archive#bzip2 '```&#10;$ bzip2&#10;```&#10;Compress or decompress archives using the Burrows-Wheeler block-sorting text-compression algorithm.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 271'
[bzless]: Archive#bzless '```&#10;$ bzless&#10;```&#10;Page through .bz2 files'
[bzmore]: Archive#bzmore '```&#10;$ bzmore&#10;```&#10;Page through .bz2 files'
[caller]: #caller '```&#10;$ caller&#10;```&#10;Print line number and source filename of the current function call or dot file&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 77'
[case]: #case '```&#10;$ case&#10;```&#10;Execute `$CMDS1` if `$VALUE` matches `$PATTERN1`, etc&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 77'
[cat]: #cat '```&#10;$ cat&#10;```&#10;Display contents of text files&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 115'
[cc]: #cc '```&#10;$ cc&#10;```&#10;Compile one or more C (.c), assembler (.s), ore preprocessed C (.i) source files. Automatically invokes the loader `ld`, unless `-c` is suplied. In some cases, `cc` generates an object file having a .o suffix and a corresponding root name. By default, output is placed in `"a.out"&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cd]:   #cd '```&#10;$ cd&#10;```&#10;&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 78'
[chage]: #chage '```&#10;$ chage&#10;```&#10;Maintain the password aging limits on a user account&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 416'
[chattr]: #chattr '```&#10;$ chattr&#10;```&#10;Change file attributes&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 311-312'
[chcon]: #chcon '```&#10;$ chcon&#10;```&#10;Change context of a file or directory&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 207'
[chgrp]: #chgrp '```&#10;$ chgrp&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 155'
[chgrp]: #chgrp '```&#10;$ chgrp&#10;```&#10;Change the group of one or more files, which can be a group ID number or a group name (located in "/etc/group"). You must own the file or be a privileged user to succeed with the command.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 34'
[chmod]: #chmod '```&#10;$ chmod&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 159'
[chmod]: #chmod '```&#10;$ chmod&#10;```&#10;Change the access mode of one or more files&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 35'
[chown]: #chown '```&#10;$ chown&#10;```&#10;Change the ownership of one or more files, which can be either a user ID number or a login name (located in "/etc/passwd")&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 37'
[cksum]: #cksum '```&#10;$ cksum&#10;```&#10;Calculate and print a CRC sum for each file. The CRC algorithm is based on the polynomial used for Ethernet packets&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 38'
[cmp]: #cmp '```&#10;$ cmp $FILE $OTHER&#10;```&#10;Compare `$FILE` with `$OTHER`, or STDIN if one or the other is not provided (cf. `comm` and `diff`). Exits with 0 if files are identical or 1 if they are not.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 39'
[comm]: #comm '```&#10;$ comm $FILE $OTHER&#10;```&#10;Compare lines common to the sorted files `$FILE` and `$OTHER`. Output is in 3 colums: lines unique to `$FILE`, lines unique to `$OTHER`, and lines common to both.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 39'
[command]: #command '```&#10;$ command&#10;```&#10;Execute `$CMD`, bypassing any aliases or functions that may be defined for it&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 79'
[compgen]: #compgen '```&#10;$ compgen&#10;```&#10;Generate possible completions for `$STRING`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 80'
[complete]: #complete '```&#10;$ complete&#10;```&#10;Specify how to complete arguments for each `$CMD`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 80'
[compopt]: #compopt '```&#10;$ compopt&#10;```&#10;Modify existing compspecs for given `$CMD`, or for the currently executing completion when invoked without `$CMD`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 84'
[compress]: Archive#compress '```&#10;$ compress&#10;```&#10;Compress and expand data&#10;Compress reduces the size of the named files using adaptive Lempel-Ziv coding. Whenever possible, each file is replaced by one with the extension .Z, while keeping the same ownership modes, access and modification times. If no files are specified, the standard input is compressed to the standard output. Compress will only attempt to compress regular files. In particular, it will ignore symbolic links. If a file has multiple hard links, compress will refuse to compress it unless the -f flag is given.'
[continue]: #continue '```&#10;$ continue&#10;```&#10;Skip remaining commands in a `for`, `while`, `select`, or `until` loop, resuming the next iteration, or skipping `$N` nested loops&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 85'
[cp]: #cp '```&#10;$ cp $FILE $PATH&#10;```&#10;Copy `$FILE` to `$PATH`. If `$PATH` is an existing file, it is overwritten. If the input is a directory use `-r`.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 40'
[cpio]: Archive#cpio '```&#10;$ cpio&#10;```&#10;Create and extract archives, or copy files from one place to another - without compression. Each of the three control options (`-i`, `-o`, or `-p`) accepts different options.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 93'
[csplit]: #csplit '```&#10;$ csplit&#10;```&#10;Separate `$FILE` into sections and place sections in files named "xx00" through "xxn" (n < 100)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 46'
[ctags]: #ctags '```&#10;$ ctags $FILES&#10;```&#10;Create a list of function and macro names that are defined in the specified C, Pascal, FORTRAN, `yacc`, or `lex` source `$FILES`. Output is in three columns:&#10;  - `name`                function or macro name&#10;  - `file`                source file in which `name` is defined&#10;  - `context`             search pattern that shows the line of code containing `name`&#10;&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 48'
[curl]: #curl '```&#10;$ curl&#10;```&#10;Noninteractively transfer data from a large number of protocols, including FTP, FTPS, HTTP, SCP, SFTP, SMB, SMBS, Telnet, and TFTP&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 90'
[curl]: #curl '```&#10;$ curl&#10;```&#10;Noninteractively transfer data from a large number of protocols, including FTP, FTPS, HTTP, SCP, SFTP, SMB, SMBS, Telnet, and TFTP&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 90'
[curl]: #curl '```&#10;$ curl&#10;```&#10;Retrieve files from the Internet, most often using FTP or HTTP (cf. `wget`)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 49'
[cut]: #cut '```&#10;$ cut&#10;```&#10;Select a list of columns or fields from one or more files&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 50'
[cvt]: #cvt '```&#10;$ cvt&#10;```&#10;&#10;Calculate VESA CVT mode lines'
[dar]: Archive#dar '```&#10;$ dar&#10;```&#10;Backup tool that can make differential and incremental backups&#10;"`dar` manpage". _Ubuntu Manpage Repository_.'
[date]: #date '```&#10;$ date&#10;```&#10;Print the current date and time, specifying a format.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 51'
[dbus-monitor]: Kernel#dbus-monitor '```&#10;$ dbus-monitor&#10;```&#10;Monitor messages going through a D-Bus message bus'
[dd]: #dd '```&#10;$ dd&#10;```&#10;Perform multiple operations related to backing up data and creating files. One common use is to make a backup of an entire drive.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 269'
[declare]: #declare '```&#10;$ declare&#10;```&#10;Declare variables and manage their attributes&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 85'
[depmod]: Kernel#depmod '```&#10;$ depmod&#10;```&#10;Builds the modules.dep file, which contains module dependencies and is used by `modprobe` to determine which modules need to be loaded&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 15'
[df]: #df '```&#10;$ df&#10;```&#10;Display usage of partitions and logical devices&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 49'
[diff3]: #diff3 '```&#10;$ diff3&#10;```&#10;Compare three files and report differences&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 63'
[diff]: #diff '```&#10;$ diff $FILE $OTHER&#10;```&#10;Report lines that differ between `$FILE` and `$OTHER`. Output consists of lines of context from each file, with `$FILE` text flagged by a "&lt;" and `$OTHER` text by a "&gt;". (cf. `cmp`, `comm`, `diff3`, `dircmp`, and `sdiff`).&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 58'
[dig]: #dig '```&#10;$ dig&#10;```&#10;Query DNS servers&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 64'
[dirname]: #dirname '```&#10;$ dirname $PATH&#10;```&#10;Strip filename from `$PATH` (cf. `basename`)'
[dirs]: #dirs '```&#10;$ dirs&#10;```&#10;Print the directory stack managed by `pushd` and `popd`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 87'
[disown]: #disown '```&#10;$ disown&#10;```&#10;Remove one or more `$JOB` from list of jobs managed by bash&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 87'
[dmesg]: Kernel#dmesg '```&#10;$ dmesg&#10;```&#10;Display in-memory copy of the kernel ring buffer&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 178'
[dnf]: #dnf '```&#10;$ dnf&#10;```&#10;Package manager for Red Hat systems that supercedes `yum`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 86'
[do]:   #do '```&#10;$ do&#10;```&#10;Reserved word that precedes the command sequence in a `for`, `while`, `until`, or `select` statement&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 88'
[done]: #done '```&#10;$ done&#10;```&#10;Reserved word that ends a `for`, `while`, `until`, or `select` statement&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 88'
[dos2unix]: #dos2unix '```&#10;$ dos2unix&#10;```&#10;Convert files using the DOS extended character set to their ISO standard counterparts&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 66'
[dpkg-reconfigure]: #dpkg-reconfigure '```&#10;$ dpkg-reconfigure&#10;```&#10;Run the configuration script that is typically installed as part of the installation process.&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 39'
[dpkg]: #dpkg '```&#10;$ dpkg&#10;```&#10;Manage local Debian packages&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 39'
[dracut]: Kernel#dracut '```&#10;$ dracut&#10;```&#10;Executed by `mkinitrd` but rarely used manually&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 8'
[dselect]: #dselect '```&#10;$ dselect&#10;```&#10;Interactive, menu-driven frontend tool for `dpkg`, usually invoked without parameters. It allows you to interactively manage packages by selecting them for installation, removal, configuration, etc.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 51'
[du]: #du '```&#10;$ du $DIRS&#10;```&#10;Display disk utilization information for `$DIRS`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 153'
[echo]: #echo '```&#10;$ echo&#10;```&#10;Write `$STRING` to STDOUT&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 88'
[ed]: #ed '```&#10;$ ed&#10;```&#10;Line-oriented text editor, superceded by `vi` and `ex`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 70'
[edquota]: #edquota '```&#10;$ edquota $USER&#10;```&#10;Create or edit disk quota of `$USER`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 99'
[egrep]: #egrep '```&#10;$ egrep&#10;```&#10;Equivalent to `grep -E`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 128'
[enable]: #enable '```&#10;$ enable&#10;```&#10;Enable or disable shell builtins, allowing an external version of a command like `echo` or `test` be used.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 89'
[env]: #env '```&#10;$ env&#10;```&#10;Display the current environment, or set them to a new value if specified.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 75'
[esac]: #esac '```&#10;$ esac&#10;```&#10;Reserved word that ends a `case` statement&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 90'
[etags]: #etags '```&#10;$ etags&#10;```&#10;Create a list of function and macro names defined in a programming source file, generating tags for use by `emacs`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 75'
[ethtool]: #ethtool '```&#10;$ ethtool&#10;```&#10;Display and configure network device settings.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 22'
[eval]: #eval '```&#10;$ eval&#10;```&#10;Execute `$ARGS` after first performing variable expansion.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 90'
[ex]: #ex '```&#10;$ ex&#10;```&#10;Line-oriented text editor, a superset of `ed` and the root of `vi`.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 78'
[exec]: #exec '```&#10;$ exec&#10;```&#10;Execute `$CMD` in place of the current process.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 91'
[exif]: #exif '```&#10;$ exif&#10;```&#10;View image metadata, producing columnar output'
[exim]: #exim '```&#10;$ exim&#10;```&#10;'
[exit]: #exit '```&#10;$ exit&#10;```&#10;Exit a shell script with status `$N`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 92'
[expand]: #expand '```&#10;$ expand&#10;```&#10;Convert Tabs to spaces&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 79'
[export]: #export '```&#10;$ export&#10;```&#10;Convert `$VAR` to a global variable&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 92'
[export]: #export '```&#10;$ export&#10;```&#10;Convert an existing local variable to an environment vairable&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 53'
[fallocate]: #fallocate '```&#10;$ fallocate&#10;```&#10;Allocate and deallocate space to a file'
[false]: #false '```&#10;$ false&#10;```&#10;Built-in command that exits with a false return value.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 93'
[fc]:   #fc '```&#10;$ fc&#10;```&#10;Display or edit commands in the history list&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 93'
[fg]:   #fg '```&#10;$ fg&#10;```&#10;Bring `$JOB` to the foreground&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 95'
[fg]: #fg '```&#10;$ fg $JOB&#10;```&#10;Place `$JOB` in the foreground&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 119'
[fgrep]: #fgrep '```&#10;$ fgrep $PATTERN&#10;```&#10;Search one or more files for lines that match a literal, text-string `$PATTERN`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 82'
[fi]:   #fi '```&#10;$ fi&#10;```&#10;Reserved word that ends an `if` statement&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 95'
[file]: #file '```&#10;$ file&#10;```&#10;View image metadata'
[find]: #find '```&#10;$ find&#10;```&#10;Search recursively through directory trees for files or directories that match certain characters, either printing the file or directory or performing other operations on matches&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 96'
[firewall-cmd]: #firewall-cmd '```&#10;$ firewall-cmd&#10;```&#10;In Red Hat systems, the successor to `iptables` and like it a frontend to the `netfilter` protocols; places network traffic into "zones". Commands have to be written twice: once to affect running config and again to have the change saved'
[flex]: #flex '```&#10;$ flex&#10;```&#10;"Fast Lexical Analyzer Generator", faster variant of `lex` translated into C by Vern Paxson&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 92'
[fmt]: #fmt '```&#10;$ fmt&#10;```&#10;Format text to a specified width by filling lines and removing newline characters&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 79'
[for]: bash#for '```&#10;$ for&#10;```&#10;For variable `$X`, do `$CMD`; if `$LIST` is omitted, use `$@`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 95'
[free]: #free '```&#10;$ free&#10;```&#10;Display amount of free and used memory&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 114'
[ftp]: #ftp '```&#10;$ ftp&#10;```&#10;Establish an interactive FTP connection with a host to transfer files interactively.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 378'
[function]: #function '```&#10;$ function&#10;```&#10;Define `$NAME` as a shell function&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 97'
[g++]: #g++ '```&#10;$ g++&#10;```&#10;Invoke `gcc` with the options necessary to make it recognize C++.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 95'
[galliumos-repodist]: #galliumos-repodist '```&#10;$ galliumos-repodist&#10;```&#10;Display all available GalliumOS repository distributions, along with their current configuration status for your machine.'
[gcc]: #gcc '```&#10;$ gcc&#10;```&#10;"GNU Compiler Collection", formerly known as the "GNU C Compiler", compiles multiple languages to machine code.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 95'
[gcore]: #gcore '```&#10;$ gcore&#10;```&#10;Create a core image of each running process specified, which can be used with a debugger&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 98'
[gdb]: #gdb '```&#10;$ gdb&#10;```&#10;"GNU DeBugger", allows you to step through the execution of a program in order to find the point at which it breaks&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 99'
[gem]: #gem '```&#10;$ gem&#10;```&#10;'
[getenforce]: #getenforce '```&#10;$ getenforce&#10;```&#10;Determine the current SELinux mode&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 205'
[getfacl]: #getfacl '```&#10;$ getfacl&#10;```&#10;Display the ACL of a file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 199'
[getopts]: #getopts '```&#10;$ getopts&#10;```&#10;Process command-line arguments and check for legal options&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 97'
[getsebool]: #getsebool '```&#10;$ getsebool&#10;```&#10;Display names and values of SELinux Booleans&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 206'
[gettext]: #gettext '```&#10;$ gettext $STRING&#10;```&#10;Translate `$STRING`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 99'
[glances]: #glances '```&#10;$ glances&#10;```&#10;Cross-platform monitoring tool, written in Python&#10;Olushile, Paul. _Linux 5 Performance Monitoring and Tuning_.'
[gpasswd]: #gpasswd '```&#10;$ gpasswd $GROUP&#10;```&#10;Interactively set the password for `$GROUP`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 326'
[gprof]: #gprof '```&#10;$ gprof&#10;```&#10;Display call-graph profile data of C programs'
[grep]: #grep '```&#10;$ grep $PATTERN $FILES&#10;```&#10;Search `$FILES` for lines containing a match to regex `$PATTERN`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 126'
[groff]: #groff '```&#10;$ groff&#10;```&#10;Format documents to screen or for laser printing; GNU version of `troff`'
[groupadd]: #groupadd '```&#10;$ groupadd $GROUP&#10;```&#10;Add `$GROUP` to the system&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 325'
[groupdel]: #groupdel '```&#10;$ groupdel $GROUP&#10;```&#10;Delete `$GROUP` from the system&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 325'
[groupmod]: #groupmod '```&#10;$ groupmod $GROUP&#10;```&#10;Modify the parameters of `$GROUP`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 325'
[groups]: #groups '```&#10;$ groups $USER&#10;```&#10;Show the groups that `$USER` belongs to (default is effective user)'
[grub-install]: Boot#grub-install '```&#10;$ grub-install&#10;```&#10;Install GRUB on the MBR of a hard drive&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 42'
[grub-mkconfig]: Boot# ""
[grub2-editenv]: Boot#grub2-editenv '```&#10;grub2-editenv&#10;```&#10;Manage the stored environment of GRUB&#10;"How to install the NVIDIA drivers on Fedora 31". Linuxconfig.org: 10/17/2019.'
[gunzip]: Archive#gunzip '```&#10;$ gunzip&#10;```&#10;Identical to `gzip -d`, typically implemented as a link to `gzip`'
[gzcat]: Archive#gzcat '```&#10;$ gzcat&#10;```&#10;Identical to `gzip -c`, typically implemented as a link to `gzip`'
[gzip]: Archive#gzip '```&#10;$ gzip&#10;```&#10;"GNU Zip". Compress or decompress archives using the Lempel-Ziv (LZ77) compression algorithm.'
[hash]: #hash '```&#10;$ hash&#10;```&#10;List the current set of hashed (previously found) commands&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 98'
[head]: #head '```&#10;$ head&#10;```&#10;Print the first few lines of one or more files&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 79'
[help]: #help '```&#10;$ help&#10;```&#10;Print usage information for each command that matches `$PATTERN` to STDOUT&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 99'
[history]: #history '```&#10;$ history&#10;```&#10;Display the contents of the history command list&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 57'
[history]: #history '```&#10;$ history&#10;```&#10;Print commands in the history list or manage the history file&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 100'
[host]: #host '```&#10;$ host&#10;```&#10;Perform simple DNS queries&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 20'
[hping3]: #hping3 '```&#10;$ hping3&#10;```&#10;Active network smashing tool'
[hwclock]: #hwclock '```&#10;$ hwclock&#10;```&#10;Access the BIOS clock&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 340'
[if]:   #if '```&#10;$ if&#10;```&#10;Begin a conditional statement&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 101'
[ifconfig]: #ifconfig '```&#10;$ ifconfig&#10;```&#10;Obsolete program that configures network interfaces&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 386'
[iftop]: #iftop '```&#10;$ iftop&#10;```&#10;Display network connections using the most bandwidth&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 281'
[ifup-wireless]: #ifup-wireless '```&#10;$ ifup-wireless&#10;```&#10;Configure wireless networks&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 28'
[insmod]: Kernel#insmod '```&#10;$ insmod&#10;```&#10;Insert a module into the running kernel&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 15'
[install]: #install '```&#10;$ install&#10;```&#10;Copy files while maintaining metadata'
[ip]: #ip '```&#10;$ ip&#10;```&#10;Newer alternative to the old `ifconfig`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 21'
[iperf]: #iperf '```&#10;$ iperf&#10;```&#10;Create tests of the throughput between two systems, requiring setup on both client and server&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 281'
[ipset]: #ipset '```&#10;$ ipset&#10;```&#10;Create a "set" of IP addresses to which firewall rules can be applied&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 282'
[iscsiadm]: #iscsiadm '```&#10;$ iscsiadm&#10;```&#10;Command-line utility allowing discovery and login to iSCSI targets'
[iw]: #iw '```&#10;$ iw&#10;```&#10;Show or manipulate wireless devices and their configuration'
[iwconfig]: #iwconfig '```&#10;$ iwconfig&#10;```&#10;Display or set information about wireless network interfaces.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 25'
[iwlist]: #iwlist '```&#10;$ iwlist&#10;```&#10;Get detailed wireless information about a wireless interface'
[jobs]: #jobs '```&#10;$ jobs&#10;```&#10;List active jobs&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 119'
[jobs]: #jobs '```&#10;$ jobs&#10;```&#10;List all running or stopped jobs, or list those specified by `$JOBS`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 102'
[join]: #join '```&#10;$ join $FILE $OTHER&#10;```&#10;Print a line for each pair of input lines, one each from `$FILE` and `$OTHER`, that have identical join fields.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 80'
[journalctl]: Kernel#journalctl '```&#10;$ journalctl&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 219'
[kill]: #kill '```&#10;$ kill&#10;```&#10;Send signals to processes&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 116'
[kill]: #kill '```&#10;$ kill&#10;```&#10;Terminate each specified PID&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 103'
[killall]: #killall '```&#10;$ killall&#10;```&#10;Stop all processes of a given name&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 96'
[kinit]: #kinit '```&#10;$ kinit&#10;```&#10;Kerberos utility to obtain an individual ticket, which is then cached on the local system.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 239'
[klist]: #klist '```&#10;$ klist&#10;```&#10;Display a list of cached Kerberos tickets&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 239'
[last]: #last '```&#10;$ last $USER&#10;```&#10;Display history of successful logins'
[lastb]: #lastb '```&#10;$ lastb&#10;```&#10;Display failed login attempts&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 255'
[ldconfig]: Kernel#ldconfig '```&#10;$ ldconfig $LIBDIRS&#10;```&#10;Update the ld.so cache file with shared libraries specified on the command line in /usr/lib, /lib, directories found in /etc/ld.so.conf, and `$LIBDIRS`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 45'
[ldd]: #ldd '```&#10;$ ldd $FILE&#10;```&#10;List dynamic dependencies: shared objects that would be loaded if `$FILE` were executed&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 115'
[less]: #less '```&#10;$ less&#10;```&#10;Pager&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 116'
[let]: #let '```&#10;$ let&#10;```&#10;Perform arithmetic as specified by one or more `$EXPRESSIONS`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 104'
[lex]: #lex '```&#10;$ lex&#10;```&#10;Generate a lexical analysis program based on the regular expressions and C statements contained in one or more input files (also `flex`)&#10;Lexical analyzer generator written by Eric Schmidt&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 119'
[lilo]: Boot#lilo '```&#10;$ lilo&#10;```&#10;`lilo` map installer reads a configuration file and writes a map file, which contains information needed by the boot loader to locate and launch Linux kernels or other operating systems.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 40'
[link]: #link '```&#10;$ link $FILE $OTHER&#10;```&#10;Create a link between two files, similar to `ln` but with no error checking'
[ln]: #ln '```&#10;$ ln&#10;```&#10;Create a link&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 132'
[loadaverage]: #loadaverage '```&#10;$ loadaverage&#10;```&#10;Display system load average (cf. `uptime`)&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 291'
[local]: #local '```&#10;$ local&#10;```&#10;Declare local variables for use inside functions&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 105'
[locate]: #locate '```&#10;$ locate&#10;```&#10;Search for files based on a database that is typically created daily.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 138'
[logger]: #logger '```&#10;$ logger&#10;```&#10;Create a one-time file entry specified by the user&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 342'
[logout]: #logout '```&#10;$ logout&#10;```&#10;Exit a login shell, executing ~/.bash_logout if it exists&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 105'
[logrotate]: #logrotate '```&#10;$ logrotate&#10;```&#10;Rename ("rotate") log files on a cyclic basis using /etc/logrotate.conf to determine behavior&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 445'
[look]: #look '```&#10;$ look&#10;```&#10;Look through a sorted file and print all lines that begin with `$STRING`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 124'
[ls]: #ls '```&#10;$ ls&#10;```&#10;List files in a directory&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[lsattr]: #lsattr '```&#10;$ lsattr&#10;```&#10;Display the attributes for a file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 311'
[lsb_release]: #lsb_release '```&#10;$ lsb_release&#10;```&#10;&#10;Print distribution-specific information'
[lsmod]: Kernel#lsmod '```&#10;$ lsmod&#10;```&#10;Display kernel modules that are loaded into memory&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 11'
[lsns]: #lsns '```&#10;$ lsns&#10;```&#10;List existing namespaces. Namespace with which PIDs can also be accessed'
[lsof]: #lsof '```&#10;$ lsof&#10;```&#10;Display open files, open network ports, and network connections&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 303'
[mail]: #mail '```&#10;$ mail&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 222'
[mailmerge]: #mailmerge '```&#10;$ mailmerge&#10;```&#10;'
[mailq]: #mailq '```&#10;$ mailq&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 223'
[mailx]: #mailx '```&#10;$ mailx&#10;```&#10;'
[make]: #make '```&#10;$ make&#10;```&#10;Utility for building and maintaining programs from source code using a makefile&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 86'
[makemap]: #makemap '```&#10;$ makemap&#10;```&#10;Execute after making a change to the `sendmail` access database /etc/access'
[man]: #man '```&#10;$ man&#10;```&#10;Discover additional information about a command&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 55'
[man]: #man '```&#10;$ man&#10;```&#10;Format and display system manual pages&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 75'
[mapfile]: #mapfile '```&#10;$ mapfile&#10;```&#10;Read STDIN into `$ARRAY`, one line per element, or `$MAPFILE` shell variable if not specified&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 105'
[md5sum]: #md5sum '```&#10;$ md5sum&#10;```&#10;Display MD5 checksum value for a file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 275'
[mkdir]: #mkdir '```&#10;$ mkdir&#10;```&#10;Create one or more directories&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 98'
[mkinitrd]: Kernel#mkinitrd '```&#10;$ mkinitrd&#10;```&#10;Creates initramfs file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 8'
[mktemp]: #mktemp '```&#10;$ mktemp&#10;```&#10;Create a temporary file or directory safely and print its name. These will not need to be manually cleaned up because they will be placed in the temporary directory /tmp'
[modinfo]: Kernel#modinfo '```&#10;$ modinfo&#10;```&#10;Display information about a module from its `module_object_file`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 17'
[modprobe]: Kernel#modprobe '```&#10;$ modprobe&#10;```&#10;Insert modules, like `insmod`. In fact, `modprobe` is a wrapper around `insmod` which provides additional functionality.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 18'
[more]: #more '```&#10;$ more&#10;```&#10;Display text one page at a time; superceded by `less`.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 116'
[mpstat]: #mpstat '```&#10;$ mpstat&#10;```&#10;utility for monitoring CPU performance&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 635-637'
[msmtp]: #msmtp '```&#10;$ msmtp&#10;```&#10;'
[mtr]: #mtr '```&#10;$ mtr&#10;```&#10;Performs a `traceroute`-like operation every second&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 285'
[mv]: #mv '```&#10;$ mv&#10;```&#10;Move or rename files and directories&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 98'
[netcat]: #netcat '```&#10;$ netcat&#10;```&#10;Versatile utility for TCP or UDP connections&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 284'
[netplan]: #netplan '```&#10;$ netplan&#10;```&#10;Ubuntu network configuration tool'
[netstat]: #netstat '```&#10;$ netstat&#10;```&#10;Print network connections, routing tables, interface statistics, masquerade connections, and multi-cast memberships&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 18'
[newaliases]: #newaliases '```&#10;$ newaliases&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 602'
[nice]: #nice '```&#10;$ nice&#10;```&#10;Assign a nice number to a new process at start time.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 120'
[nl]: #nl '```&#10;$ nl&#10;```&#10;Number the lines of files, which are concatenated in the output.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 81'
[nmap]: #nmap '```&#10;$ nmap&#10;```&#10;Probe a system for open ports&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 280'
[nmblookup]: #nmblookup '```&#10;$ nmblookup&#10;```&#10;Test NetBIOS name resolution&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 591'
[nmcli]: #nmcli '```&#10;$ nmcli&#10;```&#10;Configure NetworkManager&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 26'
[nmtui]: #nmtui '```&#10;$ nmtui&#10;```&#10;Provide a text-based to configure NetworkManager.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 27'
[nohup]: #nohup '```&#10;$ nohup&#10;```&#10;Run a command immune to hangups, with output to a non-TTY terminal.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 119'
[nohup]: #nohup '```&#10;$ nohup&#10;```&#10;Start a child process which will not end when the parent does.&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 92'
[nproc]: #nproc '```&#10;$ nproc&#10;```&#10;Display number of CPU processors or cores&#10;Olushile, Paul. _Linux 5 Performance Monitoring and Tuning_.'
[nslookup]: #nslookup '```&#10;$ nslookup&#10;```&#10;Perform simple queries on DNS servers&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 19'
[ntpdate]: #ntpdate '```&#10;$ ntpdate&#10;```&#10;Set the time of the local system to match a remote NTP host&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 336'
[od]: #od '```&#10;$ od&#10;```&#10;Dump files in octal and other formats&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 82'
[pacman]: #pacman '```&#10;$ pacman&#10;```&#10;'
[passwd]: #passwd '```&#10;$ passwd $USER&#10;```&#10;Interactively set the password for `$USER`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 325'
[paste]: #paste '```&#10;$ paste&#10;```&#10;Paste together corresponding lines of one or more files into vertical columns, similar to but simpler than `join`.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 83'
[pgrep]: #pgrep '```&#10;$ pgrep&#10;```&#10;List PIDs associated with a program name, similar to `ps -e | grep`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 304'
[pidof]: #pidof '```&#10;$ pidof&#10;```&#10;Query system to discover the PID of any named application'
[pine]: #pine "\"Program for Internet news and email\", popular MUA during the 1990s which has since been replaced by Alpine."
[pine]: #pine '```&#10;$ pine&#10;```&#10;"Program for Internet news and email", popular MUA during the 1990s which has since been replaced by Alpine'
[ping]: #ping '```&#10;$ ping&#10;```&#10;Verify a remote host can respond to a network&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 18'
[pip]: #pip '```&#10;$ pip&#10;```&#10;'
[pkill]: #pkill '```&#10;$ pkill&#10;```&#10;Kill a process by providing a process name, user name, or group name&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 305'
[popd]: #popd '```&#10;$ popd&#10;```&#10;Pop the top directory off the directory stack and change to the new top directory&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 106'
[postalias]: #postalias '```&#10;$ postalias&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 224'
[postfix]: #postfix '```&#10;$ postfix&#10;```&#10;'
[postqueue]: #postqueue '```&#10;postqueue&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 224'
[pr]: #pr '```&#10;$ pr&#10;```&#10;Convert a text file into a paginated, columnar version, with headers and page fills&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 84'
[printenv]: #printenv '```&#10;$ printenv&#10;```&#10;Display environment variables&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 331'
[printf]: #printf '```&#10;$ printf&#10;```&#10;Formatted printing using escape sequences&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 107'
[ps]: #ps '```&#10;$ ps&#10;```&#10;List processes that are running on the system&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 303'
[pstree]: #pstree '```&#10;$ pstree&#10;```&#10;Display a hierarchical list of processes in a tree format; handy for understanding how parent/child process relationships are setup&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 110'
[pushd]: #pushd '```&#10;$ pushd&#10;```&#10;Add `$PATH` to the directory state, or rotate it if none provided&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 108'
[pwd]: #pwd '```&#10;$ pwd&#10;```&#10;Display current working directory on STDOUT&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 108'
[pwd]: #pwd '```&#10;$ pwd&#10;```&#10;Display the current directory of the shell&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 54'
[qmail]: #qmail '```&#10;$ qmail&#10;```&#10;'
[quota]: #quota '```&#10;$ quota&#10;```&#10;Display quota limits on user or group&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 169'
[quotacheck]: #quotacheck '```&#10;$ quotacheck&#10;```&#10;Examine filesystems and compile quota databases&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 171'
[quotaoff]: #quotaoff '```&#10;$ quotaoff&#10;```&#10;Disable disk quotas on one or more filesystems&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 171'
[quotaon]: #quotaon '```&#10;$ quotaon&#10;```&#10;Enable previously configure disk quotas on one or more filesystems&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 170'
[read]: #read '```&#10;$ read&#10;```&#10;Read one line from STDIN and assign each word to the corresonding `$VAR`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 109'
[readarray]: #readarray '```&#10;$ readarray&#10;```&#10;Identical to `mapfile`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 111'
[readonly]: #readonly '```&#10;$ readonly&#10;```&#10;Prevent specified shell variables $VAR1, $VAR2 from being assigned new values, optionally assigning initial values $VAL1, $VAL2&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 111'
[rename]: #rename '```&#10;$ rename&#10;```&#10;Rename files using regex'
[renice]: #renice '```&#10;$ renice&#10;```&#10;Alter the nice number of a running process&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 122'
[repquota]: #repquota '```&#10;$ repquota&#10;```&#10;Display quotas for an entire filesystem&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 101'
[restorecon]: #restorecon '```&#10;$ restorecon&#10;```&#10;Reset default security context on a file or directory&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 207'
[return]: #return '```&#10;$ return&#10;```&#10;Use inside a function definition, exiting with status `$N`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 112'
[rfkill]: #rfkill '```&#10;$ rfkill&#10;```&#10;tool for enabling and disabling wireless devices'
[rm]: #rm '```&#10;$ rm&#10;```&#10;Delete one or more files from the filesystem&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 99'
[rmdir]: #rmdir '```&#10;$ rmdir&#10;```&#10;Delete empty directories&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 132'
[rmmod]: Kernel#rmmod '```&#10;$ rmmod&#10;```&#10;Remove modules from the running kernel.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 16'
[route]: #route '```&#10;$ route&#10;```&#10;Display or modify routing table&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 21'
[rpm]: #rpm '```&#10;$ rpm&#10;```&#10;Install, upgrade, and remove .rpm packages&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 78'
[rsync]: #rsync '```&#10;$ rsync&#10;```&#10;Copy files remotely; used in situations where only updated files are to be transferred in order to preserve bandwidth.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[rsync]: #rsync '```&#10;rsync&#10;```&#10;Copy files remotely; used in situations where only updated files are to be transferred in order to preserve bandwidth.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[rsyslogd]: #rsyslogd '```&#10;$ rsyslogd&#10;```&#10;Responsible for logging of application and system events&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 249'
[sar]: #sar '```&#10;$ sar&#10;```&#10;Displays the same information as `iostat`, but displayed as it occurs over time (typically at 10-minute intervals)&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 291'
[scp]: #scp '```&#10;$ scp&#10;```&#10;Copy files to and from remote systems via `ssh`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 130'
[sed]: #sed '```&#10;$ sed&#10;```&#10;"Stream editor", powerful filtering program found on nearly every Unix system.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 128'
[select]: #select '```&#10;$ select&#10;```&#10;&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 112'
[semanage]: #semanage '```&#10;$ semanage&#10;```&#10;Edit security contexts for files and ports&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 206'
[sendmail]: #sendmail '```&#10;$ sendmail&#10;```&#10;'
[sestatus]: #sestatus '```&#10;$ sestatus&#10;```&#10;Display status of SELinux&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 205'
[set]: #set '```&#10;$ set&#10;```&#10;Print values of all variables known to the current shell.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 113'
[setenforce]: #setenforce '```&#10;$ setenforce&#10;```&#10;Change SELinux mode&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 205'
[setfacl]: #setfacl '```&#10;$ setfacl&#10;```&#10;Create an ACL on a file or directory.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 199'
[setsebool]: #setsebool '```&#10;$ setsebool&#10;```&#10;Set an SELinux Boolean&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 206'
[setuid]: #setuid '```&#10;$ setuid&#10;```&#10;"set-user identification": permission bit which, if set on an executable file, will ensure that the file is granted access based on the owner of the file, rather than the use who is running it'
[sftp]: #sftp '```&#10;$ sftp&#10;```&#10;Securely transfer files over ssh&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 274'
[shift]: #shift '```&#10;$ shift&#10;```&#10;Shift positional arguments; intended for use in a loop.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 119'
[shopt]: #shopt '```&#10;$ shopt&#10;```&#10;Set or unset shell options.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 119'
[shuf]: #shuf '```&#10;$ shuf&#10;```&#10;Randomly permute input'
[sleep]: #sleep '```&#10;sleep $N&#10;```&#10;Wait `$N` seconds before executing another command'
[snap]: #snap '```&#10;snap&#10;```&#10;'
[sort]: #sort '```&#10;$ sort&#10;```&#10;Sort text data&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 124'
[source]: #source '```&#10;$ source&#10;```&#10;Execute a bash script as if the commands within it were executed directly on the command line&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 332'
[source]: #source '```&#10;$ source&#10;```&#10;Read and execute a file in the current shell&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 120'
[speaker-test]: Audio#speaker-test '```&#10;$ speaker-test&#10;```&#10;Generates a tone that can be used to test the speakers of a computer'
[split]: #split '```&#10;$ split $INFILE $OUTFILE&#10;```&#10;Split `$INFILE` into a specified number of line groups, named `$OUTFILE`aa, `$OUTFILE`ab, etc&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 86'
[ss]: #ss '```&#10;ss&#10;```&#10;Display socket information.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 25'
[ssh-add]: #ssh-add '```&#10;$ ssh-add&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 268'
[ssh-add]: #ssh-add '```&#10;ssh-add&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 268'
[ssh-agent]: #ssh-agent '```&#10;$ ssh-agent&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 268'
[ssh-agent]: #ssh-agent '```&#10;ssh-agent&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 268'
[ssh-keygen]: #ssh-keygen '```&#10;$ ssh-keygen&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 267'
[ssh-keygen]: #ssh-keygen '```&#10;ssh-keygen&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 267'
[ssh-keyscan]: #ssh-keyscan '```&#10;$ ssh-keyscan&#10;```&#10;'
[ssh-keyscan]: #ssh-keyscan '```&#10;ssh-keyscan&#10;```&#10;'
[ssh]: #ssh '```&#10;$ ssh&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 266'
[ssh]: #ssh '```&#10;ssh&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 266'
[sshfs]: #sshfs '```&#10;sshfs&#10;```&#10;'
[stat]: #stat '```&#10;$ stat&#10;```&#10;See inode information of a file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 135'
[strace]: #system-calls '```&#10;$ strace&#10;```&#10;debugging tool that displays a trace of all system calls made by a process&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[stty]: #stty '```&#10;$ stty&#10;```&#10;'
[stty]: #stty '```&#10;stty&#10;```&#10;'
[su]: #su '```&#10;$ su&#10;```&#10;Allow a user to shift user accounts&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 209'
[su]: #su '```&#10;su&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 254'
[sudo]: #sudo '```&#10;$ sudo&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 253'
[sudo]: #sudo '```&#10;sudo&#10;```&#10;Run commands as other users (typically as the root user).&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 209'
[sudoedit]: #sudoedit '```&#10;sudoedit&#10;```&#10;Edit a file using sudo&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 210'
[suspend]: #suspend '```&#10;$ suspend&#10;```&#10;Suspend the current shell, often used to stop an `su` command&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 120'
[sysbench]: #sysbench '```&#10;$ sysbench&#10;```&#10;Multi-threaded benchmark tool for database systems'
[syslogd]: #syslogd '```&#10;$ syslogd&#10;```&#10;Responsible for logging of application and system events&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 249'
[tac]: #tac '```&#10;$ tac&#10;```&#10;Print text files to STDOUT with lines in reverse order&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 87'
[tail]: #tail '```&#10;$ tail&#10;```&#10;Display the bottom part of text data.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 115'
[tar]: Archive#tar '```&#10;$ tar&#10;```&#10;Merge multiple files into a single file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 268'
[tcpdump]: #tcpdump '```&#10;$ tcpdump&#10;```&#10;Inspect IP packets (Wireshark is a GUI-based alternative)&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 282'
[tee]: #tee '```&#10;$ tee&#10;```&#10;Send output to both STDOUT and to a file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 122'
[tee]: #tee '```&#10;tee&#10;```&#10;Send STDOUT to the terminal and to a file&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 86'
[telnet]: #telnet '```&#10;telnet&#10;```&#10;Establish a connection to a host.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 380'
[test]: #test '```&#10;$ test&#10;```&#10;Evaluate a condition and exit with status 0 if true, or with a nonzero exit status if false.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 120'
[time]: #time '```&#10;$ time&#10;```&#10;Determine how long it takes to run a command&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 302'
[time]: #time '```&#10;$ time&#10;```&#10;Execute `$CMD` and print the total elapsed time, user time, and system time (in seconds). Similar to external `time` command, except that this builtin version can also time other builtin commands and all commands in a pipeline.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 124'
[timedatectl]: #timedatectl '```&#10;$ timedatectl&#10;```&#10;Display system clock&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 71'
[times]: #times '```&#10;$ times&#10;```&#10;Print accumulated user and system process times for the shell and the processes it has run&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 125'
[top]: #top '```&#10;$ top&#10;```&#10;Display continuously updated display of processes similar to `ps`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 112'
[touch]: #touch '```&#10;$ touch&#10;```&#10;Used to create empty files and to update modification and access timestamps of existing files.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 129'
[tr]: #tr '```&#10;$ tr&#10;```&#10;Translate characters from one set to another&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 123'
[tracepath6]: #tracepath6 '```&#10;tracepath6&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 246'
[tracepath]: #tracepath '```&#10;tracepath&#10;```&#10;Similar to `traceroute`, but with fewer options and no requirement for superuser privileges&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 287'
[traceroute]: #traceroute '```&#10;traceroute&#10;```&#10;Follow the path a packet takes between two hosts&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 285'
[trap]: #trap '```&#10;$ trap&#10;```&#10;Execute `$CMD` if any `$SIGNALS` are received&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 125'
[tree]: #tree '```&#10;$ tree&#10;```&#10;Display contents of directories in a tree-like format'
[true]: #true '```&#10;$ true&#10;```&#10;Built-in command that exits with a true return value&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 127'
[tshark]: #tshark '```&#10;tshark&#10;```&#10;Wireshark terminal interface&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 283'
[tty]: #tty '```&#10;$ tty&#10;```&#10;Determine terminal device file for current session&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 121'
[type]: #type '```&#10;$ type&#10;```&#10;Show whether each command name is an external command, a built-in command, an alias, shell keyword, or defined shell function&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 127'
[typeset]: #typeset '```&#10;$ typeset&#10;```&#10;Identical to `declare`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 128'
[tzconfig]: #tzconfig '```&#10;tzconfig&#10;```&#10;Set time zone by setting a symbolic link from /etc/localtime to a file in /usr/share/zoneinfo&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 330'
[tzselect]: #tzselect '```&#10;tzselect&#10;```&#10;Menu-based script that interactively determines appropriate value for `$TZ` environment variable&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 331'
[udevadm]: Kernel#udevadm '```&#10;$ udevadm&#10;```&#10;Load new rules into kernel memory, or verify they have taken effect, after changing a udev rule.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 181'
[ulimit]: #ulimit '```&#10;$ ulimit&#10;```&#10;Print value of one or more resource limits&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 128'
[ulimit]: #ulimit '```&#10;ulimit $USER&#10;```&#10;Display or set a account limits of `$USER`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 201'
[umask]: #umask '```&#10;$ umask&#10;```&#10;Set default permissions for files and directories&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 195'
[umask]: #umask '```&#10;$ umask&#10;```&#10;Set file creation mask to octal value `$MASK`, or display it if not provided.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 130'
[unalias]: #unalias '```&#10;$ unalias&#10;```&#10;Remove `$NAMES` from the alias list.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 130'
[unalias]: #unalias '```&#10;unalias&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 157'
[uname]: #uname '```&#10;$ uname&#10;```&#10;Print the current Unix system name&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 221'
[uncompress]: Archive#uncompress '```&#10;$ uncompress&#10;```&#10;Aliased to `gunzip` on Ubuntu&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 480'
[unexpand]: #unexpand '```&#10;$ unexpand&#10;```&#10;Convert spaces to tabs&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 89'
[uniq]: #uniq '```&#10;$ uniq $INPUT $OUTPUT&#10;```&#10;Write $INPUT to $OUTPUT, eliminating adjacent duplicate lines&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 89'
[unlink]: #unlink '```&#10;$ unlink&#10;```&#10;Does essentially what `rm` does, but in a subtly different way.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 135'
[unset]: #unset '```&#10;$ unset&#10;```&#10;Erase definitions of functions or variables listed in `$NAMES`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 130'
[until]: #until '```&#10;$ until&#10;```&#10;Until `$CONDITION` is met, do `$CMDS`&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 131'
[unxz]: Archive#unxz '```&#10;$ unxz&#10;```&#10;Decompress an archive created with `xz`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 270'
[unzip]: Archive#unzip '```&#10;$ unzip&#10;```&#10;Decompress a .zip archive'
[update-grub]: Boot#update-grub '```&#10;$ update-grub&#10;```&#10;Make changes take effect for a GRUB2 configuration change'
[updatedb]: #updatedb '```&#10;$ updatedb&#10;```&#10;Refresh (or create) the `slocate` database at /var/lib/slocate/slocate.db&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 202'
[uptime]: #uptime '```&#10;$ uptime&#10;```&#10;Display current time, how long the system has been running, how many users are currently logged on, and the system load averages for the past 1, 5, and 15 minutes&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 114'
[useradd]: #useradd '```&#10;useradd $USER&#10;```&#10;Create the account `$USER` according to system defaults and specified options.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 323'
[userdel]: #userdel '```&#10;userdel $USER&#10;```&#10;Delete an existing user account&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 324'
[usermod]: #usermod '```&#10;usermod&#10;```&#10;Modify a user account&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 94'
[visudo]: #visudo '```&#10;visudo&#10;```&#10;Safely edit the /etc/sudoers file'
[vmstat]: #vmstat '```&#10;$ vmstat&#10;```&#10;provides more detail than `free`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 293'
[vncpasswd]: #vncpasswd '```&#10;$ vncpasswd&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 561'
[vncviewer]: #vncviewer '```&#10;$ vncviewer&#10;```&#10;&#10;Eckert, Jason. _Linux+ Guide to Linux Certification_. Course Technology, 2012: 561'
[w]: #w '```&#10;w&#10;```&#10;Display output similar to that of `uptime` for all logged-in users&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 97'
[wait]: #wait '```&#10;$ wait&#10;```&#10;Pause until the specified `$JOB`, which can be a job number or PID, completes, or until all background jobs complete if not provided.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 131'
[wall]: #wall '```&#10;wall&#10;```&#10;Broadcast a message to all users who are currently logged in&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 16'
[watch]: #watch '```&#10;watch&#10;```&#10;Repeat a command at regular intervals and watch its changing output'
[wc]: #wc '```&#10;$ wc&#10;```&#10;Display number of lines, words, or characters of data.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 128'
[wget]: #wget '```&#10;$ wget&#10;```&#10;Noninteractive tool to download files from remote systems via HTTP, HTTPS, or FTP.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 89'
[whatis]: #whatis '```&#10;whatis&#10;```&#10;Look up one or more commands in the online manpages and display a brief description'
[where]: #where '```&#10;where&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 167'
[whereis]: #whereis '```&#10;$ whereis&#10;```&#10;Search for binary executables, source code, and manual pages in standard locations as well as the PATH and `$MANPATH`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 139'
[whereis]: #whereis '```&#10;whereis&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 147'
[which]: #which '```&#10;$ which $CMD&#10;```&#10;Determine the location of `$CMD` and display its full path&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 200'
[which]: #which '```&#10;which&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 147'
[while]: #while '```&#10;$ while&#10;```&#10;While `$CONDITION` is met, do `$CMDS`.&#10;Robbins, Arnold. _Bash Pocket Reference_. O\'Reilly: 2016.: 132'
[who]: #who '```&#10;who&#10;```&#10;Display currently users currently logged in&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 97'
[whoami]: #whoami '```&#10;whoami&#10;```&#10;Display effective user ID&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 96'
[whois]: #whois '```&#10;$ whois&#10;```&#10;Determine domain ownership&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 287'
[x]: #x '```&#10;$ x&#10;```&#10;Start the graphical interface from the command-line'
[xargs]: #xargs '```&#10;xargs $CMD&#10;```&#10;Execute `$CMD` followed by optional arguments.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 107'
[xdpyinfo]: #xdpyinfo '```&#10;$ xdpyinfo&#10;```&#10;Show detailed information about display'
[xfs]: #xfs '```&#10;$ xfs&#10;```&#10;X fonts server; small daemon that sends fonts to clients on both local and remote systems.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 307'
[xgettext]: #xgettext '```&#10;$ xgettext&#10;```&#10;Extract specially marked strings from C and C++ source files, placing them in a .po ("portable object" file for translation and compilation by `msgfmt`.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 234'
[xhost]: #xhost '```&#10;$ xhost&#10;```&#10;Set access controls to X server'
[xinetd]: #xinetd '```&#10;$ xinetd&#10;```&#10;Internet Super Daemon provided an alternate method of connecting to various outdated network services. Should be turned off nowadays.'
[xlsclients]: #xlsclients '```&#10;$ xlsclients&#10;```&#10;Determine what applications are running on the legacy X11 server provided with Wayland.'
[xmodmap]: #xmodmap '```&#10;$ xmodmap&#10;```&#10;Utility for modifying keymaps and pointer button mappings in X'
[xorg]: #xorg '```&#10;$ xorg&#10;```&#10;Full featured X server that was originally designed for UNIX and UNIX-like operating systems running on Intel x86 hardware'
[xrandr]: #xrandr '```&#10;$ xrandr&#10;```&#10;Set size, orientation, and reflection of video output'
[xset]: #xset '```&#10;$ xset&#10;```&#10;Set various user preference options of the display&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 307'
[xwininfo]: #xwininfo '```&#10;$ xwininfo&#10;```&#10;Utility that provides information about a clicked window, including dimensions, position, etc'
[xz]: Archive#xz '```&#10;$ xz&#10;```&#10;Compress or decompress archives using the LZMA and LZMA2 compression methods.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 270'
[yacc]: #yacc '```&#10;$ yacc&#10;```&#10;"yet another compiler-compiler", parser generator that converts a file containing a context-free LALR grmamar and converts it to tables for subsequent pasring, sending output to y.tab.c. Written between 1975 and 1978 by Stephen C. Johnson at Bell Labs.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 237'
[yay]: #yay '```&#10;$ yay&#10;```&#10;'
[yum]: #yum '```&#10;$ yum&#10;```&#10;Package manager for Red Hat systems&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 83'
[yumdownloader]: #yumdownloader '```&#10;$ yumdownloader&#10;```&#10;Download software packages without installing them&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 84'
[zcat]: Archive#zcat '```&#10;$ zcat&#10;```&#10;Uncompress one or more compressed files to STDOUT. On Linux, this program is the version related to `gzip`, which can decompress .Z and .gz files&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 238'
[zip]: Archive#zip '```&#10;$ zip&#10;```&#10;Merge multiple files into a single, compressed file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 271'
[zipcloak]: Archive#zipcloak '```&#10;$ zipcloak&#10;```&#10;Password protect and encrypt zip files, equivalent to `zip --encrypt` or `zip -e`.&#10;_Linux Pro Magazine_. Issue 231. Feb 2020.: 37'
[zipcmp]: Archive#zipcmp '```&#10;$ zipcmp $FILE $OTHER&#10;```&#10;Compare files in zip archives (no man page or help option available).&#10;_Linux Pro Magazine_. Issue 231. Feb 2020.: 37'
[zipdetails]: Archive#zipdetails '```&#10;$ zipdetails&#10;```&#10;'
[zipgrep]: Archive#zipgrep '```&#10;$ zipgrep&#10;```&#10;Search for patterns within a zip archive.&#10;_Linux Pro Magazine_. Issue 231. Feb 2020.: 37'
[zipinfo]: Archive#zipinfo '```&#10;$ zipinfo&#10;```&#10;Display the attributes of all the files in a zip archive, including permissions, name, date created, uncompressed and compressed file sizes, and percentage compression.&#10;_Linux Pro Magazine_. Issue 231. Feb 2020.: 38'
[zipnote]: Archive#zipnote '```&#10;$ zipnote&#10;```&#10;Read and edit comments in archives; particularly useful for changing filenames in an archive that start with "@home" in the comment&#10;_Linux Pro Magazine_. Issue 231. Feb 2020.: 38'
[zipsplit]: Archive#zipsplit '```&#10;$ zipsplit&#10;```&#10;Divide existing archives into smaller ones, creating an index file to help reassemble them.&#10;_Linux Pro Magazine_. Issue 231. Feb 2020.: 38'
[zypper]: #zypper '```&#10;$ zypper&#10;```&#10;Package manager for SUSE with a syntax similar to that of `yum`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 86'



**Distributions**
[Alpine ][Alpine Linux] 
[Arch ](#arch-linux) 
[CentOS][CentOS] 
[Clear ][Clear Linux] 
[CoreOS][Fedora CoreOS] 
[Fedora][Fedora] 
[GNOME](#gnome)
[KDE](#kde)
[Kali](Kali)
[Mac OS X](OS-X)
[WSL][WSL]
[Yocto][Yocto] 
**Archive**
[ar][ar] 
[bzcat][bzcat] 
[bzip2][bzip2] 
[bzless][bzless] 
[bzmore][bzmore] 
[compress][compress] 
[cpio][cpio] 
[dar][dar] 
[gunzip][gunzip] 
[gzcat][gzcat] 
[gzip][gzip] 
[tar][tar] 
[uncompress][uncompress] 
[unxz][unxz] 
[unzip][unzip] 
[xz][xz] 
[zcat][zcat] 
[zip][zip] 
[zipcloak][zipcloak] 
[zipcmp][zipcmp] 
[zipdetails][zipdetails] 
[zipgrep][zipgrep] 
[zipinfo][zipinfo] 
[zipnote][zipnote] 
[zipsplit][zipsplit]  
**Audio**
[alsamixer][alsamixer] 
[amixer][amixer] 
[speaker-test][speaker-test] 

**bash**
[bg][bg] 
[bind][bind] 
[break][break] 
[builtin][builtin]
[caller][caller]
[case][case]/[esac][esac]
[cd][cd]
[command][command]
[compgen][compgen]
[complete][complete]
[compopt][compopt]
[continue][continue]
[declare][declare]
[dirs][dirs]
[disown][disown]
[do][do]/[done][done]
[echo][echo]
[enable][enable]
[eval][eval]
[exec][exec]
[exit][exit]
[export][export]
[false][false]
[fc][fc]
[fg][fg]
[for][for]
[function][function]
[getopts][getopts]
[hash][hash]
[help][help]
[history][history]
[if][if]/[fi][fi]
[jobs][jobs]
[kill][kill]
[let][let]
[local][local]
[logout][logout]
[mapfile][mapfile]
[popd][popd]
[printf][printf]
[pushd][pushd]
[pwd][pwd]
[read][read]
[readarray][readarray]
[readonly][readonly]
[return][return]
[select][select]
[set][set]
[shift][shift]
[shopt][shopt]
[source][source]
[suspend][suspend]
[test][test]
[time][time]
[times][times]
[trap][trap]
[true][true]
[type][type]
[typeset][typeset]
[ulimit][ulimit]
[umask][umask]
[unalias][unalias]
[unset][unset]
[until][until]
[wait][wait]
[while][while] 

**Build tools**
[aclocal][aclocal] 
[as][as] 
[autoconf][autoconf] 
[autoheader][autoheader] 
[automake][automake] 
[autoreconf][autoreconf] 
[autoscan][autoscan] 
[autoupdate][autoupdate] 
[bison][bison] 
[cc][cc] 
[ctags][ctags] 
[etags][etags] 
[flex][flex] 
[g++][g++] 
[gcc][gcc] 
[gcore][gcore] 
[gdb][gdb] 
[gprof][gprof] 
[ldd][ldd] 
[lex][lex] 
[make][make] 
[xgettext][xgettext] 
[yacc][yacc] 

**Boot**
[grub-install][grub-install]
[grub-mkconfig][grub-mkconfig]
[grub2-editenv][grub2-editenv]
[update-grub][update-grub]
&bull;
[lilo][lilo]
**Shell environment**
[apropos][apropos] 
[env][env] 
[export][export] 
[history][history] 
[man][man] 
[nohup][nohup] 
[pwd][pwd] 
[sleep][sleep] 
[su][su] 
[sudo][sudo] 
[tee][tee] 
tmux
[unalias][unalias] 
[watch][watch] 
[whatis][whatis] 
[where][where] 
[whereis][whereis] 
[which][which] 
[xargs][xargs] 
**File commands**
[chattr][chattr] 
[chgrp][chgrp] 
[chmod][chmod] 
[chown][chown] 
[cksum][cksum] 
[cp][cp] 
[curl][curl] 
[dd][dd] 
[dirname][dirname] 
[dos2unix][dos2unix] 
[exif][exif] 
[fallocate][fallocate] 
[file][file] 
[find][find] 
[getfacl][getfacl] 
[install][install] 
[link][link] 
[ln][ln] 
[locate][locate] 
[ls][ls] 
[lsattr][lsattr] 
[lsof][lsof] 
[md5sum][md5sum] 
[mkdir][mkdir] 
[mktemp][mktemp] 
[mv][mv] 
[rename][rename] 
[rm][rm] 
[rmdir][rmdir] 
[rsync][rsync] 
[scp][scp] 
[setfacl][setfacl] 
[setuid][setuid] 
[stat][stat] 
[touch][touch] 
[tree][tree] 
[umask][umask] 
[unlink][unlink] 
[updatedb][updatedb] 
[whereis][whereis] 
[which][which] 
[ **Filters** ](Text)
[**awk**](awk)
[cat][cat]
[cmp][cmp]
[comm][comm]
[csplit][csplit]
[cut][cut]
[diff3][diff3]
[diff][diff]
[ed][ed]
[egrep][egrep]
[ex][ex]
[expand][expand]
[fgrep][fgrep]
[fmt][fmt]
[gettext][gettext]
[grep][grep]
[groff][groff]
[head][head]
[join][join]
[less][less]
[look][look]
[more][more]
[nl][nl]
[od][od]
[paste][paste]
[pr][pr]
[sed][sed]
[shuf][shuf]
[sort][sort]
[split][split]
[tac][tac]
[tail][tail]
[tee][tee]
[tr][tr]
[unexpand][unexpand]
[uniq][uniq]
[wc][wc] 
**[Hardware settings](#hw)**
bluetoothctl
[insmod][insmod]
[lsmod][lsmod]
lspci
lsusb
[modprobe][modprobe]
[rmmod][rmmod] 
**Information**
[ausearch][ausearch]
[bpftrace][bpftrace]
[df][df]
[du][du]
[free][free]
[glances][glances]
[hwclock][hwclock]
[loadaverage][loadaverage]
[logger][logger]
[logrotate][logrotate]
[lsb_release][lsb_release]
[man][man]
[mpstat][mpstat]
[nproc][nproc]
[ntpdate][ntpdate]
[printenv][printenv]
[rsyslogd][rsyslogd]
[sar][sar]
[sysbench][sysbench]
[syslogd][syslogd]
[time][time]
[timedatectl][timedatectl]
[tty][tty]
[uname][uname]
[uptime][uptime]
[vmstat][vmstat] 
[ **Init** ](Init)
_SystemD_
hostnamectl
[journalctl][journalctl]
localectl
loginctl
systemctl
systemd-delta
[timedatectl][timedatectl]
_Sysvinit_
chkconfig
init
runlevel
service
telinit
_Upstart_
initctl 
**[Kernel](Kernel)**
[dbus-monitor][dbus-monitor]
[depmod][depmod]
[dmesg][dmesg]
[dracut][dracut]
[insmod][insmod]
[journalctl][journalctl]
[ldconfig][ldconfig]
[lsmod][lsmod]
[mkinitrd][mkinitrd]
[modinfo][modinfo]
[modprobe][modprobe]
[rmmod][rmmod]
[udevadm][udevadm] 
[ **Mail** ](Mail)
[biff][biff] 
[mail][mail] 
[mailmerge][mailmerge] 
[mailq][mailq] 
[mailx][mailx] 
[makemap][makemap] 
[msmtp][msmtp] 
[newaliases][newaliases] 
[newaliases][newaliases] 
[postalias][postalias] 
[postfix][postfix] 
[postqueue][postqueue] 
[qmail][qmail] 
[sendmail][sendmail] 
_SMTP servers_
[exim][exim] 
[postfix][postfix] 
[qmail][qmail] 
[sendmail][sendmail] 
**[Network](#networking)** 
[bmon][bmon] 
[brctl][brctl] 
[curl][curl] 
[dig][dig] 
[ethtool][ethtool] 
[firewall-cmd][firewall-cmd] 
[host][host] 
[hping3][hping3] 
[ifconfig][ifconfig] 
[iftop][iftop] 
[ifup-wireless][ifup-wireless] 
[ip][ip] 
[iperf][iperf] 
[ipset][ipset] 
[iscsiadm][iscsiadm] 
[iw][iw] 
[iwconfig][iwconfig] 
[iwlist][iwlist] 
[kinit][kinit] 
[klist][klist] 
[mtr][mtr] 
[netcat][netcat] 
[netplan][netplan] 
[netstat][netstat] 
[nmap][nmap] 
[nmblookup][nmblookup] 
[nmcli][nmcli] 
[nmtui][nmtui] 
[nslookup][nslookup] 
[ping][ping] 
[rfkill][rfkill] 
[route][route] 
[sftp][sftp] 
[ss][ss] 
[ssh][ssh] 
[ssh-add][ssh-add] 
[ssh-agent][ssh-agent] 
[ssh-keygen][ssh-keygen] 
[ssh-keyscan][ssh-keyscan] 
[stty][stty] 
[tcpdump][tcpdump] 
[tracepath][tracepath] 
[tracepath6][tracepath6] 
[traceroute][traceroute] 
[tshark][tshark] 
[wget][wget] 
[whois][whois] 
[xinetd][xinetd] 
**Package managers**
[add-apt-repository][add-apt-repository] 
[alien][alien] 
[apt][apt] 
[apt-cache][apt-cache] 
[apt-get][apt-get] 
[apt-key][apt-key]
[brew][brew] 
[dnf][dnf] 
[dpkg][dpkg] 
[dpkg-reconfigure][dpkg-reconfigure] 
[dselect][dselect] 
[galliumos-repodist][galliumos-repodist]
[gem][gem] 
[pacman][pacman] 
[pip][pip] 
pydoc
[rpm][rpm] 
[snap][snap] 
[yay][yay] 
[yum][yum] 
[yumdownloader][yumdownloader] 
[zypper][zypper] 
**[Process control](Process-control)** 
[at][at] 
[atq][atq] 
[atrm][atrm] 
[bg][bg] 
[fg][fg] 
[jobs][jobs] 
[kill][kill] 
[killall][killall] 
[lsns][lsns] 
[nice][nice] 
[nohup][nohup] 
[pgrep][pgrep] 
[pidof][pidof] 
[pkill][pkill] 
[ps][ps] 
[pstree][pstree] 
[renice][renice] 
[strace][strace] 
[top][top] 
unshare 
**[Remote administration](#remote-administration)** 
[curl][curl] 
[ftp][ftp] 
[rsync][rsync] 
[ssh][ssh] 
[ssh-add][ssh-add] 
[ssh-agent][ssh-agent] 
[ssh-keygen][ssh-keygen] 
[ssh-keyscan][ssh-keyscan] 
[stty][stty] 
[telnet][telnet] 
[vncpasswd][vncpasswd] 
[vncviewer][vncviewer] 
[sshfs][sshfs] 
**[SELinux][SELinux]** 
[chcon][chcon]
[getenforce][getenforce]
[getsebool][getsebool]
[restorecon][restorecon]
[semanage][semanage]
[sestatus][sestatus]
[setenforce][setenforce]
[setsebool][setsebool] 
**System administration**
[adduser][adduser] 
[chage][chage] 
[chgrp][chgrp] 
[chmod][chmod] 
[date][date]
[edquota][edquota] 
[gpasswd][gpasswd] 
[groupadd][groupadd] 
[groupdel][groupdel] 
[groupmod][groupmod] 
[groups][groups] 
[last][last] 
[lastb][lastb] 
[passwd][passwd] 
[quota][quota] 
[quotacheck][quotacheck] 
[quotaoff][quotaoff] 
[quotaon][quotaon] 
[repquota][repquota] 
[su][su] 
[sudo][sudo] 
[sudoedit][sudoedit] 
[timedatectl][timedatectl] 
[tzconfig][tzconfig] 
[tzselect][tzselect] 
[ulimit][ulimit] 
[useradd][useradd] 
[userdel][userdel] 
[usermod][usermod] 
[visudo][visudo] 
[w][w] 
[wall][wall] 
[who][who] 
[whoami][whoami] 
**Utilities**
[git](git)
[tig](git#tig) 
**X windows system**
[cvt][cvt]
[x][x]
[xdpyinfo][xdpyinfo]
[xfs][xfs]
[xhost][xhost]
[xlsclients][xlsclients]
[xmodmap][xmodmap]
[xorg][xorg]
[xrandr][xrandr]
[xset][xset]
[xwininfo][xwininfo] 
