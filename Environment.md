[`apropos`][apropos] 
[`env`][env] 
[`export`][export] 
[`history`][history] 
[`man`][man] 
[`nohup`][nohup] 
[`pwd`][pwd] 
[`sleep`][sleep] 
[`su`][su] 
[`sudo`][sudo] 
[`tee`][tee] 
`tmux`
[`unalias`][unalias] 
[`watch`][watch] 
[`whatis`][whatis] 
[`where`][where] 
[`whereis`][whereis] 
[`which`][which] 
[`xargs`][xargs] 
#### `screen`
Share your screen session with another user
```sh
screen -x user/session
```
### `stty`
Return number of rows and columns of the terminal
```sh
stty size
```
#### `tmux`
---     | ---
Config  | `~/.tmux.conf`

Change prefix to vim-style `$KEYCOMBO` (`C-b` by default)
```sh
set-option -g prefix $KEYCOMBO
```
Name a new session
```sh
tmux new-session -s 'my rails project'
```
#### `tput`
Return width of current terminal window
```sh
tput cols 
```
Return height of current terminal window
```sh
tput lines
```
#### `watch`
Execute `$CMD` at periods of `$N` seconds, watching its output <sup>CLKF</sup>
```sh
watch $CMD -n $N
```
Check memory usage in megabytes (`-m`) every `5` seconds <sup>Enki</sup>
```sh
watch -n 5 free -m
```

