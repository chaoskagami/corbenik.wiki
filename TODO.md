Next
-------------

 * Finish adding function call menus, and convert the toplevel menu to use the new menu code like patches/options.

Shortterm
-------------
 
 * Rewrite the assembler in C with proper tokenization, parsing, labelling, macros etc. This is going on in the asm-rewrite branch, and you shouldn't compile it. It doesn't work yet. I'll merge to master when I finish.

Longterm
-------------
 * Change some stdlib functions to more closely imitate their userland counterparts.
 * Possibly convert menus to kconfig-style fragments.
 * Make config file for corbenik plaintext. Nobody likes binary configs. They suck. Massively. Especially when you fuck up a setting and need to change it on something that isn't a 3ds.