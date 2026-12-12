# VAST ETHER extensions

Plugins and modules for [VAST ETHER](https://github.com/dotbinKing/vast-ether). VAST ETHER installs its core functions only; everything here is optional. In VAST ETHER open *Modules & Plugins → Get extensions*, choose *Refresh sources*, tick what you need and choose *Download & install*. Installed extensions start switched off — *Activate* them when you need them (a plugin switches on the modules it needs). This repository is the **native source**.

| Package | Kind | What it does |
|---|---|---|
| VAST ETHER – Kernel Research Extension | plugin | Kernel Research workspace for Linux and Windows kernels and drivers: interface explorer (network-reachable, pre-authentication entry points first), crash analysis, GDB/KGDB/QEMU and KD/WinDbg debugging, isolated test environments, instrumentation, Path Traveller, memory explorer, syzkaller, reports. Installs the four modules below. |
| Linux kernels | module | bzImage/vmlinux/.ko: decompression, kallsyms, BTF, configuration, DWARF, crash parsing, interfaces (used by the Kernel Research Extension) |
| Windows kernels | module | drivers and ntoskrnl: dispatch routines, IOCTLs, PDB, bug checks, dumps (used by the Kernel Research Extension) |
| GDB remote debugging | module | QEMU gdbstub and KGDB: breakpoints, registers, memory, stacks, path recording (used by the Kernel Research Extension) |
| KD / WinDbg debugging | module (Windows) | `kd.exe`: KDNET, serial pipe, crash dumps (used by the Kernel Research Extension) |
| IOC extractor | plugin | URLs, domains, IPs, e-mail, Tor, paths, pipes, registry keys, hashes and wallets; CSV, JSON and STIX 2.1 |
| Disassembler export | plugin | your names and comments as scripts for IDA Pro, Ghidra, Binary Ninja, rizin and as an x64dbg database |
| CTF helper | plugin | flags in plain, Base64, hex, ROT13, reversed or single-byte-XOR form; rebuilt character checks and stack strings |
| Entropy | plugin | byte entropy of functions and binaries; reference plugin in Rust |
| API risk | plugin | rates the calls a function makes; reference plugin in Python (needs Python 3) |
| Neon theme pack | plugin (visual) | themes Neon Noir and Amber Terminal |
| Mach-O format | module | macOS executables and libraries (x86-64, arm64, universal) |
| Raw code / shellcode | module | machine code without a container, base address from the file name |

Every package is signed with the VAST ETHER publisher key (`47769a0b7b49abaf`). `index.json` lists every package with its SHA-256 and what it needs; VAST ETHER checks both after the download. Regenerate it after adding packages (with VAST ETHER 1.0.0-beta.3 or newer):

```
vether plugin index . --base-url https://github.com/dotbinKing/vast-ether-extensions/raw/main
```

Created by Marlon Ciesielski.
