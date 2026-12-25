# Raw code / shellcode module

Opens machine code without a container: shellcode, exploit payloads, boot sectors, firmware blobs. Files named `.sc`, `.shellcode`, `.bin` or `.raw` are read as x86-64 (or x86 when the name contains `x86`, `i386` or `32`). Put the load address into the name, e.g. `payload@0x401000.bin`.
