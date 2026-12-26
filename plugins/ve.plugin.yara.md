# YARA rule maker

Writes a YARA rule for a function (addresses and distances become wildcards, so that it finds other builds too) or for the whole program from its own texts.

On a function: a rule with its code as a pattern. Distances of calls and jumps, addresses and large numbers are wildcards. On the program: a rule with up to 20 texts of its own; two thirds of them have to occur.

Try the rule on files it must not match before you use it widely.

Created by Marlon Ciesielski.
