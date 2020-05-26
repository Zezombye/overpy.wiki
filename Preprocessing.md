Preprocessing is an important part of OverPy and allows extending its power way beyond the limitations of the workshop.

# Normal macros 

Normal macros are declared with the `#!define` directive:

```
#!define TEAM_HUMANS 1
#!define TEAM_ZOMBIES 2
```

This is primarly useful for declaring enums or constants.

# Function macros

Function macros are declared with the `#!define` directive, but have parameters for the macro:

```
#!define setUsefulVars(x)     hasFirstInfectionPassed = x\
    currentSection = x\
    firstInfectionLoopIndex = x\
    countdownProgress = x\
    roundWinners = x
```
    
Note the usage of the backslashed lines to make a multi-line macro.

# Javascript macros

You can do script macros with the special `__script__` function. For example:

```#!define addFive(x) __script__("addfive.js")```

The content of `addfive.js` is simply `x+5` (no `return`!)

For the technical details:

- Arguments are automatically inserted into the script (in this case, `var x = 123;` would be inserted at the top of the script)
- A `vect()` function is automatically inserted, so that `vect(1,2,3)` returns an object with the correct x, y, and z properties and `toString()` function
- The script is then evaluated using `eval()`
