Strings are written like in Python: `"string \"with quotes\""`.

To concatenate strings, the `.format()` function must be used with `{}` or `{number}` placeholders, such as `"You have {} money and {} damage %".format(eventPlayer.money, eventPlayer.damagePercent)`.

Successive strings are concatenated: `"string1""string2"` will resolve to `"string1string2"`. This is useful for macros like `"Version: " MY_GAMEMODE_VERSION`.

# String modifiers

String modifiers are placed just before the string, such as `w"fullwidth string"`. There are currently 3 string modifiers:

- The `l` string modifier specifies a localized string (`String` function in the workshop). Localized strings are not recommended as they are limited to a specific subset of predefined strings. They are only included for legacy gamemodes.
- The `w` string modifier makes the string fullwidth.
- The `b` string modifier forces, when possible, the use of the "big letters" font (Blizzard Global font).

# Strings in workshop

Custom strings in workshop are limited to 128 bytes (with UTF-8 encoding). OverPy automatically splits a string if it is more than 128 bytes. Note, however, that HUD Texts can only display a maximum of 512 bytes per string.

Strings are also limited to 3 placeholders. OverPy automatically splits the string so that each placeholder is resolved. Therefore, you can use more than 3 different placeholders in one string.

It is possible, by copy-pasting directly in the GUI, to have newlines in a custom string. However, there is currently no known way of having newlines in a custom string by copy-pasting via text. Therefore, OverPy cannot support newlines in strings.