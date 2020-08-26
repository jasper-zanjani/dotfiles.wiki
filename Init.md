**SystemVinit** is a daemon process which was used by most distros until recently. 
Processes started serially and synchronously, wasting system resources; 
for years, a common hack was to run services in the background, simulating a sort of parallel processing.
**Upstart** was developed by Canonical for Ubuntu, but abandoned in 2014. 

**SystemD** was designed by a pair of Red Hat developers in 2010 to be a general purpose system manager.
It was intended to address multiple shortcomings with `sysvinit`.
It offers parallel execution, explicit dependencies between services, an escape from slow shell scripts, and per-daemon resource control and watchdogs.

SystemD introduces the concepts of [**Units**] which are subdivided into various unit types, each of which is associated with a filename extension.
<sup>[YouTube](https://youtu.be/NNgZXNQtil8 "We Need to Talk About Systemd: Boot Time Optimization for the New init daemon - Chris Simmonds, 2net") [Linode](https://www.linode.com/docs/quick-answers/linux-essentials/what-is-systemd/ "What is systemd?")</sup>

[Targets][target] (SystemD)   | Runlevels (System V Init)
---                 | ---
`poweroff.target`   | `0`
`rescue.target`     | `1`
`multi-user.target` | `3`
`graphical.target`  | `5`
`reboot.target`     | `6`
`emergency.target`  | `emergency`

SystemD searches for units from most specific to most general.
- `/usr/lib/systemd/system` default location where unit files are installed by packages
- `/run/systemd/system`: Runtime configuration
- `/etc/systemd/system` takes precedence over unit files located anywhere else

[**SystemD**][SystemD] components include:
- [`hostnamectl`][hostnamectl]
- [`journalctl`][journalctl]
- [`localectl`][localectl]
- [`loginctl`][loginctl]
- [`systemctl`][systemctl]
- [`systemd-delta`][systemd-delta]
- [`timedatectl`][timedatectl]

**Sysvinit**
`chkconfig`
`init`
`runlevel`
`service`
`telinit`

**Upstart**
`initctl`

##### `hostnamectl`
Permanently change hostname to `$HOSTNAME`
```sh
hostnamectl set-hostname $HOSTNAME
```
##### `journalctl`
Show current disk usage of all journal files
```sh
journalctl --disk-usage
```
Continuously update the display as new log entries are created
```sh
journalctl -f
```
Display output in reverse (newest entries first)
```sh
journalctl -r
```
##### `localectl`
Change locale to French
```sh
localectl set-locale LANG=fr_FR.utf8
```
##### `loginctl`
Control the systemd login manager
##### `systemctl`
[systemctl daemon-reload]:                 #systemctl                     '```&#10;$ systemctl daemon-reload&#10;```&#10;Reload unit files and systemd configuration&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl disable]:                       #systemctl                     '```&#10;$ systemctl disable $UNIT&#10;```&#10;Prevent `$UNIT` from activating at boot&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl enable]:                        #systemctl                     '```&#10;$ systemctl enable $UNIT&#10;```&#10;Enable `$UNIT` to activate it at boot&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl isolate]:                       #systemctl                     '```&#10;$ systemctl isolate $TARGET&#10;```&#10;Change operating mode to `$TARGET`&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl kill]:                          #systemctl                     '```&#10;$ systemctl kill $PATTERN&#10;```&#10;Send a signal to units matching `$PATTERN`&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl list-unit-files]:               #systemctl                     '```&#10;$ systemctl list-unit-files&#10;```&#10;&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl list-units]:                    #systemctl                     '```&#10;$ systemctl list-units $PATTERN&#10;```&#10;Show installed units; optionally matching `$PATTERN`&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl reboot]:                        #systemctl                     '```&#10;$ systemctl reboot&#10;```&#10;Reboot the computer&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl restart]:                       #systemctl                     '```&#10;$ systemctl restart $UNIT&#10;```&#10;Restart `$UNIT` immediately&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl start]:                         #systemctl                     '```&#10;$ systemctl start $UNIT&#10;```&#10;Activate `$UNIT` immediately&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl status]:                        #systemctl                     '```&#10;$ systemctl status $UNIT&#10;```&#10;Show status of `$UNIT` and recent log entries.&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl stop]:                          #systemctl                     '```&#10;$ systemctl stop $UNIT&#10;```&#10;Deactivate `$UNIT` immediately&#10;Nemeth, Evi. _Unix and Linux System Administration Handbook, 5th ed._: 47'
[systemctl mask]:                          #systemctl                     '```&#10;$ systemctl mask $UNIT&#10;```&#10;Prevent `$UNIT` from being started inadvertently by another process'
[systemctl set-default]:                   #systemctl                     '```&#10;$ systemctl set-default $TARGET&#10;```&#10;Configure system to boot to operating mode indicated by `$TARGET`'
[systemctl get-default]:                   #systemctl                     '```&#10;$ systemctl get-default&#10;```&#10;Display default operating mode'
[systemctl suspend]:                       #systemctl                     '```&#10;$ systemctl suspend&#10;```&#10;Suspend the system'

[`daemon-reload`][systemctl daemon-reload] 
[`disable`][systemctl disable] 
[`enable`][systemctl enable] 
[`get-default`][systemctl get-default] 
[`isolate`][systemctl isolate] 
[`kill`][systemctl kill] 
[`list-unit-files`][systemctl list-unit-files] 
[`list-units`][systemctl list-units] 
[`mask`][systemctl mask] 
[`reboot`][systemctl reboot] 
[`restart`][systemctl restart] 
[`set-default`][systemctl set-default] 
[`start`][systemctl start] 
[`status`][systemctl status] 
[`stop`][systemctl stop] 
[`suspend`][systemctl suspend] 

Configure iptables to start on boot and start it immediately
```sh
systemctl enable --now iptables
```
Disable `$SERVICE`, ensuring it does not run on boot
```sh
systemctl disable $SERVICE
```
Change signal type sent to process to be killed
```sh
systemctl kill -s
```
Equivalent to `chkconfig --list`
```sh
systemctl list-unit-files --type=service
```
Prevent firewalld from being started inadvertently by another process
```sh
systemctl mask firewalld
```
Restart `iptables.service`
```sh
systemctl restart iptables
```
Configure system to boot to a [GUI](#targets)
```sh
systemctl set-default graphical.target
```
Start `$SERVICE`
```sh
systemctl start $SERVICE
```
Check status of `$SERVICE`
```sh
systemctl status $SERVICE
sudo systemctl is-active $SERVICE
```
Terminate `$SERVICE`
```sh
systemctl stop $SERVICE
```
Stop `$SERVICE`
```sh
systemctl stop $SERVICE
```
Suspend the system
```sh
systemctl suspend
```
Change target to runlevel emergency
```sh
systemctl isolate emergency.target
```
##### `systemd-analyze`

##### `systemd-delta`
Show files that are overridden with systemd\
Display differences among files when they are overridden
```sh
systemd-delta --diff
```
##### `timedatectl`
##### `chkconfig`
Turn services on or off for runlevels
Without arguments, `chkconfig` defaults to runlevels 3 or 5:
```sh
chkconfig
```
Display all services and runlevels
```sh
chkconfig --list
```
Turn {daemon} on for runlevels 3 and 5
```sh
chkconfig --level 35 daemon on
```
Turn {daemon} off
```sh
chkconfig daemon off
chkconfig NetworkManager off
```
Turn {daemon} service on
```sh
chkconfig daemon on
```
##### `init`
Access different runlevels
```sh
init 
```
Switch to runlevel {n}
```sh
init n
init 6 # reboot
```
##### `runlevel`
Show runlevel for system
```sh
runlevel 
```
##### `service`
Restart network service 
```sh
service network restart
```
Check status of {daemon}
```sh
service daemon status
```
Stop {daemon}
```sh
service daemon stop
service mongodb stop
```
##### `telinit`
Refresh system after changes to `/etc/inittab`
```sh
telinit 
```
Cause operation to not send any notice to logged-on users
```sh
telinit--no-wall
```
##### `initctl`
Reload configuration files (on Upstart-controlled system)
```sh
initctl reload
```
