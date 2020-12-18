[at]: #at '```&#10;$ at&#10;```&#10;Schedule one or more commands to be executed at a specific time in the future.&#10;After specifying a future time on the command-line, the `at>` prompt appears, allowing you to specify a series of shell commands which can be terminated with Ctrl+D (EOF)&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 195'
[atq]: #atq '```&#10;$ atq&#10;```&#10;'
[atrm]: #atrm '```&#10;$ atrm&#10;```&#10;'
[bg]: #bg '```&#10;$ bg&#10;```&#10;Restart a suspended process in the background. Specify the number of the job according to the output of `jobs`, preceded by "%".&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 171'
[fg]: #fg '```&#10;$ fg $JOB&#10;```&#10;Place `$JOB` in the foreground&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 119'
[jobs]: #jobs '```&#10;$ jobs&#10;```&#10;List active jobs&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 119'
[kill]: #kill '```&#10;$ kill&#10;```&#10;Send signals to processes&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 116'
[killall]: #killall '```&#10;$ killall&#10;```&#10;Stop all processes of a given name&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 96'
[lsns]: #lsns '```&#10;$ lsns&#10;```&#10;List existing namespaces. Namespace with which PIDs can also be accessed'
[nice]: #nice '```&#10;$ nice&#10;```&#10;Assign a nice number to a new process at start time.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 120'
[nohup]: #nohup '```&#10;$ nohup&#10;```&#10;Run a command immune to hangups, with output to a non-TTY terminal.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 119'
[pgrep]: #pgrep '```&#10;$ pgrep&#10;```&#10;List PIDs associated with a program name, similar to `ps -e | grep`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 304'
[pidof]: #pidof '```&#10;$ pidof&#10;```&#10;Query system to discover the PID of any named application'
[pkill]: #pkill '```&#10;$ pkill&#10;```&#10;Kill a process by providing a process name, user name, or group name&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 305'
[ps]: #ps '```&#10;$ ps&#10;```&#10;List processes that are running on the system&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 303'
[pstree]: #pstree '```&#10;$ pstree&#10;```&#10;Display a hierarchical list of processes in a tree format; handy for understanding how parent/child process relationships are setup&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 110'
[renice]: #renice '```&#10;$ renice&#10;```&#10;Alter the nice number of a running process&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 122'
[strace]: #system-calls '```&#10;$ strace&#10;```&#10;debugging tool that displays a trace of all system calls made by a process&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 418'
[top]: #top '```&#10;$ top&#10;```&#10;Display continuously updated display of processes similar to `ps`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 112'

**[Process control](#process-control)** 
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

A **process** consists of an address space and a set of data structures within the kernel. An **address space** consists of a set of pages in memory allocated to the process. (ULSAH: 90)

A **thread** is an execution context within a process. (ULSAH: 91)


- a process runs in its own **user address space**, a protected space which can't be disturbed by other users
- all processes on a Linux system are child processes of a common parent: the `init` process which is executed by the kernel at boot time (PID 1)
- every Linux process inherits the environment (PATH variable, etc) and other attributes of its parent process

Every process has a parent; a process can **spawn** children in a process that is actually made of two separate system calls.
1. `FORK` copy process invoking it as `fork()`
2. `EXEC` parent then overwrites this copy with the program that has to be executed which replaces or **overlays** the text and data areas as `exec()` system call
3. `WAIT` parent waits for `SIGTERM` signal which the child will send upon completion `wait()` system call

4. **`TEXT SEGMENT`**: executable code
5. **`DATA SEGMENT`**: variables and arrays the program uses during execution
6. **`USER SEGMENT`**: process attributes
  - process ID (PID)
  - real user ID of user who created it (stored in /etc/passwd)
  - real group ID
  - priority

- Internal commands (`cd`, `echo`, etc. and variable assignments) do not spawn child processes
- Shell scripts are executed by spawning a sub-shell, which becomes the script's parent
- External commands are spawned as children of the parent as described above

#### Niceness
Priorities range from 0-19 in `csh` (10 is default); higher values run at lower priority
```sh
nice
```
View priorities of jobs
```sh
ps -l
```
Run `cmd` at a higher priority
```sh
nice -5 cmd &
```
#### Cgroups
**Control group (cgroups)** is a Linux kernel feature that isolates a collection of processes.
- allow you to allocate resources (CPU time, system memory, network bandwidth, or combinations thereof) among user-defined groups of processes
- like processes, cgroups are hierarchical and inherit attributes from parents, but they from separate trees branching off from `subsystems` (also: `resource controller`, or just `controller`), each of which represent a single system resouce 
  - `blkio` sets limits on input/output access from block devices
  - `cpu` which provides access to the CPU
  - many more...
- different from `namespaces`
  - good for limiting the resources available to a container
  - `systemd` uses cgroups
  - first heard about in Linux Unplugged 289, in the context of Fedora supporting v2 whereas most userspace applications support v1

Process IDs in the same **namespace** can have access to one another, whereas those in different namespaces cannot. Spawning a process in a new namespace prevents it from seeing the host's context, so an interactive shell like `zsh` spawned in its own namespace will report its PID as `1`, even though the host will assign its own PID. This is the concept behind [**containers**](../devops/README.md#containers). [[55](sources.md)]
### `nice`
Run `$CMD` at a nice value of (positive) 10
```sh
nice -10 $CMD
nice -n 10
nice $CMD
```
### `unshare`
Run a program in a namespace **unshared** from its parent process. [<sup>ref</sup>][https://opensource.com/article/19/10/namespaces-and-containers-linux]
```sh
sudo unshare --fork --pid --mount-proc zsh
```
