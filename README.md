# VAST ETHER extensions

Plugins, modules and themes for [VAST ETHER](https://github.com/dotbinKing/vast-ether). VAST ETHER installs its core functions and the Obsidian and Light themes only; everything here is optional. In VAST ETHER open *Modules & Plugins → Get extensions*, choose *Refresh sources*, tick what you need and choose *Download & install*. Installed extensions start switched off — *Activate* them when you need them (a plugin switches on the modules it needs). This repository is the **native source**.


Every package is signed with the VAST ETHER publisher key (`47769a0b7b49abaf`). `index.json` lists every package with its SHA-256 and what it needs; VAST ETHER checks both after the download. Regenerate it after adding packages (with VAST ETHER 1.0.0-beta.3 or newer):

```
vether plugin index . --base-url https://github.com/dotbinKing/vast-ether-extensions/raw/main
```

Created by Marlon Ciesielski.
