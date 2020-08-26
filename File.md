[chattr]: #chattr '```&#10;$ chattr&#10;```&#10;Change file attributes&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 311-312'
[chgrp]: #chgrp '```&#10;$ chgrp&#10;```&#10;Change the group of one or more files, which can be a group ID number or a group name (located in "/etc/group"). You must own the file or be a privileged user to succeed with the command.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 34'
[chmod]: #chmod '```&#10;$ chmod&#10;```&#10;Change the access mode of one or more files&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 35'
[chown]: #chown '```&#10;$ chown&#10;```&#10;Change the ownership of one or more files, which can be either a user ID number or a login name (located in "/etc/passwd")&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 37'
[cksum]: #cksum '```&#10;$ cksum&#10;```&#10;Calculate and print a CRC sum for each file. The CRC algorithm is based on the polynomial used for Ethernet packets&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 38'
[cp]: #cp '```&#10;$ cp $FILE $PATH&#10;```&#10;Copy `$FILE` to `$PATH`. If `$PATH` is an existing file, it is overwritten. If the input is a directory use `-r`.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 40'
[curl]: #curl '```&#10;$ curl&#10;```&#10;Retrieve files from the Internet, most often using FTP or HTTP (cf. `wget`)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 49'
[dd]: #dd '```&#10;$ dd&#10;```&#10;Perform multiple operations related to backing up data and creating files. One common use is to make a backup of an entire drive.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 269'
[dirname]: #dirname '```&#10;$ dirname $PATH&#10;```&#10;Strip filename from `$PATH` (cf. `basename`)'
[dos2unix]: #dos2unix '```&#10;$ dos2unix&#10;```&#10;Convert files using the DOS extended character set to their ISO standard counterparts&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 66'
[exif]: #exif '```&#10;$ exif&#10;```&#10;View image metadata, producing columnar output'
[fallocate]: #fallocate '```&#10;$ fallocate&#10;```&#10;Allocate and deallocate space to a file'
[file]: #file '```&#10;$ file&#10;```&#10;View image metadata'
[find]: #find '```&#10;$ find&#10;```&#10;Search recursively through directory trees for files or directories that match certain characters, either printing the file or directory or performing other operations on matches&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 96'
[getfacl]: #getfacl '```&#10;$ getfacl&#10;```&#10;Display the ACL of a file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 199'
[install]: #install '```&#10;$ install&#10;```&#10;Copy files while maintaining metadata'
[link]: #link '```&#10;$ link $FILE $OTHER&#10;```&#10;Create a link between two files, similar to `ln` but with no error checking'
[ln]: #ln '```&#10;$ ln&#10;```&#10;Create a link&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 132'
[locate]: #locate '```&#10;$ locate&#10;```&#10;Search for files based on a database that is typically created daily.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 138'
[ls]: #ls '```&#10;$ ls&#10;```&#10;List files in a directory&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[lsattr]: #lsattr '```&#10;$ lsattr&#10;```&#10;Display the attributes for a file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 311'
[lsof]: #lsof '```&#10;$ lsof&#10;```&#10;Display open files, open network ports, and network connections&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 303'
[md5sum]: #md5sum '```&#10;$ md5sum&#10;```&#10;Display MD5 checksum value for a file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 275'
[mkdir]: #mkdir '```&#10;$ mkdir&#10;```&#10;Create one or more directories&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 98'
[mktemp]: #mktemp '```&#10;$ mktemp&#10;```&#10;Create a temporary file or directory safely and print its name. These will not need to be manually cleaned up because they will be placed in the temporary directory /tmp'
[mv]: #mv '```&#10;$ mv&#10;```&#10;Move or rename files and directories&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 98'
[rename]: #rename '```&#10;$ rename&#10;```&#10;Rename files using regex'
[rm]: #rm '```&#10;$ rm&#10;```&#10;Delete one or more files from the filesystem&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 99'
[rmdir]: #rmdir '```&#10;$ rmdir&#10;```&#10;Delete empty directories&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 132'
[rsync]: #rsync '```&#10;$ rsync&#10;```&#10;Copy files remotely; used in situations where only updated files are to be transferred in order to preserve bandwidth.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[scp]: #scp '```&#10;$ scp&#10;```&#10;Copy files to and from remote systems via `ssh`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 130'
[setfacl]: #setfacl '```&#10;$ setfacl&#10;```&#10;Create an ACL on a file or directory.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 199'
[setuid]: #setuid '```&#10;$ setuid&#10;```&#10;"set-user identification": permission bit which, if set on an executable file, will ensure that the file is granted access based on the owner of the file, rather than the use who is running it'
[stat]: #stat '```&#10;$ stat&#10;```&#10;See inode information of a file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 135'
[touch]: #touch '```&#10;$ touch&#10;```&#10;Used to create empty files and to update modification and access timestamps of existing files.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 129'
[tree]: #tree '```&#10;$ tree&#10;```&#10;Display contents of directories in a tree-like format'
[umask]: #umask '```&#10;$ umask&#10;```&#10;Set default permissions for files and directories&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 195'
[unlink]: #unlink '```&#10;$ unlink&#10;```&#10;Does essentially what `rm` does, but in a subtly different way.&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 135'
[updatedb]: #updatedb '```&#10;$ updatedb&#10;```&#10;Refresh (or create) the `slocate` database at /var/lib/slocate/slocate.db&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 202'
[whereis]: #whereis '```&#10;$ whereis&#10;```&#10;Search for binary executables, source code, and manual pages in standard locations as well as the PATH and `$MANPATH`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 139'
[which]: #which '```&#10;$ which $CMD&#10;```&#10;Determine the location of `$CMD` and display its full path&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 200'

