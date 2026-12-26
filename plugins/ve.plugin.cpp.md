# C++ classes

Reads the type information of Microsoft, GCC and Clang: classes, their bases and tables of virtual functions. Names the tables in the listing and draws the hierarchy (text, CSV, Mermaid).

Run it on the program. `….classes.txt` shows every class with its virtual functions, `….classes.mmd` the hierarchy as a Mermaid graph. Programs built with `/GR-` or `-fno-rtti` carry no type information. In position-independent Linux programs the pointers are filled in by the loader; there only what stands in the file is seen.

Created by Marlon Ciesielski.
