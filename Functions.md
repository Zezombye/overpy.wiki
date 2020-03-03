Most function names in OverPy follow these rules:

1. The function name is camelCased: `Create Effect` -> `createEffect`.
2. Functions that take a player, or player array, as the first argument are member functions:<br> `Teleport(Event Player, Vector(1,2,3))` -> `eventPlayer.teleport(vect(1,2,3))`.<br>Exceptions are `kill()`, `heal()` and `damage()`.
3. Event-related variables are keywords:<br>`Event Was Critical Hit` -> `eventWasCriticalHit`.<br>They have a special color in the VS Code extension.
4. Function names are sometimes modified to better reflect how they would be in an actual programming language: <br>`Control Mode Scoring Percentage` -> `getControlScorePercentage()`,<br>`Count Of(array)` -> `len(array)`.
5. Functions to get constants such as `Hero`, `Map` or `Gamemode` are replaced by enums:<br>`Hero(Ana)` -> `Hero.ANA`.

It is advised to rely on the VS Code autocompletion. If you cannot find a function name, decompile the workshop function to get the OverPy name.

Below are the functions that have a special syntax. The italic words indicate arguments; these should be replaced by the appropriate arguments.

# Math and Boolean operators
Workshop function | OverPy representation
----------------- | ---------------
<code>And(<u><i>op1</i></u>, <u><i>op2</i></u>)</code> | <code><u><i>op1</i></u> and <u><i>op2</i></u></code>
<code>Or(<u><i>op1</i></u>, <u><i>op2</i></u>)</code> | <code><u><i>op1</i></u> or <u><i>op2</i></u></code>
<code>Not(<u><i>op1</i></u>)</code> | <code>not <u><i>op1</i></u></code>
<code>Compare(<u><i>op1</i></u>, <u><i>operator</i></u>, <u><i>op2</i></u>)</code> | <code><u><i>op1</i></u> <u><i>operator</i></u> <u><i>op2</i></u></code>
<code>Add(<u><i>op1</i></u>, <u><i>op2</i></u>)</code> | <code><u><i>op1</i></u> + <u><i>op2</i></u></code>
<code>Subtract(<u><i>op1</i></u>, <u><i>op2</i></u>)</code> | <code><u><i>op1</i></u> - <u><i>op2</i></u></code>
<code>Multiply(<u><i>op1</i></u>, <u><i>op2</i></u>)</code> | <code><u><i>op1</i></u> * <u><i>op2</i></u></code>
<code>Divide(<u><i>op1</i></u>, <u><i>op2</i></u>)</code> | <code><u><i>op1</i></u> / <u><i>op2</i></u></code>
<code>Modulo(<u><i>op1</i></u>, <u><i>op2</i></u>)</code> | <code><u><i>op1</i></u> % <u><i>op2</i></u></code> <a href="#note-op-1" id="noteref-op-1"><sup>1</sup></a>
<code>Raise To Power(<u><i>op1</i></u>, <u><i>op2</i></u>)</code> | <code><u><i>op1</i></u> ** <u><i>op2</i></u></code>

<a id="note-op-1" href="#noteref-op-1"><sup>1</sup></a> The modulo operator has a higher precedence than the division or multiplication operator.

# Variables

