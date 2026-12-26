# Crypto finder

Names the cryptography built into a program by its tables, constants and curves (AES, SHA, MD5, DES, Blowfish, ChaCha20, SM4, Ed25519, …), with address and function, and finds stored keys and certificates. Says what is outdated.

Run it on the program. Every algorithm becomes a finding with the places of its tables; the tables are named in the listing. `….crypto.csv` lists everything.

The tables are calculated from their definitions, so AES in any endianness and with round tables is found. Cryptography the program takes from Windows or a library is not built in and does not show here: look at the imports.

Created by Marlon Ciesielski.
