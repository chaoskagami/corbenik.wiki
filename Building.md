Okay, first thing's first. I can't support compiling on Windows. Use Linux. The repo abuses symbolic links, relies on certain software being present which isn't with devkitPro, and has host tools which are untested on Windows.

Therefore, do NOT attempt to use Windows to compile this. No, I will not port the build scripts to Windows. If you want to fix it without invasive changes, be my guest and make a PR. If I deem the maintenance cost too high, I'll tell you.

It may or may not compile with an OSX based cross compiler. I dunno.

You'll need the following to compile:

 * git
 * python2
 * arm-none-eabi-gcc (as in, devkitarm's)
 * bash (as /bin/bash)
 * ctrulib (from git)

To clone: use `git clone`. There's no submodules at the moment, but there may be someday.

To build: run `make`. Output is in `out`. Done. Optionally, parallel make works so pass `-jN` to speed up things.

Not every revision is 100% guaranteed to build. I'll set up a CI eventually.


Common crap-outs
---------------------

`/usr/bin/env: python2: no such file or directory`

Figure out what python 2.7 is named on your system and edit the shebang in `host/bytecode_asm.py` accordingly.