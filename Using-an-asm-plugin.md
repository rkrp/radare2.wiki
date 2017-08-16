## `r_asm` Plugin

An `asm` plugin implements the assembly and disassembly for a particular file format. 

We will be writing only the disassembler method for the llvm `asm` plugin. 

## Creating test files

To create a test LLVM BitCode file, the easiest way is to compile `C` source to LLVM BC.

Make sure that LLVM is already installed in your system.

    sudo apt install llvm

We can use `clang` to compile `C` source to llvm bc.

    clang -O3 -emit-llvm test.c -c -o test.bc

We can make use of `test.bc` to functionally test our disassembler. 

## Disassembly

To view the disassembly using the built-in LLVM disassembler one can use,

    llvm-dis -color -o=- hello.bc

The plugin is present at `libr/asm/p/asm_llvm.py`

For now, it has got only dummy implementation for disassembly.

The return value is a list, with two elements. 
 - The first element shows how many bytes of `buf` has been disassembled. 
 - The second element is a string which is the corresponding disassembly - opcode with operands 

The plugin can be registered and triggered by the following command

    r2 -a llvm -I asm_llvm.py ~/test.bc

This will open up r2 shell, setting the architecture to `llvm` and load the `asm_llvm` plugin. Run the following commands in the r2 shell to check the disassembly.

    pd