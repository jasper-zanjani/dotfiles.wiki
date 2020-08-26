[`chcon`][chcon] 
[`getenforce`][getenforce] 
[`getsebool`][getsebool] 
`gpg`
[`restorecon`][restorecon] 
[`semanage`][semanage] 
[`sestatus`][sestatus] 
[`setenforce`][setenforce] 
[`setsebool`][setsebool] 

Display SELinux contexts for processes
```sh
ps auxZ
```
Display SELinux context for files
```sh
ls -Z
```
### `gpg`
Decrypt file
```sh
gpg file.txt
```
Export GPG public key
```sh
gpg --export --output ~/jdoe.pub
```
Import another person's public key
```sh
gpg --import jdoe.pub
```
List available GPG keys
```sh
gpg --list-key
```
Encrypt a file
```sh
gpg --encrypt -r jdoe@dplaptop.lab.itpro.tv ./file.txt
```
Sign {file} without encrypting it (produces file.asc)
```sh
gpg --clearsign file
```
Generate a key
```sh
gpg --generate-key
gpg --gen-key
```
Import another person's public key
```sh
gpg --import ~/jdoe.pub
```
Send keys to {keyserver}
```sh
gpg --send-keys keyIDs --keyserver keyserver
```
### `restorecon`
Restore security context default in the policy
```sh
restorecon -Rv website
```
### `sestatus`
Display status of SELinux
```sh
sestatus
```
### `setenforce`
Change SELinux mode
```sh
setenforce enforcing
setenforce 1
setenforce permissive
setenforce 0
setenforce disabled
```
### `semanage`
Amend policy to add a file context
```sh
semanage fcontext -a -t httpd_sys_content_t website
```
Add a port context
```sh
semanage port -a -t http_port_t -p tcp 8080
```
Display all ports with attached types
```sh
semanage port -l
```

