# Damaged or dumped PE

Opens Windows programs whose header was erased or damaged, and images copied out of memory, where the sections lie at their addresses instead of their places in the file.

Unpackers and memory dumps leave programs behind that no tool opens any more: `MZ` or `PE` overwritten, sections laid out as in memory. The module finds what is left of the header, says which of the two it is, and opens the file. Imports that were filled in at run time are plain addresses there.

Created by Marlon Ciesielski.
