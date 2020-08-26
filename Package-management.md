[add-apt-repository]: #add-apt-repository '```&#10;$ add-apt-repository&#10;```&#10;'
[alien]: #alien '```&#10;$ alien&#10;```&#10;Convert between or install package types native to other distributions, including Red Hat .rpm, Stampede .slp, Slackware .tgz, and generic .tar.gz files.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 52'
[apt]: #apt '```&#10;$ apt&#10;```&#10;'
[apt-cache]: #apt-cache '```&#10;$ apt-cache&#10;```&#10;Display package information regarding the package cache&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 81'
[apt-get]: #apt-get '```&#10;$ apt-get&#10;```&#10;Part of the Advanced Package Tool (APT) management system.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 50'
[apt-key]: #apt-key '```&#10;$ apt-key&#10;```&#10;Manage the list of keys used by apt for authentication.'
[brew]: #brew '```&#10;$ brew&#10;```&#10;'
[dnf]: #dnf '```&#10;$ dnf&#10;```&#10;Package manager for Red Hat systems that supercedes `yum`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 86'
[dpkg]: #dpkg '```&#10;$ dpkg&#10;```&#10;Manage local Debian packages&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 39'
[dpkg-reconfigure]: #dpkg-reconfigure '```&#10;$ dpkg-reconfigure&#10;```&#10;Run the configuration script that is typically installed as part of the installation process.&#10;Rothwell, William. _CompTIA Linux+/LPIC-1 Portable Command guide_.: 39'
[dselect]: #dselect '```&#10;$ dselect&#10;```&#10;Interactive, menu-driven frontend tool for `dpkg`, usually invoked without parameters. It allows you to interactively manage packages by selecting them for installation, removal, configuration, etc.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 51'
[galliumos-repodist]: #galliumos-repodist '```&#10;$ galliumos-repodist&#10;```&#10;Display all available GalliumOS repository distributions, along with their current configuration status for your machine.'
[gem]: #gem '```&#10;$ gem&#10;```&#10;'
[pacman]: #pacman '```&#10;$ pacman&#10;```&#10;'
[pip]: #pip '```&#10;$ pip&#10;```&#10;'
[rpm]: #rpm '```&#10;$ rpm&#10;```&#10;Install, upgrade, and remove .rpm packages&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 78'
[snap]: #snap '```&#10;snap&#10;```&#10;'
[yay]: #yay '```&#10;$ yay&#10;```&#10;'
[yum]: #yum '```&#10;$ yum&#10;```&#10;Package manager for Red Hat systems&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 83'
[yumdownloader]: #yumdownloader '```&#10;$ yumdownloader&#10;```&#10;Download software packages without installing them&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 84'
[zypper]: #zypper '```&#10;$ zypper&#10;```&#10;Package manager for SUSE with a syntax similar to that of `yum`&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 86'

- [add-apt-repository][add-apt-repository] 
- [alien][alien] 
- [apt][apt] 
- [apt-cache][apt-cache] 
- [apt-get][apt-get] 
- [apt-key][apt-key]
- [brew][brew] 
- [dnf][dnf] 
- [dpkg][dpkg] 
- [dpkg-reconfigure][dpkg-reconfigure] 
- [dselect][dselect] 
- [galliumos-repodist][galliumos-repodist]
- [gem][gem] 
- [pacman][pacman] 
- [pip][pip] 
- pydoc
- [rpm][rpm] 
- [snap][snap] 
- [yay][yay] 
- [yum][yum] 
- [yumdownloader][yumdownloader] 
- [zypper][zypper] 


