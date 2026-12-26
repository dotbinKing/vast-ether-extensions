# Bill of materials

Lists the libraries built into a program with their versions, from version texts, paths of Rust crates and the module list of Go, points out outdated ones, and writes CycloneDX 1.5 and CSV.

Run it on the program. `….cdx.json` is a CycloneDX 1.5 file that other tools read. A library that leaves no version text behind is not listed. "Outdated" means the version is known for a flaw or its branch gets no fixes; whether the program uses the affected part has to be checked.

Created by Marlon Ciesielski.
