[dbus-monitor]: #dbus-monitor '```&#10;$ dbus-monitor&#10;```&#10;Monitor messages going through a D-Bus message bus'
[depmod]: #depmod '```&#10;$ depmod&#10;```&#10;Builds the modules.dep file, which contains module dependencies and is used by `modprobe` to determine which modules need to be loaded&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 15'
[dmesg]: #dmesg '```&#10;$ dmesg&#10;```&#10;Display in-memory copy of the kernel ring buffer&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 178'
[dracut]: #dracut '```&#10;$ dracut&#10;```&#10;Executed by `mkinitrd` but rarely used manually&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 8'
[insmod]: #insmod '```&#10;$ insmod&#10;```&#10;Insert a module into the running kernel&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 15'
[journalctl]: #journalctl '```&#10;$ journalctl&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 219'
[ldconfig]: #ldconfig '```&#10;$ ldconfig $LIBDIRS&#10;```&#10;Update the ld.so cache file with shared libraries specified on the command line in /usr/lib, /lib, directories found in /etc/ld.so.conf, and `$LIBDIRS`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 45'
[lsmod]: #lsmod '```&#10;$ lsmod&#10;```&#10;Display kernel modules that are loaded into memory&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 11'
[mkinitrd]: #mkinitrd '```&#10;$ mkinitrd&#10;```&#10;Creates initramfs file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 8'
[modinfo]: #modinfo '```&#10;$ modinfo&#10;```&#10;Display information about a module from its `module_object_file`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 17'
[modprobe]: #modprobe '```&#10;$ modprobe&#10;```&#10;Insert modules, like `insmod`. In fact, `modprobe` is a wrapper around `insmod` which provides additional functionality.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 18'
[rmmod]: #rmmod '```&#10;$ rmmod&#10;```&#10;Remove modules from the running kernel.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 16'
[udevadm]: #udevadm '```&#10;$ udevadm&#10;```&#10;Load new rules into kernel memory, or verify they have taken effect, after changing a udev rule.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 181'
[sysctl]: #sysctl "View and configure kernel parameters at runtime"

