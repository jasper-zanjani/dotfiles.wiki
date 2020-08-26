[AppArmor]: # 'AppArmor&#10;MAC system developed by Canonical, supported by Debian and Ubuntu&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 87'
[Autotools]: # "GNU autotools is a collection of three packages: `autoconf`, `automake`, and `libtool`"
[ProcFs]: # 'ProcFs&#10;Special filesystem in Unix-like operating systems that presents information about processes and other system information in a hierarchical file-like structure, typically mapped to /proc at boot time.&#10;"procfs". _Wikipedia_.'
[SELinux]: #selinux 'SELinux&#10;MAC system developed by the NSA, well-supported on CentOS and Fedora and enabled by default on RHEL&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 85'
[syscall]: # 'system call (syscall)&#10;Service provided by the kernel that can be called from user mode which typically handles device access requests or other privileged operations.&#10;For most cases, making a syscall breaks down into 3 steps:&#10;  1. Marshall parameters - user mode puts the syscall parameters and number at locations defined by the ABI.&#10;  2. Special instruction - user mode uses a special processor instruction to transition to kernel mode for the syscall.&#10;  3. Handle the return - after the syscall is serviced, the kernel uses a special processor instruction to return to user mode and user mode checks the return value.&#10;"WSL System calls". _Windows Subsystem for Linux_. Microsoft.'
[SysFs]: # 'SysFs&#10;Pseudo file system provided by the Linux kernel that exports information about various kernel subsystems, hardware devices, and associated device drivers from the device model of the kernel to user space through virtual files.&#10;"sysfs". _Wikipedia_.'
[SystemD]: #init-systems "De facto standard init system for all major Linux distributions today"
[target]: #init-systems 'target&#10;systemd term for the operational modes that sysvinit calls "run levels"&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 43'
[TmpFs]: # 'TmpFs&#10;Temporary file storage paradigm implemented in many Unix-like operating systems. It is intended to appear as a mounted file system, but data is stored in volatile memory instead of a persistent storage device.&#10;"tmpfs". Wikipedia.'
[configure script]: # 'configure script&#10;Script that converts a Makefile.in template into a Makefile, responsible for preparing the software build, ensuring dependencies are available, such as a C compiler for C programs.&#10;Not typically built by hand but packaged by another program in the `autotools` suite, like `autoconf`, `automake`, etc. '
[unit]: #init-systems 'unit&#10;Any resource managed by SystemD, including targets and services.'


- [AppArmor][AppArmor]
- [Autotools][Autotools]
- [Configure script][configure script]
- [ProcFs][ProcFs] 
- [SELinux][SELinux]
- [syscall][syscall] 
- [SysFs][SysFs] 
- [SystemD][SystemD]
- [Target][target]
- [TmpFs][TmpFs] 
- [Unit][unit]

