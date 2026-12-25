# VAST ETHER extensions

Plugins, modules and themes for [VAST ETHER](https://github.com/dotbinKing/vast-ether). VAST ETHER installs its core functions and the Obsidian and Light themes only; everything here is optional.

In VAST ETHER open *Modules & Plugins → Get extensions*, choose *Refresh sources*, tick what you need and choose *Download & install*. Installed extensions start switched off: *Activate* them when you need them (a plugin switches on the modules it needs). This repository is the **native source**.

| Folder | What it holds |
| --- | --- |
| [`plugins/`](plugins) | Functions: [CTF helpers](plugins/ve.plugin.ctf.md), [indicators of compromise](plugins/ve.plugin.ioc.md), [export to other tools](plugins/ve.plugin.export.md) |
| [`modules/`](modules) | File formats: [raw machine code](modules/ve.module.shellcode.md) |
| [`themes/`](themes) | Looks: [Anti-Matter](themes/ve.themes.anti-matter.md), [Bytes from Hell](themes/ve.themes.bytes-from-hell.md), [Classic](themes/ve.themes.classic.md), [Crystal Clear](themes/ve.themes.crystal-clear.md), [Gray Crow](themes/ve.themes.gray-crow.md), [Neon pack](themes/ve.themes.neon-pack.md), [Rabbit Hole](themes/ve.themes.rabbit-hole.md) |

VAST ETHER is for applications on Windows and Linux. Kernel research is not part of it any more, so its packages are gone from here.

Every package is signed with the VAST ETHER publisher key (`47769a0b7b49abaf`). `index.json` lists every package with its SHA-256 and what it needs; VAST ETHER checks both after the download. Regenerate it after adding packages (VAST ETHER 1.2.0 or newer reads the folders):

```
vether plugin index . --base-url https://github.com/dotbinKing/vast-ether-extensions/raw/main
```

Created by Marlon Ciesielski.
