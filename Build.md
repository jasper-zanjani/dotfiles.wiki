[aclocal]: #aclocal '```&#10;$ aclocal&#10;```&#10;Place m4 macro definitions needed by `autoconf` into a single file. `aclocal` first scans for macro definitions in m4 files in its default directory (/usr/share/aclocal) and in the file acinclude.m4, then in the configure.ac file. IT generates an aclocal.m4 file that contains definitions of all m4 macros required by `autoconf`.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 16'
[as]: #as '```&#10;$ as&#10;```&#10;Generate an object file from each specified assembly language source file. Primarily intended to assemble the output of the GNU C compiler `gcc` for use by the linker `ld`.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 18'
[autoconf]: #autoconf '```&#10;$ autoconf&#10;```&#10;Generate a configuration script from m4 macros defined in a template file, if given, or in a configure.ac or configure.in file in the CWD. The generated script is almost invariably called "configure".&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 21'
[autoheader]: #autoheader '```&#10;$ autoheader&#10;```&#10;Generate a template file of C `#define` statements from m4 macros defined in a template file, if specified, or in configure.ac or configure.in in the CWD. The generated template file is almost invariably called config.h.in or config.hin&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 22'
[automake]: #automake '```&#10;$ automake&#10;```&#10;Create GNU standards-compliant Makefile.in files from Makefile.am template files&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 23'
[autoreconf]: #autoreconf '```&#10;$ autoreconf&#10;```&#10;Update configure scripts by running `autoconf`, `autoheader`, `aclocal`, `automake`, and `libtoolize` as needed&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 21'
[autoscan]: #autoscan '```&#10;$ autoscan&#10;```&#10;Create or maintain a preliminary configure.ac file named configure.scan based on source files in specified directory or CWD.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 21'
[autoupdate]: #autoupdate '```&#10;$ autoupdate&#10;```&#10;Update the configure template file or configure.ac if none is specified&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 21'
[bison]: #bison '```&#10;$ bison&#10;```&#10;Convert specified "file.y" containing a context-free grammar into tables for subsequent parsing while sending output to a new file named "file.c". Largely compatible with `yacc`, from which it derives its name.&#10;Originated as an adaptation of Bob Corbett\'s reimplementation of `yacc` which was distributed under the Berkeley license. Now maintained as a project of the FSF under a GPL license.'
[cc]: #cc '```&#10;$ cc&#10;```&#10;Compile one or more C (.c), assembler (.s), ore preprocessed C (.i) source files. Automatically invokes the loader `ld`, unless `-c` is suplied. In some cases, `cc` generates an object file having a .o suffix and a corresponding root name. By default, output is placed in `"a.out"&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[ctags]: #ctags '```&#10;$ ctags $FILES&#10;```&#10;Create a list of function and macro names that are defined in the specified C, Pascal, FORTRAN, `yacc`, or `lex` source `$FILES`. Output is in three columns:&#10;  - `name`                function or macro name&#10;  - `file`                source file in which `name` is defined&#10;  - `context`             search pattern that shows the line of code containing `name`&#10;&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 48'
[etags]: #etags '```&#10;$ etags&#10;```&#10;Create a list of function and macro names defined in a programming source file, generating tags for use by `emacs`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 75'
[flex]: #flex '```&#10;$ flex&#10;```&#10;"Fast Lexical Analyzer Generator", faster variant of `lex` translated into C by Vern Paxson&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 92'
[g++]: #g++ '```&#10;$ g++&#10;```&#10;Invoke `gcc` with the options necessary to make it recognize C++.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 95'
[gcc]: #gcc '```&#10;$ gcc&#10;```&#10;"GNU Compiler Collection", formerly known as the "GNU C Compiler", compiles multiple languages to machine code.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 95'
[gcore]: #gcore '```&#10;$ gcore&#10;```&#10;Create a core image of each running process specified, which can be used with a debugger&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 98'
[gdb]: #gdb '```&#10;$ gdb&#10;```&#10;"GNU DeBugger", allows you to step through the execution of a program in order to find the point at which it breaks&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 99'
[gprof]: #gprof '```&#10;$ gprof&#10;```&#10;Display call-graph profile data of C programs'
[ldd]: #ldd '```&#10;$ ldd $FILE&#10;```&#10;List dynamic dependencies: shared objects that would be loaded if `$FILE` were executed&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 115'
[lex]: #lex '```&#10;$ lex&#10;```&#10;Generate a lexical analysis program based on the regular expressions and C statements contained in one or more input files (also `flex`)&#10;Lexical analyzer generator written by Eric Schmidt&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 119'
[make]: #make '```&#10;$ make&#10;```&#10;Utility for building and maintaining programs from source code using a makefile&#10;Rothwell, William. _CompTIA Linux+ Portable Command Guide_.: 86'
[xgettext]: #xgettext '```&#10;$ xgettext&#10;```&#10;Extract specially marked strings from C and C++ source files, placing them in a .po ("portable object" file for translation and compilation by `msgfmt`.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 234'
[yacc]: #yacc '```&#10;$ yacc&#10;```&#10;"yet another compiler-compiler", parser generator that converts a file containing a context-free LALR grmamar and converts it to tables for subsequent pasring, sending output to y.tab.c. Written between 1975 and 1978 by Stephen C. Johnson at Bell Labs.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 237'

