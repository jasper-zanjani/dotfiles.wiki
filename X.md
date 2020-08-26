[cvt]: #cvt '```&#10;$ cvt&#10;```&#10;&#10;Calculate VESA CVT mode lines'
[x]: #x '```&#10;$ x&#10;```&#10;Start the graphical interface from the command-line'
[xdpyinfo]: #xdpyinfo '```&#10;$ xdpyinfo&#10;```&#10;Show detailed information about display'
[xfs]: #xfs '```&#10;$ xfs&#10;```&#10;X fonts server; small daemon that sends fonts to clients on both local and remote systems.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 307'
[xhost]: #xhost '```&#10;$ xhost&#10;```&#10;Set access controls to X server'
[xlsclients]: #xlsclients '```&#10;$ xlsclients&#10;```&#10;Determine what applications are running on the legacy X11 server provided with Wayland.'
[xmodmap]: #xmodmap '```&#10;$ xmodmap&#10;```&#10;Utility for modifying keymaps and pointer button mappings in X'
[xorg]: #xorg '```&#10;$ xorg&#10;```&#10;Full featured X server that was originally designed for UNIX and UNIX-like operating systems running on Intel x86 hardware'
[xrandr]: #xrandr '```&#10;$ xrandr&#10;```&#10;Set size, orientation, and reflection of video output'
[xset]: #xset '```&#10;$ xset&#10;```&#10;Set various user preference options of the display&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 307'
[xwininfo]: #xwininfo '```&#10;$ xwininfo&#10;```&#10;Utility that provides information about a clicked window, including dimensions, position, etc'

- [cvt][cvt]
- [x][x]
- [xdpyinfo][xdpyinfo]
- [xfs][xfs]
- [xhost][xhost]
- [xlsclients][xlsclients]
- [xmodmap][xmodmap]
- [xorg][xorg]
- [xrandr][xrandr]
- [xset][xset]
- [xwininfo][xwininfo] 

### `X`
Test X11 with the config file automatically generated after `Xorg -configure`
```sh
X -config $HOME/xorg.conf.new
```
### `xhost`
Enable access control to X server
```sh
xhost -
```
Disable access control to X server, allowing clients from any host to connect (not unsafe if you use a firewall that allows only SSH)
```sh
xhost +
```
Add `$HOST` to list of authorized clients for X server
```sh
xhost +$HOST
```
Remove `$HOST` from list of authorized clients for X server
```sh
xhost -$HOST
```
Add `$USER` to ACL
```sh
xhost si:localuser:$USER
```
### `xmodmap`
Replacing Caps Lock with Escape
```
! Swap caps lock and escape
remove Lock = Caps_Lock
keysym Escape = Caps_Lock
keysym Caps_Lock = Escape
add Lock = Caps_Lock
```
### `Xorg`
Enable automatic configuration of X11 server
```sh
Xorg -configure
```
### `xrandr`
Change resolution of DisplayPort1 to 1920x1080
```sh
xrandr --output DP1 --mode 1920x1080
```
Disable VGA1 output
```sh
xrandr --output VGA1 --off
```
Display current state of the system
```sh
xrandr -q  --query
```
### `xset`
Dynamically add fonts [<sup>Haeder: 307</sup>][Haeder]
```ssh
xset fp+ /usr/local/fonts
```

