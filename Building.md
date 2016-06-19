Okay, first thing's first. I can't support compiling on Windows. This repo abuses submodules, relies on unix-like behavior, has host tools which are untested on Windows, and you'd have to use a cygwin-based devkitPro built from source. Set up a VM or use Linux.

It may or may not compile with an OSX based setup. I dunno.

You'll need the following to compile:

 * `git`
 * `python2`
 * `arm-none-eabi-gcc` (as in, devkitarm's)
 * `gcc` / `g++` (as in a POSIX host gcc - don't ask for VS support)
 * `bash` (as `/bin/bash`)
 * ctrulib (from git)

To clone: use `git clone --recursive`.

To build: run `make`. Output is in `out`. Done. Optionally, parallel make works - I carefully specified dependencies - so you can pass `-jN` to speed it up. We are not a project that allows crapping out the second the make jobserver enters the picture.

Not every revision is 100% guaranteed to build. Most revisions lacking a tag may be incredibly unstable. I'll set up a CI eventually (and maybe my own autoupdater, IDK)

Common crap-outs
---------------------

`/usr/bin/env: python2: no such file or directory`

Figure out what python 2.7 is named on your system and fix up the shebang or name.