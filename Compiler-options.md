Compiler options begin with the `#!` operator, not indented.

# #!include

Inserts the text of the specified file. The file path can be relative; if so, it is relative to the main file. For example:

```hs
#!include "heroes/zenyatta.opy"
#!include "../main.opy"
```

# #!mainFile

Specifies an .opy file as the main file (implying the current file is a module). This directive MUST be placed at the very beginning of the file. For example:

```hs
#!mainFile "../main.opy"
```

# #!obfuscate

Obfuscates the resulting code. This directive assumes all your code is in the overpy file, meaning you should not combine the generated code with code that is only in the workshop GUI.

Usage of this directive will result in a size increase, and a very low performance decrease, but should not in any case alter how the existing code functions. (if it does, please report that as a bug)

The following obfuscation methods are applied:

- Rule filling: 2500 empty rules are inserted, making it impossible to view the gamemode within the workshop UI. It must be copy-pasted to be able to be edited (you can then apply various anti copy-paste integrity checks).
- Comment removing: all rule titles are replaced with the empty string.
- Variable barcoding: all variable names are replaced with a combination of capital i and lowercase L.
- Character replacement: characters in custom strings are replaced with special characters that display in Overwatch, but not text editors.
- Value replacement: some values, such as heroes, are replaced with other values that compute to the original value.

# #!suppressWarnings

Suppresses the specified warnings globally across the program. Warnings must be separated by a space. Example:

```hs
#!suppressWarnings w_type_check w_unsuitable_event
```