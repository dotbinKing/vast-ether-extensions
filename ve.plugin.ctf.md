# CTF helper

Finds flags and rebuilds password checks, so CTF reversing challenges go faster.

- **Whole binary:** flag patterns (`flag{…}`, `picoCTF{…}`, `HTB{…}` and more), Base64, hex, ROT13 and reversed encodings, and flags hidden with a single-byte XOR key (all 255 keys are tried).
- **One function:** rebuilds strings that are checked character by character (`cmp byte …, 0x66`) or built on the stack, and points out XOR keys used for decoding.

Permissions: read the binary, read the analysis. No network, no files.