- [aclocal][aclocal] 
- [as][as] 
- [autoconf][autoconf] 
- [autoheader][autoheader] 
- [automake][automake] 
- [autoreconf][autoreconf] 
- [autoscan][autoscan] 
- [autoupdate][autoupdate] 
- [bison][bison] 
- [cc][cc] 
- [ctags][ctags] 
- [etags][etags] 
- [flex][flex] 
- [g++][g++] 
- [gcc][gcc] 
- [gcore][gcore] 
- [gdb][gdb] 
- [gprof][gprof] 
- [ldd][ldd] 
- [lex][lex] 
- [make][make] 
- [xgettext][xgettext] 
- [yacc][yacc] 

#### `autoconf`
Other related programs are usually invoked automatically by tools in the `autoconf` suite: `autoreconf`, `autoscan`, and `autoupdate`
#### `cc`
[cc -&#99;]:                    #cc                            '```&#10;$ cc -&#99;&#10;```&#10;suppress loading and keep any object files that were produced&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#68;]:                    #cc                            '```&#10;$ cc -&#68; $NAME=$DEF&#10;```&#10;supply a `#define` directive, defining `$NAME` to be `$DEF` (or 1 by default)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#69;]:                    #cc                            '```&#10;$ cc -&#69;&#10;```&#10;run only the macro preprocessor, sending results to STDOUT&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#103;]:                   #cc                            '```&#10;$ cc -&#103;&#10;```&#10;generate more symbol-table information needed for debuggers&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#73;]:                    #cc                            '```&#10;$ cc -&#73; $PATH&#10;```&#10;search for include files in directory `$PATH` (in addition to standard locations). Supply a `-I` for each new `$PATH` to be searched.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#108;]:                   #cc                            '```&#10;$ cc -&#108; $NAME&#10;```&#10;Link source file with library files "lib$NAME.so" or "lib$NAME.a"&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#76;]:                    #cc                            '```&#10;$ cc -&#76; $PATH&#10;```&#10;Like `-I`, but search `$PATH` for library archives&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#111;]:                   #cc                            '```&#10;$ cc -&#111; $FILE&#10;```&#10;Send object output to `$FILE` instead of to a.out.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#79;]:                    #cc                            '```&#10;$ cc -&#79;&#10;```&#10;Optimize object code (produced from .c or .i files). Some compilers accept an additional argument to `-O` specifying the optimization level.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#112;]:                   #cc                            '```&#10;$ cc -&#112;&#10;```&#10;Generate benchmark code to count&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#80;]:                    #cc                            '```&#10;$ cc -&#80;&#10;```&#10;Run only the preprocessor and place the result in "file.i"&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#83;]:                    #cc                            '```&#10;$ cc -&#83;&#10;```&#10;Compile (and optimize, if `-O` is supplied), but do not assemble or load; assembler output is placed in "file.s".&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'
[cc -&#85;]:                    #cc                            '```&#10;$ cc -&#85; $NAME&#10;```&#10;Remove definition of `$NAME`, as if through an `#undef` directive.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 32'

<code>&nbsp;</code>   <code>&nbsp;</code> <code>&nbsp;</code> [`c`][cc -&#99;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`g`][cc -&#103;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`l`][cc -&#108;] <code>&nbsp;</code> <code>&nbsp;</code> [`o`][cc -&#111;] [`p`][cc -&#112;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`D`][cc -&#68;] [`E`][cc -&#69;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`I`][cc -&#73;] <code>&nbsp;</code> <code>&nbsp;</code> [`L`][cc -&#76;] <code>&nbsp;</code> <code>&nbsp;</code> [`O`][cc -&#79;] [`P`][cc -&#80;] <code>&nbsp;</code> <code>&nbsp;</code> [`S`][cc -&#83;] <code>&nbsp;</code> [`U`][cc -&#85;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

#### `make`
[make -&#98;]:                  #make                          '```&#10;$ make -&#98;&#10;```&#10;Silently accepted, but ignored, for compatibility with other versions of `make`&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 746'
[make -&#66;]:                  #make                          '```&#10;$ make -&#66;&#10;$ make --always-make&#10;```&#10;Treat all targets as out of date. All targets are remade, no matter what the actual status is of their prerequisites&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 746'
[make -&#67;]:                  #make                          '```&#10;$ make -&#67; $PATH&#10;$ make --directory $PATH&#10;```&#10;Change directory to `$PATH` before reading makefiles; usually used for recursive invocations of `make`.'
[make -&#100;]:                 #make                          '```&#10;$ make -&#100;&#10;$ make --debug=a&#10;```&#10;Print debugging information in addition to regular output. This information includes which files are out of date, the file names being compared, '
[make -&#101;]:                 #make                          '```&#10;$ make -&#101;&#10;$ make --environment-overrides&#10;```&#10;Environment variables override any macros defined in makefiles.'
[make -&#102;]:                 #make                          '```&#10;$ make -&#102; $MAKEFILE&#10;$ make --file $MAKEFILE&#10;```&#10;Use `$MAKEFILE` as the makefile; can be used more than once to concatenate multiple makefiles. If not specified, `make` looks for "GNUmakefile", "makefile", and "Makefile" in that order.'
[make -&#104;]:                 #make                          '```&#10;$ make -&#104;&#10;$ make --help&#10;```&#10;Print a usage summary, and then exit.'
[make -&#105;]:                 #make                          '```&#10;$ make -&#105;&#10;$ make --ignore-errors&#10;```&#10;Ignore error codes from commands (equivalent to `.IGNORE`)'
[make -&#73;]:                  #make                          '```&#10;$ make -&#73; $PATH&#10;$ make --include-dir $PATH&#10;```&#10;Look in `$PATH` for makefiles included with the `include` directive. Multiple options add more directories to the list, which is searched by `make` in order.'
[make -&#106;]:                 #make                          '```&#10;$ make -&#106; $COUNT&#10;$ make --jobs $COUNT&#10;```&#10;Run commands in parallel.'
[make -&#107;]:                 #make                          '```&#10;$ make -&#107;&#10;$ make --keep-going&#10;```&#10;Abandon the current target when it fails, but keep working with unrelated targets.'
[make -&#108;]:                 #make                          '```&#10;$ make -&#108; $LOAD&#10;$ make --load-average $LOAD&#10;```&#10;If there are jobs running and the system load average is at least load, do not start any new jobs running.'
[make -&#109;]:                 #make                          '```&#10;$ make -&#109;&#10;```&#10;Silently accepted, but ignored, for compatibility with other version of `make`.'
[make -&#110;]:                 #make                          '```&#10;$ make -&#110;&#10;$ make --dry-run&#10;```&#10;Print commands but do not execute; used for testing.'
[make -&#111;]:                 #make                          '```&#10;$ make -&#111; $FILE&#10;$ make --assume-old $FILE&#10;```&#10;Pretend that `$FILE` is older than the files that depend upon it. This avoids remaking other files that depend on `$FILE`.'
[make -&#112;]:                 #make                          '```&#10;$ make -&#112;&#10;$ make --print-data-base&#10;```&#10;Print macro definitions, suffixes, and built-in rules. In a directory without a makefile, use `env -i make -p` to print out the default variable definitions and built-in rules.'
[make -&#113;]:                 #make                          '```&#10;$ make -&#113;&#10;$ make --question&#10;```&#10;Query; return 0 if the target is up to date; nonzero otherwise.'
[make -&#114;]:                 #make                          '```&#10;$ make -&#114;&#10;$ make --no-builtin-rules&#10;```&#10;Do not use the default rules. This also clears out the default list of suffixes and suffix rules.'
[make -&#115;]:                 #make                          '```&#10;$ make -&#115;&#10;$ make --silent&#10;```&#10;Do not display command lines (same as `.SILENT`)'
[make -&#83;]:                  #make                          '```&#10;$ make -&#83;&#10;$ make --stop&#10;```&#10;Cancel the effect of a previous `-k`. Only needed for recursive `make` invocations, where the `-k` option might be inherited via the `MAKEFLAGS` environment variable.'
[make -&#116;]:                 #make                          '```&#10;$ make -&#116;&#10;$ make --touch&#10;```&#10;Touch the target files, causing them to be updated.'
[make -&#118;]:                 #make                          '```&#10;$ make -&#118; Print version, copyright, and author information, and exit.&#10;$ make --version Print version, copyright, and author information, and exit.&#10;```&#10;'
[make -&#119;]:                 #make                          '```&#10;$ make -&#119;&#10;$ make --print-directory&#10;```&#10;Print the working directory, before and after executing the makefile. Useful for recursive `make` invocations. This is usually done by default, so this option is rarely seen.'
[make -&#87;]:                  #make                          '```&#10;$ make -&#87; $FILE&#10;$ make --assume-new $FILE&#10;```&#10;Treat $FILE as if it had just been modified. Together with `-n`, this lets you see what `make` would do if `$FILE` were modified, without actually doing anything.'

<code>&nbsp;</code>   <code>&nbsp;</code> [`b`][make -&#98;] <code>&nbsp;</code> [`d`][make -&#100;] [`e`][make -&#101;] [`f`][make -&#102;] <code>&nbsp;</code> [`h`][make -&#104;] [`i`][make -&#105;] [`j`][make -&#106;] [`k`][make -&#107;] [`l`][make -&#108;] [`m`][make -&#109;] [`n`][make -&#110;] [`o`][make -&#111;] [`p`][make -&#112;] [`q`][make -&#113;] [`r`][make -&#114;] [`s`][make -&#115;] [`t`][make -&#116;] <code>&nbsp;</code> [`v`][make -&#118;] [`w`][make -&#119;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> [`B`][make -&#66;] [`C`][make -&#67;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`I`][make -&#73;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`S`][make -&#83;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`W`][make -&#87;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 

A common formula when installing software from source is the following sequence of commands 
<sup>[thoughtbot.com](https://thoughtbot.com/blog/the-magic-behind-configure-make-make-install "thoughtbot.com: \"The magic behind configure, make, make install\"")</sup>

```sh
./configure
make
make install
```

Recompile `sendmail`
```sh
make -C /etc/mail
```
Given there are 3 example files (main.cpp, message.cpp, and message.h) in a directory, it produces an executable file named `a.out`
```sh
g++ main.cpp message.cpp
```
Install an alternate version of a program like Python
```sh
cd /opt
wget https://www.python.org/ftp/python/3.8.0/Python-3.8.0.tgz
tar xzf Python-3.8.0.tgz
cd Python-3.8.0
./configure --enable-optimizations
make altinstall
```

##### makefiles
**Makefiles** are sensitive to whitespace, so indentation is significant. The format follows the pattern:
```makefile
{target}: {dependencies}
  {action}
```
where `{target}` is the filename produced by the operation `{action}`, each of which are shell commands.

For any changes in `main.o` and `message.o`, they will be recompiled into `output`, which is the executable. `g++ -c` will compile the code into an object file but not into a binary, creating `main.o`.
```makefile
output: main.o message.o
  g++ main.o message.o -o output

message.o: message.cpp message.h
  g++ -c message.cpp
  
main.o: main.cpp
  g++ -c main.cpp

clean:
  rm *.o output
```
Execute the operations specified in the makefile (if executed a second time without any changes, it will produce a notification that there have been no changes):
```sh
make
```
Execute the `clean` section, removing files
```sh
make clean
```
Targets
- `tinyconfig` smallest possible kernel configuration
- `allnoconfig` answer no to every question when creating a config file

A **configure script** is responsible for preparing the software build, ensuring dependencies are available, such as a C compiler for C programs. 
`make` is invoked after the `configure` script has done its job. 
The **configure** script converts a `Makefile.in` template into a **Makefile**. 
They are not built by hand but packaged by yet another program in the **autotools** suite, such as **autoconf**, **automake**, and others.

A configure.ac file written in **m4sh** (a combination of m4 macros and shell script) is prepared. The first m4 macro called i **AC_INIT**, which initializes autoconf:
```m4
AC_INIT([helloworld], [0.1], [george@thoughtbot.com])
```
The **AM_INIT_AUTOMAKE** macro is also called because we're using **automake**:
```m4
AM_INIT_AUTOMAKE
```
#### `xgettext`
[xgettext -&#97;]:              #xgettext                      '```&#10;$ xgettext -&#97;&#10;$ xgettext --extract-all&#10;```&#10;Extract all strings, not just those in calls to `gettext` or `dgettext` (applies to C, C++, Objective-C, Shell, Python, Lisp, EmacsLisp, librep, Scheme, Java, C#, awk, Tcl, Perl, PHP, GCC-source, and Glade)&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 234'
[xgettext -&#99;]:              #xgettext                      '```&#10;$ xgettext -&#99; $TAG&#10;$ xgettext --add-comments $TAG&#10;```&#10;Copy source file comments marked with $TAG into the .po file as #-delimited comments&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 235'
[xgettext -&#100;]:             #xgettext                      '```&#10;$ xgettext -&#100; $DOMAIN&#10;$ xgettext --default-domain $DOMAIN&#10;```&#10;Use $DOMAIN.po as the output file instead of messages.po&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 235'
[xgettext -&#104;]:             #xgettext                      '```&#10;$ xgettext -&#104;&#10;$ xgettext --help&#10;```&#10;Print a help message on STDOUT&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 235'
[xgettext -&#106;]:             #xgettext                      '```&#10;$ xgettext -&#106;&#10;$ xgettext --join-existing&#10;```&#10;Join (merge) extracted messages with those in the current .po file. Domain directives in the existing .po file are ignored&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 235'
[xgettext -&#109;]:             #xgettext                      '```&#10;$ xgettext -&#109; $PREFIX&#10;$ xgettext --msgstr-prefix $PREFIX&#10;```&#10;Fill in each `msgstr` with $PREFIX. Intended for debugging.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 235'
[xgettext -&#77;]:              #xgettext                      '```&#10;$ xgettext -&#77; $SUFFIX&#10;$ xgettext --mststr-suffix $SUFFIX&#10;```&#10;Fill in each `msgstr` with $SUFFIX. Intended for debugging.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 235'
[xgettext -&#110;]:             #xgettext                      '```&#10;$ xgettext -&#110;&#10;$ xgettext --add-location&#10;```&#10;Add comments to the .po file indicating the source filename and line number where each string is used&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 235'
[xgettext -&#112;]:             #xgettext                      '```&#10;$ xgettext -&#112; $PATH&#10;$ xgettext --output-dir $PATH&#10;```&#10;Place output files in the directory $PATH&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 235'
[xgettext -&#115;]:             #xgettext                      '```&#10;$ xgettext -&#115;&#10;$ xgettext --sort-output&#10;```&#10;Sort the output by `msgid` (original string), with all duplicates removed.&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 235'
[xgettext -&#120;]:             #xgettext                      '```&#10;$ xgettext -&#120; $EXFILE&#10;$ xgettext --exclude-file $EXFILE&#10;```&#10;$EXFILE is a .po file with `msgid`s that are not to be extracted (and thus excluded).&#10;Robbins, Arnold. _UNIX in a Nutshell_ 4th ed (2005): 235'

<code>&nbsp;</code>   [`a`][xgettext -&#97;] <code>&nbsp;</code> [`c`][xgettext -&#99;] [`d`][xgettext -&#100;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`h`][xgettext -&#104;] <code>&nbsp;</code> [`j`][xgettext -&#106;] <code>&nbsp;</code> <code>&nbsp;</code> [`m`][xgettext -&#109;] [`n`][xgettext -&#110;] <code>&nbsp;</code> [`p`][xgettext -&#112;] <code>&nbsp;</code> <code>&nbsp;</code> [`s`][xgettext -&#115;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`x`][xgettext -&#120;] <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`M`][xgettext -&#77;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> 


