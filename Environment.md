[apropos]: #apropos '```&#10;$ apropos $KEYWORDS&#10;```&#10;Look up one or more `$KEYWORDS` in the online manpages (equivalent to `man -k`)'
[env]: #env '```&#10;$ env&#10;```&#10;Display the current environment, or set them to a new value if specified.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 75'
[export]: #export '```&#10;$ export&#10;```&#10;Convert an existing local variable to an environment vairable&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 53'
[history]: #history '```&#10;$ history&#10;```&#10;Display the contents of the history command list&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 57'
[man]: #man '```&#10;$ man&#10;```&#10;Discover additional information about a command&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 55'
[nohup]: #nohup '```&#10;$ nohup&#10;```&#10;Start a child process which will not end when the parent does.&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 92'
[pwd]: #pwd '```&#10;$ pwd&#10;```&#10;Display the current directory of the shell&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 54'
[sleep]: #sleep '```&#10;sleep $N&#10;```&#10;Wait `$N` seconds before executing another command'
[su]: #su '```&#10;su&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 254'
[sudo]: #sudo '```&#10;$ sudo&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 253'
[tee]: #tee '```&#10;tee&#10;```&#10;Send STDOUT to the terminal and to a file&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 86'
[unalias]: #unalias '```&#10;unalias&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 157'
[watch]: #watch '```&#10;watch&#10;```&#10;Repeat a command at regular intervals and watch its changing output'
[whatis]: #whatis '```&#10;whatis&#10;```&#10;Look up one or more commands in the online manpages and display a brief description'
[where]: #where '```&#10;where&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 167'
[whereis]: #whereis '```&#10;whereis&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 147'
[which]: #which '```&#10;which&#10;```&#10;&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 147'
[xargs]: #xargs '```&#10;xargs $CMD&#10;```&#10;Execute `$CMD` followed by optional arguments.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 107'

- [apropos][apropos] 
- [env][env] 
- [export][export] 
- [history][history] 
- [man][man] 
- [nohup][nohup] 
- [pwd][pwd] 
- [sleep][sleep] 
- [su][su] 
- [sudo][sudo] 
- [tee][tee] 
- tmux
- [unalias][unalias] 
- [watch][watch] 
- [whatis][whatis] 
- [where][where] 
- [whereis][whereis] 
- [which][which] 
- [xargs][xargs] 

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

