This repository was automatically populated from tarballs downloaded from http://opensource.apple.com by means of the script `create-xnu-git-repo.bash` and the version information `xnu.org` which are both contained in [this gist](https://gist.github.com/epipping/33220afc91b53bad68c94bf5c49cf2de).

It is organised in branches corresponding to macOS release rather than by increasing XNU version number since the XNU kernel that came with macOS 10.5 is not a follow-up to the one from macOS 10.4.11 (which was actually released later) even though its version would have you believe that.

Once you have checked out this repository, something you might want to do is check out how e.g. the directory `bsd/sys` changed between macOS 10.8 and 10.9, like so:

```shell
git diff macOS-10.8 macOS-10.9 -- bsd/sys/
```
You'll quickly find that the huge copyright notices are quite distracting. If you want, you can hide them. This will be explained in the following paragraphs.

The three scripts
 - strip-license-c.pl
 - strip-license-man.pl
 - strip-license-script.pl

all of which can be found in the [aforementioned gist](https://gist.github.com/epipping/33220afc91b53bad68c94bf5c49cf2de), strip Apple-style copyright notices from C-style code, man-pages(*), and scripts, respectively.

(*) or rather the format they are typically written in. groff, nroff, troff... I don't know.

git-diff has a feature called textconv which can call a program to turns two files into human-readable
form before performing the diff, which is precisely what we'd want here. It's rather slow in our case so that it
makes sense to use caching, though. To enable textconv via the above scripts, after cloning
*xnu-kernel-sources-x86*, please follow these three steps:

1. Download the three aforementioned scripts, put them somewhere (I will use `$HOME/Documents/XNU-Kernel` for this example), make them executable, and install the perl module `File::Slurp` if necessary

2. Create the file `xnu-kernel-sources-x86/.git/info/attributes` and fill it with the content

```
*.2               diff=apple-xnu-man
*.3               diff=apple-xnu-man
*.9               diff=apple-xnu-man
*.c               diff=apple-xnu-c
*.cpp             diff=apple-xnu-c
*.d               diff=apple-xnu-c
*.defs            diff=apple-xnu-c
*.h               diff=apple-xnu-c
*.h.template      diff=apple-xnu-c
*.m               diff=apple-xnu-c
*.pl              diff=apple-xnu-script
*.py              diff=apple-xnu-script
*.s               diff=apple-xnu-c
*.sh              diff=apple-xnu-script
*.y               diff=apple-xnu-c
Makefile          diff=apple-xnu-script
Makefile.template diff=apple-xnu-script
```

Append the following to the file `xnu-kernel-sources-x86/.git/config`:

```
[diff "apple-xnu-c"]
    textconv      = $HOME/Documents/XNU-Kernel/strip-license-c.pl
    cachetextconv = true
[diff "apple-xnu-script"]
    textconv      = $HOME/Documents/XNU-Kernel/strip-license-script.pl
    cachetextconv = true
[diff "apple-xnu-man"]
    textconv      = $HOME/Documents/XNU-Kernel/strip-license-man.pl
    cachetextconv = true
```

If everything went according to plan,
```shell
git diff macOS-10.8 macOS-10.9 -- bsd/sys/
```
should now no longer show any Apple copyright headers.

Please note that
- caching will naturally only have an effect once a command like the above is invoked the second time,
- `git diff --stat` will not put textconv to use; for the same effect, you can install the `diffstat` tool an use `git diff | diffstat`,
- `git grep` can be made to put textconv to use via `git grep --textconv`.