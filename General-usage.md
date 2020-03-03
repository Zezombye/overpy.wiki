# Installation

- Download VS Code: https://code.visualstudio.com/download
- Install the extension: <br>![owo](https://i.imgur.com/Nc4c2Aw.png)

# Decompiling your code

Press Ctrl+Shift+P, then type "decompile". The "Decompile" command should pop up: ![owo](https://i.imgur.com/jzfo2Bj.png)

You will then be able to paste your workshop code, but also to specify names for global and player variables: <br>![owo](https://i.imgur.com/d8tDN2l.png)

Once you click on "decompile", a save prompt will pop up; just select the location where you wish to create the file. ![owo](https://i.imgur.com/V7v33j3.png)

If everything goes well, you will be able to start coding in OverPy: ![owo](https://i.imgur.com/QaPn8pF.png)

Decompiling then compiling a gamemode, without any changes, should yield the same effective gamemode (unless you use dynamic gotos; see #129).

# Compiling

Press the "Compile" button at the top right: <br>![owo](https://i.imgur.com/RSrn3tz.png)

You can also save the file to trigger a compilation (can be disabled in the options).

If everything goes right, you should get a success notification, and the content of the code is copied into your clipboard. Else, you will get an error: <br>![owo](https://i.imgur.com/G72LoAk.png)

# Notes

It is recommended that you set VS Code to generate new files in LF mode, as OverPy does not support CRLF mode. To do so, go to Files -> Preferences -> type "eol" in the search box -> change from "auto" to "\n".<br>![owo](https://i.imgur.com/pSxAc71.png)