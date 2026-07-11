# Installation for Hackers

You need to adjust the installation process a bit if you plan on being a maintainer rather than a "casual installer."

1. You need to have `autoconf-2.69`, `aclocal-1.15.1`, and `xgettext` on your system. Those are old versions of `autoconf` and `aclocal` and probably have to be installed from source. You can find source tarballs from GNU's ftp repositories for each tool; for example there is a link [at gnu.org/software/automake](https://www.gnu.org/software/automake/#downloading) for `automake` (which includes `aclocal`). Prebuilt versions that did work for me are here: [automake](https://ftp.jaist.ac.jp/pub/GNU/automake/), [autoconf](https://ftp.jaist.ac.jp/pub/GNU/automake/)
2. You need `texinfo`; a global install of the latest version should work.
3. use `./configure --target=etca-elf --enable-maintainer-mode`

Main files of interest:

# include/opcodes/etca.h

This is conceptually the "entrypoint" header for things related to ETCa assembly. It describes lots of information about the ETCa architecture, as well as data structures used by the assembler and disassembler, etc. Any code shared by the assembler and the linker must be _declared_ here.

If you are implementing an extension that introduces new instruction formats, you'll want to add an entry to the `etca_iformat` enumeration. You'll also need to modify a procedure table in gas/config/tc-etca.c. For a new pseudoinstruction, you'll want to add an entry to the `etca_pseudo` enumeration and you'll have to modify a different procedure table in gas/config/tc-etca.c.

All base computations (including those with RI bytes) as well as FI, MO1, and MO2 formats, are lumped together under `ETCA_IF_*_ABM`. The details of picking an ABM sub-format are handled in gas/config/tc-etca.c.

# opcodes/etca-opc.c

The opcode and register tables. Any new opcodes that you want to implement will need to be added here.

If an opcode has several variations enabled by different extensions, you probably need to include several entries in the table (for example, see the macros defining conditional jumps). Different entries for opcodes with the same name **must** be consecutive, otherwise gas will abort at startup. This property is used when searching for opcode information.

# opcodes/etca-dis.c

The guts of the disassembler.

The disassembler is a fairly straightforward ad-hoc pattern-matcher to recover information about the instruction. A set of "beautifiers" (basically hooks) are then given an opportunity to adjust the information recovered. This is used for example with `push` and `pop` opcodes, as the encoding has a slot for `%sp` which shouldn't be mentioned in disassembly output (and aren't mentioned in the opcode table).

The recovered information is then matched to an `etca_opc_info` in the opcodes table, and the auxiliary information about the specific opcode in the table is used to assist in formatting it.

If you are implementing new pseudoinstructions, you should make a reasonable effort to identify them with a beautifier. Mark that the beautifier is for a pseudoinstruction (that is, ensure `no_pseudo` is 0); this way `-Mno-pseudo` can be used with the disassembler to show the actual expansion that was encoded.

# gas/config/tc-etca.h

This header is mostly just for communicating function names to GAS via defining GAS-specified macros.

# gas/config/tc-etca.c

The guts of the assembler. Pretty much all of the assembler is implemented here, excepting code that can be shared with the link-time optimizer.

Stuff you'll find here:
- command line options for gas specific to ETCa
- assembly parser
- register and opcode table initialization
- `md_assemble`, which receives a (processed) line of assembly code and assembles it

# include/elf/etca.h

This `etca.h` header describes the ELF relocation types for ETCa binary objects.

# bfd/elf32-etca.c

The guts of the ETCa-specific linker. This includes the link-time optimizer; code shared by it and the assembler should be defined here (as a reminder, though, there should be a prototype for such functions in include/opcodes/etca.h).

A "relocation" is a part of the ELF object format which indicates that a value encoded somewhere needs to be adjusted (or initialized in the first place) if the value of a label changes (or is discovered in the first place via linking). Applying a relocation should always be possible without changing the number of bytes of code involved. The "size" of a relocation is generally considered to be the difference between the addresses of the last byte it might affect and the earliest byte it might affect (and the relocation generally points to the earliest one).

However, often a symbol or immediate value is discovered to be small. This often happens when using label differences or IP-relative offsets, for example. In these cases, we can often replace a large relocation with a smaller relocation. This is called _relaxation_. ETCa, especially the pure base ISA, benefits greatly from relaxation. As a result, there are a fairly large number of relocation types and non-trivial code needed to implement them.

