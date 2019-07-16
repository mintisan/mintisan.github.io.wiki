

## Type

- [GNU Bash](https://www.gnu.org/software/bash/)
- [Zsh](http://www.zsh.org/) : Zsh is a shell designed for interactive use, although it is also a powerful scripting language.
    + [Oh-My-Zsh](http://ohmyz.sh/) : Oh-My-Zsh is an open source, community-driven framework for managing your ZSH configuration. It comes bundled with a ton of helpful functions, helpers, plugins, themes, and a few things that make you shout...
- [Fish Shell](https://fishshell.com/) : Finally, a command line shell for the 90s




## Explain

- [Explain Shell](http://explainshell.com/) : write down a command-line to see the help text that matches each argument
- [Extract it!](http://extractit.mawalabs.de/) : 1. Enter archiv filename (.tar, .tar.bz, etc.) 2. Copy command 3. Extract
- [Bash Command](http://ss64.com/bash/) : An A-Z Index of the Bash command line for Linux.


## Tutorial


- [**The Bash Guide**](http://guide.bash.academy/)
- [**The art of command line**](https://github.com/jlevy/the-art-of-command-line/)
- [Unix Shells: Bash, Fish, Ksh, Tcsh, Zsh](http://hyperpolyglot.org/unix-shells)
- [Stronger Shell](http://m.odul.us/blog/2015/8/12/stronger-shell)
- [awesome-osx-command-line](https://github.com/herrbischoff/awesome-osx-command-line)
- [The Command Line Crash Course](http://cli.learncodethehardway.org/book/)
- [Linux Command Shelf](http://www.linoxide.com/doc/linux_command_shelf_pdf_ver1_1.pdf)
- [Learning the shell](http://linuxcommand.org/learning_the_shell.php)
- [Bash Guide](http://mywiki.wooledge.org/BashGuide) : the new version of this is <The Bash Guide>
- [Bash Pitfalls](http://mywiki.wooledge.org/BashPitfalls) : This page shows common errors that Bash programmers make. These examples are all flawed in some way.
- [Bash Reference Sheet](http://mywiki.wooledge.org/BashSheet)
- [Google Shell Style Guide](https://google.github.io/styleguide/shell.xml)
- [Shell 教程](http://www.runoob.com/linux/linux-shell.html)


### sed & awk

- [SED & AWK by 董伟明](http://dongweiming.github.io/sed_and_awk)

## Books

- [Bash Guide for Beginners](http://www.tldp.org/LDP/Bash-Beginners-Guide/html/) by Machtelt Garrels
- [BASH Programming - Introduction HOW-TO](http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO.html) : by Mike G mikkey at dynamo.com.ar
- [Advanced Bash-Scripting Guide.ABS](http://tldp.org/LDP/abs/html/) : An in-depth exploration of the art of shell scripting by Mendel Cooper
- [The Linux Command Line](http://linuxcommand.org/)
- [快乐的 Linux 命令行](http://billie66.github.io/TLCL/index.html) : The Linux Command Line 的中文版
- [Linux Shell Scripting Tutorial (LSST) v2.0](https://bash.cyberciti.biz/guide/Main_Page)

## Resources

- [Awesome Shell](https://github.com/alebcay/awesome-shell)
- [CommandLineFu](http://www.commandlinefu.com/commands/browse) : commandlinefu.com is the place to record those command-line gems that you return to again and again.

## Scripts

- [pixelb/scripts](http://www.pixelbeat.org/scripts/) : Various (LGPLv2) scripts that I've created (ordered by popularity). These have only been tested on linux, but most should work on any UNIX.

## Vedio

- [ASCII Nema](https://asciinema.org/) : Record and share your terminal sessions, the right way.
- [showterm](http://showterm.io/) : Showterm lets your record a terminal session exactly as you experience it, right down to the syntax highlighting.



## Tool

- [transfer.sh](https://transfer.sh/) : Easy file sharing from the command line
- [tmate](https://github.com/tmate-io/tmate) : Instant terminal sharing
- [gotty](https://github.com/yudai/gotty) : Share your terminal as a web application
- [Teleconsole](https://github.com/gravitational/teleconsole) : Command line tool to share your UNIX terminal and forward local TCP ports to people you trust.
- [termshare](https://github.com/progrium/termshare) : Quick and easy terminal sharing.
- [Linuxbrew](http://linuxbrew.sh/): The Homebrew package manager for Linux

### Examples

### 计算圆周率后一万位所需要的时间

```
time echo "scale=10000; 4*a(1)" | bc -l -q
```
```

------------------
以下是成绩
树莓派 3B 博通 BCM2837B0
bc -l -q 475.68s user 0.00s system 99% cpu 7:55.68 total

树莓派 4B 博通 BCM2711
bc -l -q 221.00s user 0.00s system 99% cpu 3:41.88 total

腾讯云 E5-26xx v4
bc -l -q 127.81s user 0.05s system 98% cpu 2:09.55 total
bc -l -q 127.35s user 0.05s system 98% cpu 2:09.15 total

机房 Gold 6144
bc -l -q 84.19s user 0.34s system 99% cpu 1:24.19 total

macOS 7820HQ
bc -l -q 111.12s user 0.34s system 99% cpu 1:51.89 total
bc -l -q 111.44s user 0.38s system 99% cpu 1:52.26 total

Ubuntu 2600x
bc -l -q 94.46s user 0.01s system 99% cpu 1:34.50 total
bc -l -q 95.92s user 0.00s system 99% cpu 1:35.96 total

Ubuntu 3700x
bc -l -q 84.94s user 0.00s system 99% cpu 1:24.95 total
bc -l -q 83.09s user 0.01s system 99% cpu 1:23.11 total

```