- [chattr][chattr] 
- [chgrp][chgrp] 
- [chmod][chmod] 
- [chown][chown] 
- [cksum][cksum] 
- [cp][cp] 
- [curl][curl] 
- [dd][dd] 
- [dirname][dirname] 
- [dos2unix][dos2unix] 
- [exif][exif] 
- [fallocate][fallocate] 
- [file][file] 
- [find][find] 
- [getfacl][getfacl] 
- [install][install] 
- [link][link] 
- [ln][ln] 
- [locate][locate] 
- [ls][ls] 
- [lsattr][lsattr] 
- [lsof][lsof] 
- [md5sum][md5sum] 
- [mkdir][mkdir] 
- [mktemp][mktemp] 
- [mv][mv] 
- [rename][rename] 
- [rm][rm] 
- [rmdir][rmdir] 
- [rsync][rsync] 
- [scp][scp] 
- [setfacl][setfacl] 
- [setuid][setuid] 
- [stat][stat] 
- [touch][touch] 
- [tree][tree] 
- [umask][umask] 
- [unlink][unlink] 
- [updatedb][updatedb] 
- [whereis][whereis] 
- [which][which] 

### `exif`
View image metadata. Unlike alternatives like `file` and ImageMagick's `identify`, `exif` produces columnar output [<sup>ref</sup>][31]
```sh
exif image.png 
```
### `fallocate`
Create a file size of 1 gigabyte
```sh
fallocate -l 1G $FILENAME  # gibibyte
fallocate -l 1GB $FILENAME # gigabyte
```
### `file`
View image metadata <sup>[ostechnix.com](https://www.ostechnix.com/how-to-view-image-metadata-on-linux/ "How to view image metadata")</sup>
```sh
file image.png # => file type, dimensions, color depth
```
### `find`
Search for files in a directory hierarchy
Find all files in {$PATH} that are owned by {user}
```sh
find $PATH -user username
```
Find recently modified files/folders
There are 3 timestamps associated with files in Linux <sup>[2daygeek.com](https://www.2daygeek.com/check-find-recently-modified-files-folders-linux/ "How to find recently modified files/folders in Linux")</sup>
- `atime` "access time": last time file was accessed by a command or application
- `mtime` "modify time": last time file's contents were modified
- `ctime` "change time": last time file's attribute was modified 

Numerical arguments can be specified in 3 ways:
- `+n` greater than {n} days ago
- `-n` less than {n} days ago
- `n` exactly {n} days ago
```sh
find $PATH -type f -mtime +120 -ls # Find only files that were modified more than 120 days ago
find $PATH -type f -mtime -15 -ls # Modified less than 15 days ago
find $PATH -type f -mtime 10 -ls # Modified exactly 10 days ago

# Find files modified over the past day
find $PATH -type f -newermt "1 day ago" -ls
find $PATH -type f -newermt "-24 hours" -ls
find $PATH -type f -newermt "yesterday" -ls

find $PATH -type f -ctime -1 -ls # Find files created today
```
### `install`
Copy files while maintaining various metadata, including timestamp, owner, etc. [[9](sources.md)]

Copy a file while preserving timestamp. The copy will have the `install` default of `755`, but the original's `mtime` is maintained:
```sh
install --preserve-timestamp example/foo .
```
Copy a file, setting permissions, owner, and group
```sh
install --preserve-timestamp --owner=jdoe --group=sudoers --mode=753
```
### `ls`
[ls -&#97;]:                    #ls                            '```&#10;$ ls -a&#10;$ ls --all&#10;```&#10;List all files, including hidden files&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[ls -&#100;]:                   #ls                            '```&#10;$ ls -d&#10;$ ls --directory&#10;```&#10;List directory name, not its contents&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[ls -&#70;]:                    #ls                            '```&#10;$ ls -F&#10;$ ls --classify&#10;```&#10;Append a character to the end of the file to indicate its type. These characters include:&#10;  - `*`: executable file&#10;  - `/`: directory&#10;  - `@`: symbolic link&#10;&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[ls -&#104;]:                   #ls                            '```&#10;$ ls -h&#10;```&#10;Human-readable output&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[ls -&#105;]:                   #ls                            '```&#10;$ ls -i&#10;```&#10;Display inode value of each file&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[ls -&#108;]:                   #ls                            '```&#10;$ ls -l&#10;```&#10;Display a long listing&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[ls -&#114;]:                   #ls                            '```&#10;$ ls -r&#10;```&#10;Reverse the output order of the file listing&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[ls -&#83;]:                    #ls                            '```&#10;$ ls -S&#10;```&#10;sort by file size&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[ls -&#116;]:                   #ls                            '```&#10;$ ls -t&#10;```&#10;sort by modification time (newest first)&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 131'
[ls -&#90;]:                    #ls                            '```&#10;$ ls -Z&#10;```&#10;Display SELinux context for files'
[ls -&#65;]:                    #ls                            '```&#10;$ ls -A&#10;$ ls --almost-all&#10;```&#10;Like `-a`, but exclude `.` and `..`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 129'
[ls -&#98;]:                    #ls                            '```&#10;$ ls -b&#10;$ ls --escape&#10;```&#10;Show nonprinting characters in octal&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 129'
[ls -&#99;]:                    #ls                            '```&#10;$ ls -c&#10;$ ls --time-ctime&#10;```&#10;List files by inode modification time&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 129'
[ls -&#67;]:                    #ls                            '```&#10;$ ls -C&#10;$ ls --format=vertical&#10;```&#10;List files in columns&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 129'
[ls -&#102;]:                   #ls                            '```&#10;$ ls -f&#10;```&#10;Interpret each `name` as a directory (files are ignored)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 130'

<code>&nbsp;</code>   [`a`][ls -&#97;] <code>&nbsp;</code> <code>&nbsp;</code> [`d`][ls -&#100;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`h`][ls -&#104;] [`i`][ls -&#105;] <code>&nbsp;</code> <code>&nbsp;</code> [`l`][ls -&#108;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`r`][ls -&#114;] <code>&nbsp;</code> [`t`][ls -&#116;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`F`][ls -&#70;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`S`][ls -&#83;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`Z`][ls -&#90;] 

### `lsof`
Display open files, open network ports, and network connections [[23](sources.md)]

Option  | Effect
:---    | :---
`-i`    | display network connections
`-n`    | prevent the conversion of IP addresses to hostnames
`-P`    | prevent the conversion of port numbers to port names

Show open network connections
```sh
sudo lsof -Pni
```
### `mkdir`
Quickly create multiple directories using brace expansion
```sh
mkdir -p ~/my-app/{bin,lib,log}
```
Create new directory {dirname} along with all of the parents in its pathname, if they do not exist
```sh
mkdir -p dirname
mkdir --parents dirname
```
### `rename`
`rename` uses regular expressions <sup>[Network World][https://www.networkworld.com/article/3433865/how-to-rename-a-group-of-files-on-linux.html#tk.rss_linux]</sup>

Option  | POSIX option            | Effect
:---    | :---                    | :---
`-n`    | `--nono`                | dry-run: describe the changes the command would make, without actually doing them

Rename multiple files
```sh
# Renaming file.old to file.new
rename 's/old/new/' this.old

# Use globbing to rename all matching files
rename 's/old/new/' *.old
rename 's/report/review/' *

# Change all uppercase letters to lowercase
rename 'y/A-Z/a-z/' *
```
### `rsync`
[rsync -&#116;]: #rsync '```&#10;$ rsync -t&#10;```&#10;Preserve original modification timestamp&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 132'
[rsync -&#118;]: #rsync '```&#10;$ rsync -v&#10;$ rsync --verbose&#10;```&#10;Verbose output&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 132'
[rsync -&#114;]: #rsync '```&#10;$ rsync -r&#10;```&#10;Recursive (transfer entire directory)&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 132'
[rsync -&#108;]: #rsync '```&#10;$ rsync -l&#10;```&#10;Maintain symbolic links&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 132'
[rsync -&#112;]: #rsync '```&#10;$ rsync -p&#10;```&#10;Preserve original permissions&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 132'
[rsync -&#97;]: #rsync '```&#10;$ rsync -a&#10;$ rsync --archive&#10;```&#10;Copy recursively, preserving group, owner, modification times, and device-files (if super-user) (equivalent to `-rptlgoD`)'
[rsync -&#98;]: #rsync '```&#10;$ rsync -b&#10;```&#10;Create a backup of every file transferred'
[rsync -&#101;]: #rsync '```&#10;$ rsync -e&#10;$ rsync --rsh&#10;```&#10;Specify remote shell to use'
[rsync -&#103;]: #rsync '```&#10;$ rsync -g&#10;$ rsync --group&#10;```&#10;Preserve group'
[rsync -&#111;]: #rsync '```&#10;$ rsync -o&#10;$ rsync --owner&#10;```&#10;Preserve owner'
[rsync --delete]: #rsync '```&#10;$ rsync --delete&#10;```&#10;Remove files and folders that are not in the sender system'
[rsync --exclude]: #rsync '```&#10;$ rsync --exclude&#10;```&#10;Exclude files (accepts globbing)'
[rsync --include]: #rsync '```&#10;$ rsync --include&#10;```&#10;Specify specific files (accepts globbing)'
[rsync --progress]: #rsync '```&#10;$ rsync --progress&#10;```&#10;Display a progress bar'
[rsync --remove-source-files]: #rsync '```&#10;$ rsync --remove-source-files&#10;```&#10;Remove original files after synchronization'
[rsync -&#122;]: #rsync '```&#10;$ rsync -z&#10;$ rsync --compress&#10;```&#10;Compress file data during the transfer'

<code>&nbsp;</code> [`a`][rsync -&#97;] [`b`][rsync -&#98;] <code>&nbsp;</code> <code>&nbsp;</code> [`e`][rsync -&#101;] <code>&nbsp;</code> [`g`][rsync -&#103;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`l`][rsync -&#108;] <code>&nbsp;</code> <code>&nbsp;</code> [`o`][rsync -&#111;] [`p`][rsync -&#112;] <code>&nbsp;</code> [`r`][rsync -&#114;] <code>&nbsp;</code> [`t`][rsync -&#116;] <code>&nbsp;</code> [`v`][rsync -&#118;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`z`][rsync -&#122;] 

[https://www.2daygeek.com/linux-rsync-command-local-remote-file-synchronization/]: https://www.2daygeek.com/linux-rsync-command-local-remote-file-synchronization/ "rsync (Remote Sync) command examples and usage"

Copy `$FILE` locally <sup>[2daygeek.com][https://www.2daygeek.com/linux-rsync-command-local-remote-file-synchronization/]</sup>
```sh
rsync -zvr $FILE $PATH
```
Copy `$FILE` to `$PATH` on remote `$HOST`
```sh
rsync $FILE $HOST:$PATH
```
Copy $FILE from $HOST to local $PATH
```sh
rsync $HOST:$FILE $PATH
```
Copy `$DIR` recursively <sup>[2daygeek.com][https://www.2daygeek.com/linux-rsync-command-local-remote-file-synchronization/]</sup>
```sh
rsync -zvr $DIR $PATH
rsync -avz $DIR $PATH
```
Copy to remote systems over SSH <sup>[2daygeek.com][https://www.2daygeek.com/linux-rsync-command-local-remote-file-synchronization/]</sup>
```sh
rsync -zvre ssh $DIR $HOST:$REMOTEPATH
rsync -avze ssh $DIR $HOST:$REMOTEPATH
```
Synchronize only specific file type <sup>[2daygeek.com][https://www.2daygeek.com/linux-rsync-command-local-remote-file-synchronization/]</sup>
```sh
rsync -zvre ssh --include '*.php' --exclude '*' $PATH
```
### `setfacl`
Set file access control list

Option  | POSIX option  | Description
:---    | :---          | :---
`-b`    | `--remove-all` | remove all extended ACL entries, retaining the base ACL entries of the owner, group, and others
`-k`    | `--remove-default` | remove the Default ACL
`-m`    | `--modify` | modify ACL of a directory
`-M`    | `--modify-file` | modify ACL of a file
`-s`    |               | overwrite or **s**et
`-x`    | `--remove` | remove ACL entries from a directory
`-X`    | `--remove-file` | remove ACL entries from a file

Grant user {lisa} right to read {file}
```sh
setfacl -m u:lisa:r file
```
Remove named group {staff} from {file}'s ACL
```sh
setfacl -x g:staff file
```
Modify file access control list for {file} to revoke write access from all groups and all named users
```sh
setfacl -m m::rx file
```
Grant read access to **o**ther users
```sh
setfacl -m o::rwx file4.txt
```
Add user {zach} to list of users of file4.txt
```sh
setfacl -m u:zach:rw file4.txt
```
### `shred`
Write random data to an unmounted disk for {n} passes
```sh
shred --iterations=n
```
### `touch`
<sup>[Network World](https://www.networkworld.com/article/3435279/unix-as-a-second-language-the-touch-command.html#tk.rss_linux "networkworld.com: \"Unix as a Second Language: The touch command\"")</sup>

### `tree`
Display contents of directories in a tree-like format <sup>[tecmint.com]</sup>(https://www.tecmint.com/linux-tree-command-examples/ "tecmint.com: \"Linux tree command usage examples for beginners\"")

Option  | Effect
:---    | :---
`-a`    | all files
`-d`    | display directories only
`-f`    | display full path prefix for each file
`-g`    | display group name or GID for each file
`-p`    | display permissions, similar to `ls -l`
`-u`    | display username or UID
`-L $N` | limit to `$N` maximum depth
`-I $PATTERN` | suppress files matching `$PATTERN`
`-P $PATTERN` | display only files matching `$PATTERN`
`--prune`     | suppress empty directories
