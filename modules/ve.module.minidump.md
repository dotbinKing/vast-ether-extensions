# Windows minidump

Opens dumps of a process (.dmp, .mdmp) as a program: all stored memory at its address, sections and exports of the loaded modules, and the place of the error as the entry. For applications, x64 and x86.

Open the `.dmp` file like a program. The entry is where the error happened; the functions of the loaded modules have their names. A dump written with full memory shows the code of the program, a small one often only stacks and some lines around the error.

Dumps of the kernel are not read.

Created by Marlon Ciesielski.
