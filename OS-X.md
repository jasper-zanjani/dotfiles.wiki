Configure `iterm2` as a **Guake**-style dropdown terminal 
<sup>
[ref](https://superuser.com/questions/951393/pin-os-x-terminal-window-always-on-top-in-macos-yosemite) 
[ref](https://www.sharmaprakash.com.np/guake-like-dropdown-terminal-in-mac/#assign-hotkey) 
</sup>
#### `open`
Open path in Finder
```
open path
```
Open an application from Terminal
```
open -a /Applications/application.app
```
#### `screencapture`
Take a screenshot on Mac OS X [48](sources.md)

Option  | Effect
:---    | :---
`-c`    | send to clipboard
`-T $SECONDS` | take screenshot after `$SECONDS`
`-t $FORMAT`  | specify file `$FORMAT` (png by default)
`-x`    | take screenshot without shutter sound
