On Windows systems, you'll want to use WSL or other unix emulator (such as cygwin).

On Unix systems:

This is an unofficial branch of `binutils`, as such we'll have to build from source.

First, clone the repository somewhere on your system:

```bash
$ git clone https://github.com/ETC-A/etca-binutils-gdb.git
```

Navigate to the new clone, and simply configure and build!

```bash
$ cd etca-binutils-gdb
$ ./configure --target=etca-elf
$ make
$ make install
```

You may run into issues that we didn't, as our systems were setup for this kind of development already. Please let us know in Discord if you're getting an error message that you don't understand. Most likely, you'll need to install a development or system package that is missing.

Packages that have been reported as being required: `gcc gdb make libmpc-dev texinfo bison`

By default, this will produce a suite of executables named `etca-elf-*`, for example `etca-elf-as` and `etca-elf-objdump`. `make install` will put them somewhere that should be on your path. I believe you can configure where with `--prefix` or `--install-prefix` on the configure script.

Now, to assemble and link one or more files to a binary object suitable for use in a TC file loader, use the following sequence:
```bash
$ etca-elf-as file1.s -o file1.o
...
$ etca-elf-as fileN.s -o fileN.o
$ etca-elf-ld file1.o ... fileN.o -oprogram.lo
$ etca-elf-objcopy -O binary program.lo program # note that -O here is a capital O!
```

Add command-line options to `etca-elf-as` as necessary; see the `etca-elf-as --help`.

If you want an ELF executable instead of a raw binary, simply omit the `etca-elf-objcopy` invocation. If you want something suitable for being pasted into a TC program component, you will require the assistance of a wrapper script; please see [etca-asm](https://github.com/ETC-A/etca-asm).