Example programs are provided in different languages for both CPC and Raspberry Pi.

For the CPC the libraries created for the BCPL and C (SDCC/CPCTelera) environments can be used directly in your own programs.

## BCPL

The BCPL library is provided as source and assembled into `INLINE` statements in BCPL library: [fifolib.b](https://github.com/revaldinho/cpc-cplink/blob/master/sw/cpc_bcpl/fifolib.b)

To recreate from source you need to have the [z80asm assembler](https://www.nongnu.org/z80asm/) installed.

All assembler source files for the library are provided in the `sw/cpc_bcpl/asm folder`. Running the Makefile in this folder will assemble all the code creating individual listing files, and then a utility will turn these listings into the required `INLINE` format for the Arnor compiler.

Including the library in your BCPL requires just one import line at the top of the file, as shown in the fifo.b example:

`GET "fifolib.b"`


## C

The C library is provided as an [assembler source file](https://github.com/revaldinho/cpc-cplink/blob/master/sw/cpc_cpct/fifo/src/firmware.s) together with a [C header file](https://github.com/revaldinho/cpc-cplink/blob/master/sw/cpc_cpct/fifo/src/firmware.h).

