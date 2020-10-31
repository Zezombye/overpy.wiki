Most function names in OverPy follow these rules: 

1. The function name is camelCased: `Create Effect` -> `createEffect`.
2. Functions that take a player, or player array, as the first argument are member functions:<br> `Teleport(Event Player, Vector(1,2,3))` -> `eventPlayer.teleport(vect(1,2,3))`.<br>Exceptions are `kill()`, `heal()` and `damage()`.
3. Event-related variables are keywords:<br>`Event Was Critical Hit` -> `eventWasCriticalHit`.<br>They have a special color in the VS Code extension.
4. Function names are sometimes modified to better reflect how they would be in an actual programming language: <br>`Control Mode Scoring Percentage` -> `getControlScorePercentage()`,<br>`Count Of(array)` -> `len(array)`.
5. Functions to get constants such as `Hero`, `Map` or `Gamemode` are replaced by enums:<br>`Hero(Ana)` -> `Hero.ANA`.

It is advised to rely on the VS Code autocompletion. If you cannot find a function name, decompile the workshop function to get the OverPy name.

The list of functions that just have the name change applied are [here](https://github.com/Zezombye/overpy/blob/master/FUNCTIONS.md).

Below are the functions that have a special syntax. The italic words indicate arguments; these should be replaced by the appropriate arguments.

## Math and Boolean operators

OverPy follows the same operator precedence as [python's](https://docs.python.org/3/reference/expressions.html#operator-precedence). 

Workshop function | OverPy representation
----------------- | ---------------
<code>And(<i>op1</i>, <i>op2</i>)</code> | <code><i>op1</i> and <i>op2</i></code>
<code>Or(<i>op1</i>, <i>op2</i>)</code> | <code><i>op1</i> or <i>op2</i></code>
<code>Not(<i>op1</i>)</code> | <code>not <i>op1</i></code>
<code>Compare(<i>op1</i>, <i>operator</i>, <i>op2</i>)</code> | <code><i>op1</i> <i>operator</i> <i>op2</i></code>
<code>Add(<i>op1</i>, <i>op2</i>)</code> | <code><i>op1</i> + <i>op2</i></code>
<code>Subtract(<i>op1</i>, <i>op2</i>)</code> | <code><i>op1</i> - <i>op2</i></code>
<code>Multiply(<i>op1</i>, <i>op2</i>)</code> | <code><i>op1</i> * <i>op2</i></code>
<code>Divide(<i>op1</i>, <i>op2</i>)</code> | <code><i>op1</i> / <i>op2</i></code>
<code>Modulo(<i>op1</i>, <i>op2</i>)</code> | <code><i>op1</i> % <i>op2</i></code>
<code>Raise To Power(<i>op1</i>, <i>op2</i>)</code> | <code><i>op1</i> ** <i>op2</i></code>
<code>If-Then-Else(<i>condition</i>, <i>op1</i>, <i>op2</i>)</code> | <code><i>op1</i> if <i>condition</i> else <i>op2</i></code>

## Variables

Workshop function | OverPy representation
----------------- | ---------------
<code>Global Variable(<i>variable</i>)</code> | <code><i>variable</i></code>
<code>Set Global Variable(<i>variable</i>, <i>value</i>)</code> | <code><i>variable</i> = <i>value</i></code>
<code>Modify Global Variable(<i>variable</i>, Add, <i>value</i>)</code> | <code><i>variable</i> += <i>value</i></code> <a href="#note-var-1" id="noteref-var-1"><sup>1</sup></a>
<code>Modify Global Variable(<i>variable</i>, Append To Array, <i>value</i>)</code> | <code><i>variable</i>.append(<i>value</i>)</code>
<code>Modify Global Variable(<i>variable</i>, Divide, <i>value</i>)</code> | <code><i>variable</i> /= <i>value</i></code>
<code>Modify Global Variable(<i>variable</i>, Max, <i>value</i>)</code> | <code><i>variable</i> max= <i>value</i></code>
<code>Modify Global Variable(<i>variable</i>, Min, <i>value</i>)</code> | <code><i>variable</i> min= <i>value</i></code>
<code>Modify Global Variable(<i>variable</i>, Modulo, <i>value</i>)</code> | <code><i>variable</i> %= <i>value</i></code>
<code>Modify Global Variable(<i>variable</i>, Raise To Power, <i>value</i>)</code> | <code><i>variable</i> **= <i>value</i></code>
<code>Modify Global Variable(<i>variable</i>, Remove From Array By Index, <i>value</i>)</code> | <code>del <i>variable</i>[<i>value</i>]</code>
<code>Modify Global Variable(<i>variable</i>, Remove From Array By Value, <i>value</i>)</code> | <code><i>variable</i>.remove(<i>value</i>)</code> <a href="#note-var-2" id="noteref-var-2"><sup>2</sup></a>
<code>Modify Global Variable(<i>variable</i>, Subtract, <i>value</i>)</code> | <code><i>variable</i> -= <i>value</i></code> <a href="#note-var-3" id="noteref-var-3"><sup>3</sup></a>

<a id="note-var-1" href="#noteref-var-1"><sup>1</sup></a> <code><i>variable</i>++</code> can be used if <code><i>value</i></code> is 1.  
<a id="note-var-2" href="#noteref-var-2"><sup>2</sup></a> Unlike Python, this removes all occurrences of the value in the specified array.  
<a id="note-var-3" href="#noteref-var-3"><sup>3</sup></a> <code><i>variable</i>--</code> can be used if <code><i>value</i></code> is 1.  

For player variables, <code><i>player</i>.</code> is prepended to the variable. For array indexes, <code>[<i>index</i>]</code> is appended to the variable. For example:

Workshop function | OverPy representation
----------------- | ---------------
<code>Player Variable(<i>player</i>, <i>variable</i>)</code> | <code><i>player</i>.<i>variable</i></code>
<code>Set Global Variable At Index(<i>variable</i>, <i>index</i>, <i>value</i>)</code> | <code><i>variable</i>[<i>index</i>] = <i>value</i></code>
<code>Set Player Variable(<i>player</i>, <i>variable</i>, <i>value</i>)</code> | <code><i>player</i>.<i>variable</i> = <i>value</i></code>
<code>Set Player Variable At Index(<i>player</i>, <i>variable</i>, <i>index</i>, <i>value</i>)</code> | <code><i>player</i>.<i>variable</i>[<i>index</i>] = <i>value</i></code>
<code>Modify Global Variable At Index(<i>variable</i>, <i>index</i>, Add, <i>value</i>)</code> | <code><i>variable</i>[<i>index</i>] += <i>value</i></code>
<code>Modify Player Variable(<i>player</i>, <i>variable</i>, Add, <i>value</i>)</code> | <code><i>player</i>.<i>variable</i> += <i>value</i></code>
<code>Modify Player Variable At Index(<i>player</i>, <i>variable</i>, <i>index</i>, Add, <i>value</i>)</code> | <code><i>player</i>.<i>variable</i>[<i>index</i>] += <i>value</i></code>

## Arrays

Workshop function | OverPy representation
----------------- | ---------------
<code>Append To Array(<i>array</i>, <i>value</i>)</code> | <code><i>array</i>.concat(<i>value</i>)</code>
<code>Remove From Array(<i>array</i>, <i>value</i>)</code> | <code><i>array</i>.exclude(<i>value</i>)</code>
<code>Index Of Array Value(<i>array</i>, <i>value</i>)</code> | <code><i>array</i>.index(<i>value</i>)</code>
<code>Empty Array</code> | <code>[]</code>
<code>Sorted Array(<i>array</i>, <i>valueRankFunction</i>)</code> | <code>sorted(<i>array</i>, lambda <i>elem</i>: <i>valueRankFunction</i>)</code> <a href="#note-array-3" id="noteref-array-3"><sup>1</sup></a>
<code>Mapped Array(<i>array</i>, <i>mappingFunction</i>)</code> | <code>[<i>mappingFunction</i> for <i>elem</i> in <i>array</i>]</code> <a href="#note-array-3"><sup>1</sup></a> <a href="#note-array-5"><sup>3</sup></a>
<code>Filtered Array(<i>array</i>, <i>condition</i>)</code> | <code>[<i>elem</i> for <i>elem</i> in <i>array</i> if <i>condition</i>]</code> <a href="#note-array-3"><sup>1</sup></a>
<code>Is True For All(<i>array</i>, <i>condition</i>)</code> | <code>all([<i>condition</i> for <i>elem</i> in <i>array</i>])</code> <a href="#note-array-3"><sup>1</sup></a>
<code>Is True For Any(<i>array</i>, <i>condition</i>)</code> | <code>any([<i>condition</i> for <i>elem</i> in <i>array</i>])</code> <a href="#note-array-3"><sup>1</sup></a>
<code>Array Slice(<i>array</i>, <i>start</i>, <i>length</i>)</code> | <code><i>array</i>.slice(<i>start</i>, <i>length</i>)</code> <a href="#note-array-4" id="noteref-array-4"><sup>2</sup></a>
<code>Array Contains(<i>array</i>, <i>value</i>)</code> | <code><i>array</i> in <i>value</i></code>
<code>Value In Array(<i>array</i>, <i>index</i>)</code> | <code><i>array</i>[<i>index</i>]</code>
<code>First Of(<i>array</i>)</code> | <code><i>array</i>[0]</code>
<code>Last Of(<i>array</i>)</code> | <code><i>array</i>.last()</code>

<a id="note-var-3" href="#noteref-var-3"><sup>1</sup></a> <code><i>elem</i></code> represents the <code>Current Array Element</code> workshop value. It must be given a name (usually <code>i</code> or <code>x</code>).  
<a id="note-var-4" href="#noteref-var-4"><sup>2</sup></a> Python's slice syntax <code>[start:end]</code> is not used because the workshop slice is start/length instead of start/end.  
<a id="note-var-5" href="#noteref-var-5"><sup>3</sup></a> A mapped array containing a filtered array can be combined using Python's syntax: `Mapped Array(Filtered Array(A, Current Array Element == B), Current Array Element + 2)` -> `[i+2 for i in A if i == B]`.

The `Current Array Index` can be specified with another parameter, that is placed after `Current Array Element`, separated by a comma. For example:

`[elem+index for elem, index in array]`

Or, to reverse an array:

`sorted(array, lambda _, i: -i)`

Note that the `Current Array Element` is specified by an underscore, as it is not used.

## Control flow

Workshop function | OverPy representation
----------------- | ---------------
<code>Skip(<i>constant</i>)</code> | <code>goto <i>label</i></code> <a href="#note-ctrl-1" id="noteref-ctrl-1"><sup>1</sup></a>
<code>Skip(<i>variable</i>)</code> | <code>goto loc+<i>variable</i></code>
<code>Skip If(<i>constant</i>, <i>condition</i>)</code> | <code>if <i>condition</i>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;goto <i>label</i></code> <a href="#note-ctrl-1"><sup>1</sup></a>
<code>Skip If(<i>variable</i>, <i>condition</i>)</code> | <code>if <i>condition</i>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;goto loc+<i>variable</i></code>
<code>Abort</code> | <code>return</code>
<code>Abort If(<i>condition</i>)</code> | <code>if <i>condition</i>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>Abort If Condition Is False</code> | <code>if not RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>Abort If Condition Is True</code> | <code>if RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>If(<i>condition</i>)</code> | <code>if <i>condition</i>:</code>
<code>Else If(<i>condition</i>)</code> | <code>elif <i>condition</i>:</code>
<code>Else</code> | <code>else:</code>
<code>For Global Variable(<i>variable</i>, <i>start</i>, <i>stop</i>, <i>step</i>)</code> | <code>for <i>variable</i> in range(<i>start</i>, <i>stop</i>, <i>step</i>):</code>
<code>For Player Variable(<i>player</i>, <i>variable</i>, <i>start</i>, <i>stop</i>, <i>step</i>)</code> | <code>for <i>player</i>.<i>variable</i> in range(<i>start</i>, <i>stop</i>, <i>step</i>):</code>
<code>End</code> | *unindent*
<code>Loop</code> |<code>while true</code> <a href="#note-ctrl-3" id="noteref-ctrl-3"><sup>2</sup></a><br>*or*<br><code>goto RULE_START</code>
<code>Loop If(<i>condition</i>)</code> | <code>while <i>condition</i></code> <a href="#note-ctrl-3"><sup>2</sup></a><br>*or*<br><code>if <i>condition</i>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;goto RULE_START</code>
<code>Loop If Condition Is False</code> | <code>while not RULE_CONDITION</code> <a href="#note-ctrl-3"><sup>2</sup></a><br>*or*<br><code>if not RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;goto RULE_START</code>
<code>Loop If Condition Is True</code> | <code>while RULE_CONDITION</code> <a href="#note-ctrl-3"><sup>2</sup></a><br>*or*<br><code>if RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;goto RULE_START</code>
<code>While(<i>condition</i>)</code> | <code>while <i>condition</i>:</code>


<a id="note-ctrl-1" href="#noteref-ctrl-1"><sup>1</sup></a> <code><i>label</i></code> represents the label that the <code>goto</code> instruction will jump to. Labels are an alphanumeric word followed by a colon, such as <code>lbl_0:</code>. They can only be placed after the <code>goto</code> statement, in the same rule.  
<a id="note-ctrl-3" href="#noteref-ctrl-3"><sup>2</sup></a> The <code>while</code> instruction is only used if not within another block; in that case, a <code>do:</code> instruction must be added at the beginning of the rule, with the necessary indentation. Note that the <code>while</code> instruction has no colon at the end.  

## Raycasts

Workshop function | OverPy representation
----------------- | ---------------
<code>Raycast Hit Normal(<i>start</i>, <i>end</i>, <i>include</i>, <i>exclude</i>, <i>includePlayerObjects</i>)</code> | <code>raycast(<i>start</i>, <i>end</i>, <i>include</i>, <i>exclude</i>, <i>includePlayersObjects</i>).getNormal()</code>
<code>Raycast Hit Player(<i>start</i>, <i>end</i>, <i>include</i>, <i>exclude</i>, <i>includePlayerObjects</i>)</code> | <code>raycast(<i>start</i>, <i>end</i>, <i>include</i>, <i>exclude</i>, <i>includePlayersObjects</i>).getPlayerHit()</code>
<code>Raycast Hit Position(<i>start</i>, <i>end</i>, <i>include</i>, <i>exclude</i>, <i>includePlayerObjects</i>)</code> | <code>raycast(<i>start</i>, <i>end</i>, <i>include</i>, <i>exclude</i>, <i>includePlayersObjects</i>).getHitPosition()</code>

## Chase

Workshop function | OverPy representation
----------------- | ---------------
<code>Chase Global Variable At Rate(<i>variable</i>, <i>destination</i>, <i>rate</i>, <i>reevaluation</i>)</code> | <code>chase(<i>variable</i>, <i>destination</i>, rate=<i>rate</i>, <i>reevaluation</i>)</code>
<code>Chase Global Variable Over Time(<i>variable</i>, <i>destination</i>, <i>duration</i>, <i>reevaluation</i>)</code> | <code>chase(<i>variable</i>, <i>destination</i>, duration=<i>duration</i>, <i>reevaluation</i>)</code>
<code>Chase Player Variable At Rate(<i>player</i>, <i>variable</i>, <i>destination</i>, <i>rate</i>, <i>reevaluation</i>)</code> | <code>chase(<i>player</i>.<i>variable</i>, <i>destination</i>, rate=<i>rate</i>, <i>reevaluation</i>)</code>
<code>Chase Player Variable Over Time(<i>player</i>, <i>variable</i>, <i>destination</i>, <i>duration</i>, <i>reevaluation</i>)</code> | <code>chase(<i>player</i>.<i>variable</i>, <i>destination</i>, duration=<i>duration</i>, <i>reevaluation</i>)</code>
<code>Stop Chasing Global Variable(<i>variable</i>)</code> | <code>stopChasingVariable(<i>variable</i>)</code>
<code>Stop Chasing Player Variable(<i>player</i>, <i>variable</i>)</code> | <code>stopChasingVariable(<i>player</i>.<i>variable</i>)</code>

## Rounding

Workshop function | OverPy representation
----------------- | ---------------
<code>Round To Integer(<i>value</i>, Up)</code> | <code>ceil(<i>value</i>)</code>
<code>Round To Integer(<i>value</i>, Down)</code> | <code>floor(<i>value</i>)</code>
<code>Round To Integer(<i>value</i>, To Nearest)</code> | <code>round(<i>value</i>)</code>

## Vectors

Workshop function | OverPy representation
----------------- | ---------------
<code>X Component Of(<i>vector</i>)</code> | <code><i>vector</i>.x</code>
<code>Y Component Of(<i>vector</i>)</code> | <code><i>vector</i>.y</code>
<code>Z Component Of(<i>vector</i>)</code> | <code><i>vector</i>.z</code>


## Subroutines

Workshop function | OverPy representation
----------------- | ---------------
<code>Call Subroutine(<i>subroutine</i>)</code> | <code><i>subroutine</i>()</code>
<code>Start Rule(<i>subroutine</i>, <i>behavior</i>)</code> | <code>async(<i>subroutine</i>, <i>behavior</i>)</code>

## Strings

Workshop function | OverPy representation
----------------- | ---------------
<code>Custom String("{0}abc{1}", <i>arg1</i>, <i>arg2</i>)</code> | <code>"{0}abc{1}".format(<i>arg1</i>, <i>arg2</i>)</code>
<code>String("{0}abc{1}", <i>arg1</i>, <i>arg2</i>)</code> | <code>l"{0}abc{1}".format(<i>arg1</i>, <i>arg2</i>)</code>
<code>String Slice(<i>str</i>, <i>start</i>, <i>length</i>)</code> | <code><i>str</i>.substring(<i>start</i>, <i>length</i>)</code>

## Workshop Settings

Workshop function | OverPy representation
----------------- | ---------------
<code>Workshop Setting Integer(<i>category</i>, <i>name</i>, <i>default</i>, <i>min</i>, <i>max</i>, <i>sortOrder</i>)</code> | <code>createWorkshopSetting(int[<i>min</i>:<i>max</i>], <i>category</i>, <i>name</i>, <i>default</i>, <i>sortOrder</i>)</code>
<code>Workshop Setting Real(<i>category</i>, <i>name</i>, <i>default</i>, <i>min</i>, <i>max</i>, <i>sortOrder</i>)</code> | <code>createWorkshopSetting(float[<i>min</i>:<i>max</i>], <i>category</i>, <i>name</i>, <i>default</i>, <i>sortOrder</i>)</code>
<code>Workshop Setting Toggle(<i>category</i>, <i>name</i>, <i>default</i>, <i>sortOrder</i>)</code> | <code>createWorkshopSetting(bool, <i>category</i>, <i>name</i>, <i>default</i>, <i>sortOrder</i>)</code>
<code>Workshop Setting Combo(<i>category</i>, <i>name</i>, Array(<i>opt1</i>, <i>opt2</i>), <i>default</i>, <i>sortOrder</i>)</code> | <code>createWorkshopSetting(enum[<i>opt1</i>, <i>opt2</i>], <i>category</i>, <i>name</i>, <i>default</i>, <i>sortOrder</i>)</code>
<code>Workshop Setting Hero(<i>category</i>, <i>name</i>, <i>default</i>, <i>sortOrder</i>)</code> | <code>createWorkshopSetting(Hero, <i>category</i>, <i>name</i>, <i>default</i>, <i>sortOrder</i>)</code>

Types such as `unsigned int` (0 to infinity), `signed int` (-infinity to 0), or `int` (-infinity to +infinity) can also be used (same for `float`).

## Functions that accept alternative representations

Workshop function | OverPy representation
----------------- | ---------------
<code>Wait(<i>time</i>, <i>behavior</i>)</code> | <code>wait(<i>time</i>, <i>behavior</i>)</code>
<code>Wait(<i>time</i>, Ignore Condition)</code> | <code>wait(<i>time</i>)</code>
<code>Wait(0.016, Ignore Condition)</code> | <code>wait()</code>
<code>Create HUD Text(..., <i>header</i>, <i>subheader</i>, <i>text</i>, ...)</code> | <code>hudText(..., <i>header</i>, <i>subheader</i>, <i>text</i>, ...)</code>
<code>Create HUD Text(..., <i>header</i>, null, null, ...)</code> | <code>hudHeader(..., <i>header</i>, ...)</code>
<code>Create HUD Text(..., null, <i>subheader</i>, null, ...)</code> | <code>hudSubheader(..., <i>subheader</i>, ...)</code>
<code>Create HUD Text(..., null, null, <i>text</i>, ...)</code> | <code>hudSubtext(..., <i>text</i>, ...)</code>