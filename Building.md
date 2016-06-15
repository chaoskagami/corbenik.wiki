Okay, first thing's first. I can't support compiling on Windows. The repo abuses symbolic links, relies on certain software being present which isn't with devkitPro, and has host tools which are untested on Windows. You're on your own. According to people on the forums, however, it builds fine on Windows with a renamed/symlinked python or changing the shebang (as documented in the section below)

It may or may not compile with an OSX based cross compiler. I dunno.

You'll need the following to compile:

 * git
 * python2
 * arm-none-eabi-gcc (as in, devkitarm's)
 * bash (as /bin/bash)
 * ctrulib (from git)

To clone: use `git clone --recursive`. Starting very soon-ish, there will be submodules. This is to prevent including other unrelated software in my repo directly.

To build: run `make`. Output is in `out`. Done. Optionally, parallel make works - I carefully specified dependencies - so you can pass `-jN` to speed it up. We are not a project that allows crapping out the second the make jobserver enters the picture.

Not every revision is 100% guaranteed to build. Most revisions lacking a tag may be incredibly unstable. I'll set up a CI eventually (and maybe my own autoupdater, IDK)

Common crap-outs
---------------------

`/usr/bin/env: python2: no such file or directory`

Figure out what python 2.7 is named on your system and edit the shebang in `host/bytecode_asm.py` accordingly.