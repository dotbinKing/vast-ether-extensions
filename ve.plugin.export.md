# Disassembler export

Takes your work to other tools: functions, your renames, labels and comments become

- an **IDA Pro** Python script (`idc`),
- a **Ghidra** script (Jython / PyGhidra),
- a **Binary Ninja** Python script,
- a **rizin / radare2** script,
- an **x64dbg** database (`.dd64`),
- and plain **JSON**.

Addresses are rebased automatically, so the scripts also work when the other tool loads the program at a different base. Save the file and run it in the target tool.

Permissions: read the binary, read the analysis, read project notes (labels and comments). No network, no files.