### `alien`
<!-- `alien` options -->
[alien -&#105;]:                #alien                         '```&#10;$ alien -&#105;&#10;```&#10;Automatically install the output package and remove the converted package file'
[alien -&#114;]:                #alien                         '```&#10;$ alien -&#114;&#10;```&#10;Convert package to RPM format'
[alien -&#116;]:                #alien                         '```&#10;$ alien -&#116;&#10;```&#10;Convert package to a `gzip` tar archive'

[`i`][alien -&#105;] [`r`][alien -&#114;] [`t`][alien -&#116;]  

### `apt`
<!-- `apt` commands -->
[apt dist-upgrade]:             #apt                 '```&#10;$ apt dist-upgrade&#10;```&#10;Upgrade distribution'
[apt install]:                  #apt                 '```&#10;$ apt install $PACKAGE&#10;```&#10;Install `$PACKAGE`'
[apt list]:                     #apt                 '```&#10;$ apt list $PATTERN&#10;```&#10;Search for packages matching `$PATTERN`'
[apt remove]:                   #apt                 '```&#10;$ apt remove $PACKAGE&#10;```&#10;Remove `$PACKAGE'
[apt update]:                   #apt                 '```&#10;$ apt update&#10;```&#10;Update package database'
[apt upgrade]:                  #apt                 '```&#10;$ apt upgrade&#10;```&#10;Upgrade all packages'


[`dist-upgrade`][apt dist-upgrade] [`install`][apt install] [`list`][apt list] [`remove`][apt remove] [`update`][apt update] [`upgrade`][apt upgrade] 

### `apt-cache`

<!-- `apt-cache` commands -->
[apt-cache dump]:               #apt-cache           '```&#10;$ apt-cache dump&#10;```&#10;Display basic information about each available package and its dependencies'
[apt-cache search]:             #apt-cache           '```&#10;$ apt-cache search&#10;```&#10;Display all packages with the search term listed in the package name or description'
[apt-cache showpkg]:            #apt-cache           '```&#10;$ apt-cache showpkg&#10;```&#10;Display information about a package'
[apt-cache stats]:              #apt-cache           '```&#10;$ apt-cache stats&#10;```&#10;Display statistics about the package cache'
[apt-cache showsrc]:            #apt-cache           '```&#10;$ apt-cache showsrc&#10;```&#10;Display information about a source package'
[apt-cache depends]:            #apt-cache           '```&#10;$ apt-cache depends&#10;```&#10;Display dependencies of a package'
[apt-cache rdepends]:           #apt-cache           '```&#10;$ apt-cache rdepends&#10;```&#10;Display reverse dependencies of a package, i.e. what packages for which this package is a dependency.'


[`depends`][apt-cache depends] [`dump`][apt-cache dump] [`rdepends`][apt-cache rdepends] [`search`][apt-cache search] [`showpkg`][apt-cache showpkg] [`showsrc`][apt-cache showsrc] [`stats`][apt-cache stats] 

Display package information regarding package cache

### apt-key
Add key specified by apt in error message <sup>[itsfoss.com](https://itsfoss.com/solve-gpg-error-signatures-verified-ubuntu/ "How to fix \"The following signatures couldn't be verified\" error in Ubuntu")</sup>
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 68980A0EA10B4DE8
### `add-apt-repository`
Add a repository
```sh
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
add-apt-repository "deb http://security.ubuntu.com/ubuntu trusty-security main universe"
```
Convert Ubuntu to Regolith Linux [<sup>LPM 231</sup>][LPM 231 Regolith Linux]
```sh
add-apt-repository -y ppa:kgilmer/regolith-stable
apt updatelib
apt install regolith-desktop
```
### `apt-key`
Add a public GPG key to keyring
```sh
# Google Cloud SDK
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

# Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
Install key from Mono
```sh
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
```
### `dnf`
View all `dnf` commands
```sh
dnf history
```
View all packages installed by user
```sh
dnf history userinstalled
```
Display information about a **package group** [<sup>ref</sup>][https://docs.fedoraproject.org/en-US/quick-docs/getting-started-with-virtualization/]
```sh
dnf groupinfo virtualization
```
Install a package group [<sup>ref</sup>][https://docs.fedoraproject.org/en-US/quick-docs/getting-started-with-virtualization/]
```sh
dnf install @virtualization
```
Install a package group, including optional packages [<sup>ref</sup>][https://docs.fedoraproject.org/en-US/quick-docs/getting-started-with-virtualization/]
```sh
dnf group install --with-optional virtualization
```
### `dpkg`
<!-- `dpkg` options -->
[dpkg -&#67;]:                  #dpkg                          '```&#10;$ dpkg -C&#10;$ dpkg --audit&#10;```&#10;Check for broken packages'
[dpkg -&#69;]:                  #dpkg                          '```&#10;$ dpkg -E&#10;```&#10;Do not overwrite a previously installed package of the same version&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 47'
[dpkg -&#71;]:                  #dpkg                          '```&#10;$ dpkg -G&#10;```&#10;Do not overwrite a previously installed package with an older version of that same package&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 47'
[dpkg -&#73;]:                  #dpkg                          '```&#10;$ dpkg -I $PACKAGE&#10;$ dpkg --info $PACKAGE&#10;```&#10;Show information about `$PACKAGE`'
[dpkg -&#105;]:                 #dpkg                          '```&#10;$ dpkg -i $PACKAGE&#10;$ dpkg --install $PACKAGE&#10;```&#10;Install `$PACKAGE`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 48'
[dpkg -&#108;]:                 #dpkg                          '```&#10;$ dpkg -l $PATTERN&#10;$ dpkg --list $PATTERN&#10;```&#10;Display information for installed package names that match `$PATTERN`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 48'
[dpkg -&#76;]:                  #dpkg                          '```&#10;$ dpkg -L $PACKAGE&#10;$ dpkg --listfiles $PACKAGE&#10;```&#10;List files installed from `$PACKAGE`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 48'
[dpkg -&#112;]:                 #dpkg                          '```&#10;$ dpkg -p $PACKAGE&#10;$ dpkg --print-avail $PACKAGE&#10;```&#10;Show details about `$PACKAGE`'
[dpkg -&#80;]:                  #dpkg                          '```&#10;$ dpkg -P $PACKAGE&#10;$ dpkg --purge $PACKAGE&#10;```&#10;Remove everything for `$PACKAGE`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 48'
[dpkg -&#82;]:                  #dpkg                          '```&#10;$ dpkg -R&#10;$ dpkg --recursive&#10;```&#10;Recursively process package files in specified subdirectories&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 48'
[dpkg -&#114;]:                 #dpkg                          '```&#10;$ dpkg -r $PACKAGE&#10;$ dpkg --remove $PACKAGE&#10;```&#10;Remove everything except configuration files for `$PACKAGE`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 48'
[dpkg -&#83;]:                  #dpkg                          '```&#10;$ dpkg -S $PATTERN&#10;$ dpkg --search $PATTERN&#10;```&#10;Search for a filename matching `$PATTERN` from installed packages&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 48'
[dpkg -&#115;]:                 #dpkg                          '```&#10;$ dpkg -s $PACKAGE&#10;$ dpkg --status $PACKAGE&#10;```&#10;Report the status of `$PACKAGE`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 48'
[dpkg --configure]:             #dpkg                          '```&#10;$ dpkg --configure&#10;```&#10;Configure an unpacked package. This involves setup of configuration files&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 48'
[dpkg --get-selections]:        #dpkg                          '```&#10;$ dpkg --get-selections&#10;```&#10;Display list of package selections'
[dpkg --print-avail]:           #dpkg                          '```&#10;$ dpkg --print-avail $PACKAGE&#10;```&#10;Display details found in /var/lib/dpkg/available about `$PACKAGE`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 48'
[dpkg --unpack]:                #dpkg                          '```&#10;$ dpkg --unpack $PACKAGE&#10;```&#10;Unpack `$PACKAGE` but do not install the package it contains&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 48'

<code>&nbsp;</code>  <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`i`][dpkg -&#105;] <code>&nbsp;</code> <code>&nbsp;</code> [`l`][dpkg -&#108;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`p`][dpkg -&#112;] <code>&nbsp;</code> [`r`][dpkg -&#114;] [`s`][dpkg -&#115;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> <code>&nbsp;</code> [`C`][dpkg -&#67;] <code>&nbsp;</code> [`E`][dpkg -&#69;] <code>&nbsp;</code> [`G`][dpkg -&#71;] <code>&nbsp;</code> [`I`][dpkg -&#73;] <code>&nbsp;</code> <code>&nbsp;</code> [`L`][dpkg -&#76;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`P`][dpkg -&#80;] <code>&nbsp;</code> [`R`][dpkg -&#82;] [`S`][dpkg -&#83;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br> [`configure`][dpkg --configure] [`get-selections`][dpkg --get-selections] [`print-avail`][dpkg --print-avail] [`unpack`][dpkg --unpack]


### `dpkg-reconfigure`
Run a package's configuration script after it has already been installed.

Change the time zone on a Debian based system using package-based tools
```sh
dpkg-reconfigure tzdata
```
### galliumos-repodist
Enable "testing" and "prerelease" repositories <sup>[wiki.galliumos.org](https://wiki.galliumos.org/Repositories "Repositories")</sup>

sudo galliumos-repodist --enable prerelease
sudo galliumos-repodist --enable testing
sudo galliumos-update


### `gem`
Install a Ruby `$PACKAGE`
```sh
gem install $PACKAGE
```
Display currently installed Ruby packages
```sh
gem list
```
Remove `$PACKAGE`
```sh
gem uninstall package
```
Update `$PACKAGE`
```sh
gem update package
```
### `pacman`
Option  | POSIX option            | Effect
:---    | :---                    | :---
`Q`     | `--query`               | list all installed packages
`-R`    |                         | remove {pkg}, but leave dependencies
`-Qe`   |                         | list programs explicitly installed by user or program command
`-Qeq`  |                         | list only program names explicitly installed
`-Qm`   |                         | list programs only installed from AUR
`-Qn`   |                         | list programs only installed from main repositories
`-Qdt`  |                         | list dependencies no longer needed (orphans)
`-Ql`   | `--query` `--list`      | list all files owned by a package
`-S`    | `--sync`                | install {pkg}
`-Sy`   |                         | synchronize package database 
`-Su`   |                         | update programs 
`-Syu`  |                         | sync package database (`Sy`) and upgrade all programs (`u`) (equivalent to `apt-get update && apt-get upgrade`)
`-Syy`  |                         | force double-check of repositories
`-Syyuw` |                        | downloads programs but doesn't install them, for the option of manual installation
`-Rs`   |                         | remove {pkg} as well as its dependencies
`-Rns`  |                         | remove {pkg}, dependencies, as well as config files 
List installed packages
```sh
pacman -Q
pacman --query
```
List all orphaned dependencies (no longer needed)
```sh
pacman -Qdt
pacman --query --deps --unrequired
```
List only explicitly installed packages and versions
```sh
pacman -Qe
pacman --query --explicit
```
List explicitly installed packages, limiting output to program names
```sh
pacman -Qeq
pacman --query --explicit --quiet
```
List all packages installed from the AUR
```sh
pacman -Qm
pacman --query --foreign
```
List all packages installed from main repos
```sh
pacman -Qn
pacman --query --native
```
Find which package owns {file}
```sh
pacman -Qo file
pacman --query --owns file
```
List all install packages, filtering output to packages that are out-of-date on the local system
```sh
pacman -Qu
pacman --query --upgrades
```
Remove {package}
```sh
pacman -R package
pacman --remove package
```
Remove {package}, dependencies, and config files
```sh
pacman -Rns package
pacman --remove --recursive --nosave
```
Remove {package} as well as its dependencies
```sh
pacman -Rs
pacman --remove --recursive
```
Install {pkg} from the AUR
```sh
pacman -S package
pacman --sync package
```
Remove all packages from the cache as well as unused sync databases
```sh
pacman -Scc
pacman --sync --clean --clean
```
Display information about {package}
```sh
pacman -Si package
pacman --sync --info package
```
Search for {pkg} in AUR repos
```sh
pacman -Ss package
pacman --sync --search package
```
Search for packages matching {searchexpression}
```sh
pacman -Ss pattern
pacman --sync --search pattern
```
Update package database
```sh
pacman -Sy
pacman --sync --refresh
```
Update all packages from AUR and official repos
```sh
pacman -Syu
pacman --sync --refresh --sysupgrade
```
Force refresh of all package databases, even if they appear to be up-to-date
```sh
pacman -Syy
pacman --sync --refresh --refresh
```
Download program updates but don't install them
```sh
pacman -Syyuw
pacman --sync --refresh --refresh --sysupgrade --downloadonly
```
Get number of total installed packages
```sh
pacman -Q | wc -l
```
### `pip`
Display installed packages
```sh
pip list
```
Display information about {package}
```sh
pip show package
```
### `pydoc`
Display all installed Python modules
```sh
pydoc modules
```
### `rpm`

<!-- `rpm` options -->
[rpm -&#97;]:                   #rpm                           '```&#10;$ rpm -a&#10;$ rpm --all&#10;```&#10;In query mode, display a list of all packages installed on the system&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 55'
[rpm -&#99;]:                   #rpm                           '```&#10;$ rpm -c $PACKAGE&#10;$ rpm --configfiles $PACKAGE&#10;```&#10;List only configuration files installed with specified package&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 56'
[rpm -&#100;]:                  #rpm                           '```&#10;$ rpm -d $PACKAGE&#10;$ rpm --docfiles $PACKAGE&#10;```&#10;List only documentation files installed with specified package&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 56'
[rpm -&#101;]:                  #rpm                           '```&#10;$ rpm -e $PACKAGE&#10;$ rpm --erase $PACKAGE&#10;```&#10;Remove specified package, including config files&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 56'
[rpm -&#102;]:                  #rpm                           '```&#10;$ rpm -f $FILENAME&#10;$ rpm --file $FILENAME&#10;```&#10;In query mode, display the package that contains a particular file&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 55'
[rpm -&#104;]:                  #rpm                           '```&#10;$ rpm -h&#10;$ rpm --hash&#10;```&#10;Prints a string of 50 hash marks during installation as a progress indicator&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 54'
[rpm -&#105;]:                  #rpm                           '```&#10;$ rpm -i $PACKAGE&#10;$ rpm --install $PACKAGE&#10;```&#10;Install specified packages&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 56'
[rpm -&#73;]:                   #rpm                           '```&#10;$ rpm -I $PACKAGE&#10;```&#10;Display information about specified package&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 56'
[rpm -&#75;]:                   #rpm                           '```&#10;$ rpm -K $PACKAGE&#10;```&#10;Verify integrity of specified package'
[rpm -&#108;]:                  #rpm                           '```&#10;$ rpm -l $PACKAGE&#10;$ rpm --list $PACKAGE&#10;```&#10;List all files installed with specified package&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 56'
[rpm -&#112;]:                  #rpm                           '```&#10;$ rpm -p $FILENAME&#10;```&#10;Query a package file (most useful with `-i`)&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.'
[rpm -&#113;]:                  #rpm                           '```&#10;$ rpm -q $PACKAGE&#10;$ rpm --query $PACKAGE&#10;```&#10;Query for specified package'
[rpm -&#82;]:                   #rpm                           '```&#10;$ rpm -R $PACKAGE&#10;$ rpm --requires $PACKAGE&#10;```&#10;List packages on which this package depends&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 56'
[rpm -&#115;]:                  #rpm                           '```&#10;$ rpm -s&#10;```&#10;Display the state of each file that was installed by the specified package (`normal`, `not installed`, or `replaced`)'
[rpm -&#85;]:                   #rpm                           '```&#10;$ rpm -U $PACKAGE&#10;$ rpm --upgrade $PACKAGE&#10;```&#10;Upgrade specified package'
[rpm -&#86;]:                   #rpm                           '```&#10;$ rpm -V&#10;$ rpm --verify&#10;```&#10;Compare files from installed packages against their expected configuration from the RPM database.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 58'
[rpm -&#118;]:                  #rpm                           '```&#10;$ rpm -v&#10;```&#10;Verbose output&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 54'
[rpm --force]:                  #rpm                           '```&#10;$ rpm --force&#10;```&#10;Allows the replacement of existing packages and of files from previously installed packages; for upgrades, it allows the replacement of a newer package with an older one.&#10;Equivalent to using all of the following options:&#10;  `--replacepkgs`&#10;  `--replacefiles`&#10;  `--oldpackage`&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 54'
[rpm --nodeps]:                 #rpm                           '```&#10;$ rpm --nodeps&#10;```&#10;Allows you to install a package without checking for dependencies.&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 54'
[rpm --nofiles]:                #rpm                           '```&#10;$ rpm --nofiles&#10;```&#10;In verify mode, ignore missing files&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 58'
[rpm --nomd5]:                  #rpm                           '```&#10;$ rpm --nomd5&#10;```&#10;In verify mode, ignore MD5 checksum errors&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 58'
[rpm --nopgp]:                  #rpm                           '```&#10;$ rpm --nopgp&#10;```&#10;In verify mode, ignore PGP checking errors&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 58'
[rpm --provides]:               #rpm                           '```&#10;$ rpm --provides $PACKAGE&#10;```&#10;List which capabilities the specified package provides'
[rpm --test]:                   #rpm                           '```&#10;$ rpm --test&#10;```&#10;Runs through all the motions except for actually writing files; useful to verify that a package will install correctly prior to making the attempt&#10;Haeder, Adam. _LPI Linux Certification in a Nutshell_. 2010.: 54'

<code>&nbsp;</code>  [`a`][rpm -&#97;] <code>&nbsp;</code> [`c`][rpm -&#99;] [`d`][rpm -&#100;] [`e`][rpm -&#101;] [`f`][rpm -&#102;] <code>&nbsp;</code> [`h`][rpm -&#104;] [`i`][rpm -&#105;] <code>&nbsp;</code> <code>&nbsp;</code> [`l`][rpm -&#108;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`p`][rpm -&#112;] [`q`][rpm -&#113;] <code>&nbsp;</code> [`s`][rpm -&#115;] <code>&nbsp;</code> <code>&nbsp;</code> [`v`][rpm -&#118;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`I`][rpm -&#73;] <code>&nbsp;</code> [`K`][rpm -&#75;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`R`][rpm -&#82;] <code>&nbsp;</code> <code>&nbsp;</code> [`U`][rpm -&#85;] [`V`][rpm -&#86;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <br>[`force`][rpm --force] [`nodeps`][rpm --nodeps] [`nofiles`][rpm --nofiles] [`nomd5`][rpm --nomd5] [`nopgp`][rpm --nopgp] [`provides`][rpm --provides] [`test`][rpm --test] 


Query repos for information on {package}
```sh
rpm -qi package
rpm --query --info package
```
Upgrade or install {package}, with progress bars
```sh
rpm -Uvh package
rpm --upgrade --verbose --hash package
```
Display version of Fedora
```sh
rpm -E %fedora
```
### `snap`
[snap disable]:                       #snap                          '```&#10;$ snap disable $SNAP&#10;```&#10;Disable snap'
[snap enable]:                        #snap                          '```&#10;$ snap enable $SNAP&#10;```&#10;Enable disabled snap'
[snap info]:                          #snap                          '```&#10;$ snap info $SNAP&#10;```&#10;Display information about `$SNAP`'
[snap install]:                       #snap                          '```&#10;$ snap install $SNAP&#10;```&#10;Install snap'
[snap logs]:                          #snap                          '```&#10;$ snap logs $SNAP&#10;```&#10;Display logs of snap'
[snap refresh]:                       #snap                          '```&#10;$ snap refresh $SNAP&#10;```&#10;Check for snap updates'
[snap remove]:                        #snap                          '```&#10;$ snap remove $SNAP&#10;```&#10;Uninstall snap'

[`disable`][snap disable] 
[`enable`][snap enable] 
[`info`][snap info] 
[`install`][snap install] 
[`logs`][snap logs] 
[`refresh`][snap refresh] 
[`remove`][snap remove] 

### `yay`
[yay -&#81;]: #yay '```&#10;$ yay -Q&#10;$ yay --query&#10;```&#10;'
[yay -&#117;]: #yay '```&#10;$ yay -u&#10;$ yay --upgrades&#10;```&#10;'
[yay -&#83;]: #yay '```&#10;$ yay -S&#10;$ yay --sync&#10;```&#10;'
[yay -&#105;]: #yay '```&#10;$ yay -i&#10;$ yay --info&#10;```&#10;'
[yay -&#115;]: #yay '```&#10;$ yay -s&#10;$ yay --search&#10;```&#10;'
[yay -&#121;]: #yay '```&#10;$ yay -y&#10;$ yay --refresh&#10;```&#10;'
[yay -&#117;]: #yay '```&#10;$ yay -u&#10;$ yay --upgrades&#10;```&#10;'
[yay -&#99;]: #yay '```&#10;$ yay -c&#10;$ yay --clean&#10;```&#10;'
[yay -&#80;]: #yay '```&#10;$ yay -P&#10;$ yay --show&#10;```&#10;'

<code>&nbsp;</code>   <code>&nbsp;</code> <code>&nbsp;</code> [`c`][yay -&#99;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`i`][yay -&#105;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`s`][yay -&#115;] <code>&nbsp;</code> [`u`][yay -&#117;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`y`][yay -&#121;] <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`P`][yay -&#80;] [`Q`][yay -&#81;] <code>&nbsp;</code> [`S`][yay -&#83;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

### `yum`
[yum -&#121;]: #yum '```&#10;$ yum -y&#10;$ yum --assumeyes&#10;```&#10;Respond to any prompt with "yes" automatically'
[yum -&#120;]: #yum '```&#10;$ yum -x&#10;$ yum --exclude&#10;```&#10;Exclude specific packages from updates'


<!-- `yum` commands -->
[yum clean all]:                #yum                 '```&#10;$ yum clean all&#10;```&#10;Clear cache'
[yum erase]:                    #yum                 '```&#10;$ yum erase $PACKAGE&#10;```&#10;Remove package as well as the cached package'
[yum groupinstall]:             #yum                 '```&#10;$ yum groupinstall $GROUP&#10;```&#10;Install package group'
[yum groupremove]:              #yum                 '```&#10;$ yum groupremove $GROUP&#10;```&#10;Remove package group'
[yum history]:                  #yum                 '```&#10;$ yum history&#10;```&#10;View command history'
[yum info]:                     #yum                 '```&#10;$ yum info $PACKAGE&#10;```&#10;Query repos for information on `$PACKAGE`'
[yum install]:                  #yum                 '```&#10;$ yum install $PACKAGE&#10;```&#10;Install package'
[yum list]:                     #yum                 '```&#10;$ yum list&#10;```&#10;List all available packages in database'
[yum list installed]:           #yum                 '```&#10;$ yum list installed&#10;```&#10;List all installed packages'
[yum provides]:                 #yum                 '```&#10;$ yum provides $FILE&#10;```&#10;Find what package a configuration `$FILE` belongs to'
[yum remove]:                   #yum                 '```&#10;$ yum remove $PACKAGE&#10;```&#10;Remove package'
[yum repolist]:                 #yum                 '```&#10;$ yum repolist&#10;```&#10;Display repositories'
[yum repolist all]:             #yum                 '```&#10;$ yum repolist all&#10;```&#10;Display both enabled and disabled repositories'
[yum search]:                   #yum                 '```&#10;$ yum search $PATTERN&#10;```&#10;Search for package name matching `$PATTERN`'
[yum shell]:                    #yum                 '```&#10;$ yum shell&#10;```&#10;Interactive shell'
[yum update]:                   #yum                 '```&#10;$ yum update&#10;```&#10;Upgrade installed packages'

<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`x`][yum -&#120;] [`y`][yum -&#121;] <code>&nbsp;</code> 

[`clean all`][yum clean all] 
[`erase`][yum erase] 
[`groupinstall`][yum groupinstall] 
[`groupremove`][yum groupremove] 
[`history`][yum history] 
[`info`][yum info] 
[`install`][yum install] 
[`list`][yum list] 
[`list installed`][yum list installed] 
[`provides`][yum provides] 
[`remove`][yum remove] 
[`repolist`][yum repolist] 
[`repolist all`][yum repolist all] 
[`search`][yum search] 
[`shell`][yum shell] 
[`update`][yum update] 