Workshop function | OverPy representation
----------------- | ---------------
<code>Global Variable(<u><i>variable</i></u>)</code> | <code><u><i>variable</i></u></code>
<code>Set Global Variable(<u><i>variable</i></u>, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u> = <u><i>value</i></u></code>
<code>Modify Global Variable(<u><i>variable</i></u>, Add, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u> += <u><i>value</i></u></code> <a href="#note-var-1" id="noteref-var-1"><sup>1</sup></a>
<code>Modify Global Variable(<u><i>variable</i></u>, Append To Array, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u>.append(<u><i>value</i></u>)</code>
<code>Modify Global Variable(<u><i>variable</i></u>, Divide, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u> /= <u><i>value</i></u></code>
<code>Modify Global Variable(<u><i>variable</i></u>, Max, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u> max= <u><i>value</i></u></code>
<code>Modify Global Variable(<u><i>variable</i></u>, Min, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u> min= <u><i>value</i></u></code>
<code>Modify Global Variable(<u><i>variable</i></u>, Modulo, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u> %= <u><i>value</i></u></code>
<code>Modify Global Variable(<u><i>variable</i></u>, Raise To Power, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u> **= <u><i>value</i></u></code>
<code>Modify Global Variable(<u><i>variable</i></u>, Remove From Array By Index, <u><i>value</i></u>)</code> | <code>del <u><i>variable</i></u>[<u><i>value</i></u>]</code>
<code>Modify Global Variable(<u><i>variable</i></u>, Remove From Array By Value, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u>.remove(<u><i>value</i></u>)</code> <a href="#note-var-2" id="noteref-var-2"><sup>2</sup></a>
<code>Modify Global Variable(<u><i>variable</i></u>, Subtract, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u> -= <u><i>value</i></u></code> <a href="#note-var-3" id="noteref-var-3"><sup>3</sup></a>

<a id="note-var-1" href="#noteref-var-1"><sup>1</sup></a> <code><u><i>variable</i></u>++</code> can be used if <code><u><i>value</i></u></code> is 1.  
<a id="note-var-2" href="#noteref-var-2"><sup>2</sup></a> Unlike Python, this removes all occurrences of the value in the specified array.  
<a id="note-var-3" href="#noteref-var-3"><sup>3</sup></a> <code><u><i>variable</i></u>--</code> can be used if <code><u><i>value</i></u></code> is 1.  

For player variables, <code><u><i>player</i></u>.</code> is prepended to the variable. For array indexes, <code>[<u><i>index</i></u>]</code> is appended to the variable. For example:

Workshop function | OverPy representation
----------------- | ---------------
<code>Player Variable(<u><i>player</i></u>, <u><i>variable</i></u>)</code> | <code><u><i>player</i></u>.<u><i>variable</i></u></code>
<code>Set Global Variable At Index(<u><i>variable</i></u>, <u><i>index</i></u>, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u>[<u><i>index</i></u>] = <u><i>value</i></u></code>
<code>Set Player Variable(<u><i>player</i></u>, <u><i>variable</i></u>, <u><i>value</i></u>)</code> | <code><u><i>player</i></u>.<u><i>variable</i></u> = <u><i>value</i></u></code>
<code>Set Player Variable At Index(<u><i>player</i></u>, <u><i>variable</i></u>, <u><i>index</i></u>, <u><i>value</i></u>)</code> | <code><u><i>player</i></u>.<u><i>variable</i></u>[<u><i>index</i></u>] = <u><i>value</i></u></code>
<code>Modify Global Variable At Index(<u><i>variable</i></u>, <u><i>index</i></u>, Add, <u><i>value</i></u>)</code> | <code><u><i>variable</i></u>[<u><i>index</i></u>] += <u><i>value</i></u></code>
<code>Modify Player Variable(<u><i>player</i></u>, <u><i>variable</i></u>, Add, <u><i>value</i></u>)</code> | <code><u><i>player</i></u>.<u><i>variable</i></u> += <u><i>value</i></u></code>
<code>Modify Player Variable At Index(<u><i>player</i></u>, <u><i>variable</i></u>, <u><i>index</i></u>, Add, <u><i>value</i></u>)</code> | <code><u><i>player</i></u>.<u><i>variable</i></u>[<u><i>index</i></u>] += <u><i>value</i></u></code>

# Arrays

Workshop function | OverPy representation
----------------- | ---------------
<code>Append To Array(<u><i>array</i></u>, <u><i>value</i></u>)</code> | <code><u><i>array</i></u>.append(<u><i>value</i></u>)</code> <a href="#note-array-1" id="noteref-array-1"><sup>1</sup></a> <a href="#note-array-2" id="noteref-array-2"><sup>2</sup></a>
<code>Remove From Array(<u><i>array</i></u>, <u><i>value</i></u>)</code> | <code><u><i>array</i></u>.exclude(<u><i>value</i></u>)</code>
<code>Index Of Array Value(<u><i>array</i></u>, <u><i>value</i></u>)</code> | <code><u><i>array</i></u>.index(<u><i>value</i></u>)</code>
<code>Empty Array(<u><i>array</i></u>, <u><i>value</i></u>)</code> | <code>[]</code>
<code>Sorted Array(<u><i>array</i></u>, <u><i>valueRankFunction</i></u>)</code> | <code>sorted(<u><i>array</i></u>, lambda <u><i>elem</i></u>: <u><i>valueRankFunction</i></u>)</code> <a href="#note-array-3" id="noteref-array-3"><sup>3</sup></a>
<code>Filtered Array(<u><i>array</i></u>, <u><i>condition</i></u>)</code> | <code>[<u><i>elem</i></u> for <u><i>elem</i></u> in <u><i>array</i></u> if <u><i>condition</i></u>]</code> <a href="#note-array-3"><sup>3</sup></a>
<code>Is True For All(<u><i>array</i></u>, <u><i>condition</i></u>)</code> | <code>all([<u><i>elem</i></u> for <u><i>elem</i></u> in <u><i>array</i></u> if <u><i>condition</i></u>])</code> <a href="#note-array-3"><sup>3</sup></a>
<code>Is True For Any(<u><i>array</i></u>, <u><i>condition</i></u>)</code> | <code>any([<u><i>elem</i></u> for <u><i>elem</i></u> in <u><i>array</i></u> if <u><i>condition</i></u>])</code> <a href="#note-array-3"><sup>3</sup></a>
<code>Array Slice(<u><i>array</i></u>, <u><i>start</i></u>, <u><i>length</i></u>)</code> | <code><u><i>array</i></u>.slice(<u><i>start</i></u>, <u><i>length</i></u>)</code> <a href="#note-array-4" id="noteref-array-4"><sup>4</sup></a>
<code>Array Contains(<u><i>array</i></u>, <u><i>value</i></u>)</code> | <code><u><i>array</i></u> in <u><i>value</i></u></code>
<code>Value In Array(<u><i>array</i></u>, <u><i>index</i></u>)</code> | <code><u><i>array</i></u>[<u><i>index</i></u>]</code>
<code>First Of(<u><i>array</i></u>)</code> | <code><u><i>array</i></u>[0]</code>
<code>Last Of(<u><i>array</i></u>)</code> | <code><u><i>array</i></u>[-1]</code> <a href="#note-array-5" id="noteref-array-5"><sup>5</sup></a>

<a id="note-var-1" href="#noteref-var-1"><sup>1</sup></a> Literal arrays can also be used: <code>[1,2]</code> will resolve to <code>[].append(1).append(2)</code>.  
<a id="note-var-2" href="#noteref-var-2"><sup>2</sup></a> The <code>append()</code> function is really <code>extend()</code>, as <code>[1,2].append([3,4])</code> will result in <code>[1,2,3,4]</code> rather than <code>[1,2,[3,4]]</code>. As such, nested arrays cannot be declared literally.  
<a id="note-var-3" href="#noteref-var-3"><sup>3</sup></a> <code><u><i>elem</i></u></code> represents the <code>Current Array Element</code> workshop value. It must be given a name (usually <code>i</code> or <code>x</code>).  
<a id="note-var-4" href="#noteref-var-4"><sup>4</sup></a> Python's slice syntax <code>[start:end]</code> is not used because the workshop slice is start/length instead of start/end.  
<a id="note-var-5" href="#noteref-var-5"><sup>5</sup></a> You cannot use the special <code>-1</code> value at runtime. As such, setting variable <code>A</code> to <code>-1</code> then accessing <code>array[A]</code> will not return the last element.

# Control flow

Workshop function | OverPy representation
----------------- | ---------------
<code>Skip(<u><i>constant</i></u>)</code> | <code>goto <u><i>label</i></u></code> <a href="#note-ctrl-1" id="noteref-ctrl-1"><sup>1</sup></a>
<code>Skip(<u><i>variable</i></u>)</code> | <code>goto loc+<u><i>variable</i></u></code>
<code>Skip If(<u><i>constant</i></u>, <u><i>condition</i></u>)</code> | <code>if <u><i>condition</i></u>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;goto <u><i>label</i></u></code> <a href="#note-ctrl-1"><sup>1</sup></a>
<code>Skip If(<u><i>variable</i></u>, <u><i>condition</i></u>)</code> | <code>if <u><i>condition</i></u>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;goto loc+<u><i>variable</i></u></code>
<code>Abort</code> | <code>return</code>
<code>Abort If(<u><i>condition</i></u>)</code> | <code>if <u><i>condition</i></u>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>Abort If Condition Is False</code> | <code>if not RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>Abort If Condition Is True</code> | <code>if RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>If(<u><i>condition</i></u>)</code> | <code>if <u><i>condition</i></u>:</code> <a href="#note-ctrl-2" id="noteref-ctrl-2"><sup>2</sup></a>
<code>Else If(<u><i>condition</i></u>)</code> | <code>elif <u><i>condition</i></u>:</code> <a href="#note-ctrl-2"><sup>2</sup></a>
<code>Else</code> | <code>else:</code> <a href="#note-ctrl-2"><sup>2</sup></a>
<code>For Global Variable(<u><i>variable</i></u>, <u><i>start</i></u>, <u><i>stop</i></u>, <u><i>step</i></u>)</code> | <code>for <u><i>variable</i></u> in range(<u><i>start</i></u>, <u><i>stop</i></u>, <u><i>step</i></u>):</code>
<code>For Player Variable(<u><i>player</i></u>, <u><i>variable</i></u>, <u><i>start</i></u>, <u><i>stop</i></u>, <u><i>step</i></u>)</code> | <code>for <u><i>player</i></u>.<u><i>variable</i></u> in range(<u><i>start</i></u>, <u><i>stop</i></u>, <u><i>step</i></u>):</code>
<code>End</code> | *unindent*
<code>Loop</code> |<code>while true</code> <a href="#note-ctrl-3" id="noteref-ctrl-3"><sup>3</sup></a><br>*or*<br><code>continue</code> <a href="#note-ctrl-4" id="noteref-ctrl-4"><sup>4</sup></a>
<code>Loop If(<u><i>condition</i></u>)</code> | <code>while <u><i>condition</i></u></code> <a href="#note-ctrl-3"><sup>3</sup></a><br>*or*<br><code>if <u><i>condition</i></u>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;continue</code> <a href="#note-ctrl-4"><sup>4</sup></a>
<code>Loop If Condition Is False</code> | <code>while not RULE_CONDITION</code> <a href="#note-ctrl-3"><sup>3</sup></a><br>*or*<br><code>if not RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;continue</code> <a href="#note-ctrl-4"><sup>4</sup></a>
<code>Loop If Condition Is True</code> | <code>while RULE_CONDITION</code> <a href="#note-ctrl-3"><sup>3</sup></a><br>*or*<br><code>if RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code> <a href="#note-ctrl-4"><sup>4</sup></a>
<code>While(<u><i>condition</i></u>)</code> | <code>while <u><i>condition</i></u>:</code> <a href="#note-ctrl-2"><sup>2</sup></a>


<a id="note-ctrl-1" href="#noteref-ctrl-1"><sup>1</sup></a> <code><u><i>label</i></u></code> represents the label that the <code>goto</code> instruction will jump to. Labels are an alphanumeric word followed by a colon, such as <code>lbl_0:</code>. They can only be placed after the <code>goto</code> statement, in the same rule.  
<a id="note-ctrl-2" href="#noteref-ctrl-2"><sup>2</sup></a> Currently, these instructions are decompiled using their internal functions such as `__if__()`. In the future, they will be decompiled using the proper structures.  
<a id="note-ctrl-3" href="#noteref-ctrl-3"><sup>3</sup></a> The <code>while</code> instruction is only used if not within another block; in that case, a <code>do:</code> instruction must be added at the beginning of the rule, with the necessary indentation. Note that the <code>while</code> instruction has no colon at the end.  
<a id="note-ctrl-4" href="#noteref-ctrl-4"><sup>4</sup></a> Currently, the <code>continue</code> instruction always goes to the beginning of a do/while loop. This is set to be changed in a future release, where the <code>continue</code> instruction will go to the beginning of the innermost do/while, while, or for loop.  

# Raycasts

Workshop function | OverPy representation
----------------- | ---------------
<code>Is In Line Of Sight(<u><i>start</i></u>, <u><i>end</i></u>, <u><i>barrierLos</i></u>)</code> | <code>raycast(<u><i>start</i></u>, <u><i>end</i></u>, los=<u><i>barrierLos</i></u>).hasLoS()</code>
<code>Raycast Hit Normal(<u><i>start</i></u>, <u><i>end</i></u>, <u><i>include</i></u>, <u><i>exclude</i></u>, <u><i>includePlayerObjects</i></u>)</code> | <code>raycast(<u><i>start</i></u>, <u><i>end</i></u>, include=<u><i>include</i></u>, exclude=<u><i>exclude</i></u>, includePlayersObjects=<u><i>includePlayersObjects</i></u>).getNormal()</code>
<code>Raycast Hit Player(<u><i>start</i></u>, <u><i>end</i></u>, <u><i>include</i></u>, <u><i>exclude</i></u>, <u><i>includePlayerObjects</i></u>)</code> | <code>raycast(<u><i>start</i></u>, <u><i>end</i></u>, include=<u><i>include</i></u>, exclude=<u><i>exclude</i></u>, includePlayersObjects=<u><i>includePlayersObjects</i></u>).getPlayerHit()</code>
<code>Raycast Hit Position(<u><i>start</i></u>, <u><i>end</i></u>, <u><i>include</i></u>, <u><i>exclude</i></u>, <u><i>includePlayerObjects</i></u>)</code> | <code>raycast(<u><i>start</i></u>, <u><i>end</i></u>, include=<u><i>include</i></u>, exclude=<u><i>exclude</i></u>, includePlayersObjects=<u><i>includePlayersObjects</i></u>).getHitPosition()</code>

# Chase

Workshop function | OverPy representation
----------------- | ---------------
<code>Chase Global Variable At Rate(<u><i>variable</i></u>, <u><i>destination</i></u>, <u><i>rate</i></u>, <u><i>reevaluation</i></u>)</code> | <code>chase(<u><i>variable</i></u>, <u><i>destination</i></u>, rate=<u><i>rate</i></u>, <u><i>reevaluation</i></u>)</code>
<code>Chase Global Variable Over Time(<u><i>variable</i></u>, <u><i>destination</i></u>, <u><i>duration</i></u>, <u><i>reevaluation</i></u>)</code> | <code>chase(<u><i>variable</i></u>, <u><i>destination</i></u>, duration=<u><i>duration</i></u>, <u><i>reevaluation</i></u>)</code>
<code>Chase Player Variable At Rate(<u><i>player</i></u>, <u><i>variable</i></u>, <u><i>destination</i></u>, <u><i>rate</i></u>, <u><i>reevaluation</i></u>)</code> | <code>chase(<u><i>player</i></u>.<u><i>variable</i></u>, <u><i>destination</i></u>, rate=<u><i>rate</i></u>, <u><i>reevaluation</i></u>)</code>
<code>Chase Player Variable Over Time(<u><i>player</i></u>, <u><i>variable</i></u>, <u><i>destination</i></u>, <u><i>duration</i></u>, <u><i>reevaluation</i></u>)</code> | <code>chase(<u><i>player</i></u>.<u><i>variable</i></u>, <u><i>destination</i></u>, duration=<u><i>duration</i></u>, <u><i>reevaluation</i></u>)</code>
<code>Stop Chasing Global Variable(<u><i>variable</i></u>)</code> | <code>stopChasingVariable(<u><i>variable</i></u>)</code>
<code>Stop Chasing Player Variable(<u><i>player</i></u>, <u><i>variable</i></u>)</code> | <code>stopChasingVariable(<u><i>player</i></u>.<u><i>variable</i></u>)</code>

# Rounding

Workshop function | OverPy representation
----------------- | ---------------
<code>Round To Integer(<u><i>value</i></u>, Up)</code> | <code>ceil(<u><i>value</i></u>)</code>
<code>Round To Integer(<u><i>value</i></u>, Down)</code> | <code>floor(<u><i>value</i></u>)</code>
<code>Round To Integer(<u><i>value</i></u>, To Nearest)</code> | <code>round(<u><i>value</i></u>)</code>

# Vectors

Workshop function | OverPy representation
----------------- | ---------------
<code>X Component Of(<u><i>vector</i></u>)</code> | <code><u><i>vector</i></u>.x</code>
<code>Y Component Of(<u><i>vector</i></u>)</code> | <code><u><i>vector</i></u>.y</code>
<code>Z Component Of(<u><i>vector</i></u>)</code> | <code><u><i>vector</i></u>.z</code>


# Subroutines

Workshop function | OverPy representation
----------------- | ---------------
<code>Call Subroutine(<u><i>subroutine</i></u>)</code> | <code><u><i>subroutine</i></u>()</code>
<code>Start Rule(<u><i>subroutine</i></u>, <u><i>behavior</i></u>)</code> | <code>async(<u><i>subroutine</i></u>(), <u><i>behavior</i></u>)</code>