- [dbus-monitor][dbus-monitor]
- [depmod][depmod]
- [dmesg][dmesg]
- [dracut][dracut]
- [insmod][insmod]
- [journalctl][journalctl]
- [ldconfig][ldconfig]
- [lsmod][lsmod]
- [mkinitrd][mkinitrd]
- [modinfo][modinfo]
- [modprobe][modprobe]
- [rmmod][rmmod]
- [sysctl](#sysctl)
- [udevadm][udevadm] 

#### Syscalls
[chmod()]: #system-calls 'chmod&#10;change file access permissions&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[chown()]: #system-calls 'chown&#10;change file ownership&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[close()]: #system-calls 'close&#10;close a file&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[creat()]: #system-calls 'creat&#10;create a new file&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[exec()]: #system-calls 'exec&#10;overlay a program in memory with another&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[exit()]: #system-calls 'exit&#10;cause a process to exit&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[fork()]: #system-calls 'fork&#10;create a copy of a process&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[getpid()]: #system-calls 'getpid&#10;return the PID of the calling process&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[kill()]: #system-calls 'kill&#10;send a signal to a process&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[lseek()]: #system-calls 'lseek&#10;move to a position in the file&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[nice()]: #system-calls 'nice&#10;change the priority of a process&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[open()]: #system-calls 'open&#10;open an existing file&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[read()]: #system-calls 'read&#10;read a file&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[stat()]: #system-calls 'stat&#10;Get status information from an inode, such as the inode number, device on which it is located, owner and group information, and the size of the file&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[unlink()]: #system-calls 'unlink&#10;unlink a fie (delete a name reference to the inode)&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[wait()]: #system-calls 'wait&#10;cause the parent process to wait for the child to finish running before it resumes execution&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[write()]: #system-calls 'write&#10;write a file&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'

[`chmod()`][chmod()] 
[`chown()`][chown()] 
[`close()`][close()] 
[`creat()`][creat()] 
[`exec()`][exec()] 
[`exit()`][exit()] 
[`fork()`][fork()] 
[`getpid()`][getpid()] 
[`kill()`][kill()] 
[`lseek()`][lseek()] 
[`nice()`][nice()] 
[`open()`][open()] 
[`read()`][read()] 
[`stat()`][stat()] 
[`unlink()`][unlink()] 
[`wait()`][wait()] 
[`write()`][write()] 

#### `dmesg`
[dmesg -&#100;]:                #dmesg                         '```&#10;$ dmesg -d&#10;```&#10;Disable kernel messages from being sent to the console'
[dmesg -&#101;]:                #dmesg                         '```&#10;$ dmesg -e&#10;$ dmesg --reltime&#10;```&#10;Enable kernel messages being sent to the console; display time in local time'

<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`d`][dmesg -&#100;] [`e`][dmesg -&#101;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

#### `insmod`
[insmod -&#115;]:               #insmod                        '```&#10;$ insmod -s&#10;```&#10;Direct output to `syslog` instead of STDOUT&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 16'
[insmod -&#118;]:               #insmod                        '```&#10;$ insmod -v&#10;```&#10;Set verbose mode&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 16'

<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`s`][insmod -&#115;] <code>&nbsp;</code> <code>&nbsp;</code> [`v`][insmod -&#118;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

#### `ldconfig`
[ldconfig -&#80;]:              #ldconfig                      '```&#10;$ ldconfig -P&#10;```&#10;Display the contents of the current cache instead of recreating it&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 45'
[ldconfig -&#118;]:             #ldconfig                      '```&#10;$ ldconfig -v&#10;```&#10;Verbose output&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 45'
[ldconfig -&#99;]:              #ldconfig                      '```&#10;$ ldconfig -c&#10;```&#10;Change location of cache to be updated'
[ldconfig -&#112;]:             #ldconfig                      '```&#10;$ ldconfig -p&#10;```&#10;Print current directories and libraries in cache'
[ldconfig -&#118;]:             #ldconfig                      '```&#10;$ ldconfig -v&#10;```&#10;Display all shared libraries'

<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`c`][ldconfig -&#99;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`p`][ldconfig -&#112;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`v`][ldconfig -&#118;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

#### `lsmod`
[lsmod -&#104;]:                #lsmod                         '```&#10;$ lsmod -h&#10;$ lsmod --help&#10;```&#10;Display help information&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 13'
[lsmod -&#86;]:                 #lsmod                         '```&#10;$ lsmod -V&#10;$ lsmod --version&#10;```&#10;Display the version&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 13'

<code>&nbsp;</code>   <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`h`][lsmod -&#104;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`V`][lsmod -&#86;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

Display currently loaded modules. Output in three columns:
1. Module name
2. Module size (bytes)
3. Processes, filesystems, or other modules using the module

#### `modinfo`
[modinfo -&#97;]:               #modinfo                       '```&#10;$ modinfo -a&#10;```&#10;Display the author of the module&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 17'
[modinfo -&#100;]:              #modinfo                       '```&#10;$ modinfo -d&#10;```&#10;Display the description of the module&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 17'
[modinfo -&#112;]:              #modinfo                       '```&#10;$ modinfo -p&#10;```&#10;Display the typed parameters that a module supports&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 17'

<code>&nbsp;</code> [`a`][modinfo -&#97;] <code>&nbsp;</code> <code>&nbsp;</code> [`d`][modinfo -&#100;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`p`][modinfo -&#112;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

#### `modprobe`
[modprobe -&#97;]:              #modprobe                      '```&#10;$ modprobe -a&#10;```&#10;Load all modules&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 18'
[modprobe -&#99;]:              #modprobe                      '```&#10;$ modprobe -c&#10;$ modprobe --showconfig&#10;```&#10;Display a complete module configuration, including defaults and directives found in /etc/modules.conf&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 19'
[modprobe -&#108;]:             #modprobe                      '```&#10;$ modprobe -l&#10;```&#10;List modules&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 19'
[modprobe -&#114;]:             #modprobe                      '```&#10;$ modprobe -r&#10;$ modprobe --remove&#10;```&#10;Remove `$MODULE`, similar to `rmmod`.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 19'
[modprobe -&#115;]:             #modprobe                      '```&#10;$ modprobe -s&#10;```&#10;Direct output to `syslog` instead of STDOUT&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 19'
[modprobe -&#116;]:             #modprobe                      '```&#10;$ modprobe -t $MODULETYPE&#10;```&#10;Attempt to load multiple modules found in `$MODULETYPE` until a module success or all modules in `$MODULETYPE` are exhausted.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 19'
[modprobe -&#118;]:             #modprobe                      '```&#10;$ modprobe -v&#10;```&#10;Verbose output&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 19'
[modprobe -&#82;]:              #modprobe                      '```&#10;$ modprobe -R&#10;$ modprobe --resolve-alias&#10;```&#10;Display all modules that match an alias'
[modprobe --show-depends]:                    #modprobe                      '```&#10;$ modprobe --show-depends&#10;```&#10;Show dependencies of the kernel module'
[modprobe -&#113;]:             #modprobe                      '```&#10;$ modprobe -q&#10;```&#10;Quiet mode&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 3'

<code>&nbsp;</code>   [`a`][modprobe -&#97;] <code>&nbsp;</code> [`c`][modprobe -&#99;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`l`][modprobe -&#108;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`q`][modprobe -&#113;] [`r`][modprobe -&#114;] [`s`][modprobe -&#115;] [`t`][modprobe -&#116;] <code>&nbsp;</code> [`v`][modprobe -&#118;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`R`][modprobe -&#82;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

#### `rmmod`
[rmmod -&#97;]:                 #rmmod                         '```&#10;$ rmmod -a&#10;```&#10;Remove all unused modules&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 17'
[rmmod -&#115;]:                #rmmod                         '```&#10;$ rmmod -s&#10;```&#10;Direct output to `syslog` instead of STDOUT&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 17'
[rmmod -&#119;]:                #rmmod                         '```&#10;$ rmmod -w&#10;```&#10;Wait until a module is no longer in use before unloading'

<code>&nbsp;</code> [`a`][rmmod -&#97;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`s`][rmmod -&#115;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`w`][rmmod -&#119;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

#### `sysctl`
Also see 
- [Change IPv6 settings](Network#sysctl)

View and configure kernel parameters at runtime

Display current hostname as known to the kernel
```sh
sysctl -n kernel.hostname
```
