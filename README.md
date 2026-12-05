# VAST ETHER extensions

Modules and plugins for [VAST ETHER](https://github.com/dotbinKing/vast-ether), installable with one click from *Modules & Plugins → Sources* (this repository is the **native source**).

| Package | Kind | What it does |
|---|---|---|
| IOC extractor | plugin | URLs, domains, IPs, e-mail, Tor, paths, pipes, registry keys, hashes and wallets; CSV, JSON and STIX 2.1 |
| Disassembler export | plugin | your names and comments as scripts for IDA Pro, Ghidra, Binary Ninja, rizin and as an x64dbg database |
| CTF helper | plugin | flags in plain, Base64, hex, ROT13, reversed or single-byte-XOR form; rebuilt character checks and stack strings |
| Neon theme pack | plugin (visual) | themes Neon Noir and Amber Terminal |
| Mach-O format | module | macOS executables and libraries (x86-64, arm64, universal) |
| Raw code / shellcode | module | machine code without a container, base address from the file name |

`index.json` lists every package with its SHA-256; VAST ETHER checks it after the download. Regenerate it after adding packages:

```
vether plugin index . --base-url https://github.com/dotbinKing/vast-ether-extensions/raw/main
```

Every package is signed with the publisher key of Marlon Ciesielski (Ed25519, key id `47769a0b7b49abaf`). VAST ETHER 1.0.0-beta.2 and newer trust this key out of the box and show *trusted key*.

Created by Marlon Ciesielski.
