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
<code>And(<b><i>op1</i></b>, <b><i>op2</i></b>)</code> | <code><b><i>op1</i></b> and <b><i>op2</i></b></code>
<code>Or(<b><i>op1</i></b>, <b><i>op2</i></b>)</code> | <code><b><i>op1</i></b> or <b><i>op2</i></b></code>
<code>Not(<b><i>op1</i></b>)</code> | <code>not <b><i>op1</i></b></code>
<code>Compare(<b><i>op1</i></b>, <b><i>operator</i></b>, <b><i>op2</i></b>)</code> | <code><b><i>op1</i></b> <b><i>operator</i></b> <b><i>op2</i></b></code>
<code>Add(<b><i>op1</i></b>, <b><i>op2</i></b>)</code> | <code><b><i>op1</i></b> + <b><i>op2</i></b></code>
<code>Subtract(<b><i>op1</i></b>, <b><i>op2</i></b>)</code> | <code><b><i>op1</i></b> - <b><i>op2</i></b></code>
<code>Multiply(<b><i>op1</i></b>, <b><i>op2</i></b>)</code> | <code><b><i>op1</i></b> * <b><i>op2</i></b></code>
<code>Divide(<b><i>op1</i></b>, <b><i>op2</i></b>)</code> | <code><b><i>op1</i></b> / <b><i>op2</i></b></code>
<code>Modulo(<b><i>op1</i></b>, <b><i>op2</i></b>)</code> | <code><b><i>op1</i></b> % <b><i>op2</i></b></code> <a href="#note-op-1" id="noteref-op-1"><sup>1</sup></a>
<code>Raise To Power(<b><i>op1</i></b>, <b><i>op2</i></b>)</code> | <code><b><i>op1</i></b> ** <b><i>op2</i></b></code>

<a id="note-op-1" href="#noteref-op-1"><sup>1</sup></a> The modulo operator has a higher precedence than the division or multiplication operator.

# Variables

Workshop function | OverPy representation
----------------- | ---------------
<code>Global Variable(<b><i>variable</i></b>)</code> | <code><b><i>variable</i></b></code>
<code>Set Global Variable(<b><i>variable</i></b>, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b> = <b><i>value</i></b></code>
<code>Modify Global Variable(<b><i>variable</i></b>, Add, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b> += <b><i>value</i></b></code> <a href="#note-var-1" id="noteref-var-1"><sup>1</sup></a>
<code>Modify Global Variable(<b><i>variable</i></b>, Append To Array, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b>.append(<b><i>value</i></b>)</code>
<code>Modify Global Variable(<b><i>variable</i></b>, Divide, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b> /= <b><i>value</i></b></code>
<code>Modify Global Variable(<b><i>variable</i></b>, Max, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b> max= <b><i>value</i></b></code>
<code>Modify Global Variable(<b><i>variable</i></b>, Min, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b> min= <b><i>value</i></b></code>
<code>Modify Global Variable(<b><i>variable</i></b>, Modulo, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b> %= <b><i>value</i></b></code>
<code>Modify Global Variable(<b><i>variable</i></b>, Raise To Power, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b> **= <b><i>value</i></b></code>
<code>Modify Global Variable(<b><i>variable</i></b>, Remove From Array By Index, <b><i>value</i></b>)</code> | <code>del <b><i>variable</i></b>[<b><i>value</i></b>]</code>
<code>Modify Global Variable(<b><i>variable</i></b>, Remove From Array By Value, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b>.remove(<b><i>value</i></b>)</code> <a href="#note-var-2" id="noteref-var-2"><sup>2</sup></a>
<code>Modify Global Variable(<b><i>variable</i></b>, Subtract, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b> -= <b><i>value</i></b></code> <a href="#note-var-3" id="noteref-var-3"><sup>3</sup></a>

<a id="note-var-1" href="#noteref-var-1"><sup>1</sup></a> <code><b><i>variable</i></b>++</code> can be used if <code><b><i>value</i></b></code> is 1.  
<a id="note-var-2" href="#noteref-var-2"><sup>2</sup></a> Unlike Python, this removes all occurrences of the value in the specified array.  
<a id="note-var-3" href="#noteref-var-3"><sup>3</sup></a> <code><b><i>variable</i></b>--</code> can be used if <code><b><i>value</i></b></code> is 1.  

For player variables, <code><b><i>player</i></b>.</code> is prepended to the variable. For array indexes, <code>[<b><i>index</i></b>]</code> is appended to the variable. For example:

Workshop function | OverPy representation
----------------- | ---------------
<code>Player Variable(<b><i>player</i></b>, <b><i>variable</i></b>)</code> | <code><b><i>player</i></b>.<b><i>variable</i></b></code>
<code>Set Global Variable At Index(<b><i>variable</i></b>, <b><i>index</i></b>, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b>[<b><i>index</i></b>] = <b><i>value</i></b></code>
<code>Set Player Variable(<b><i>player</i></b>, <b><i>variable</i></b>, <b><i>value</i></b>)</code> | <code><b><i>player</i></b>.<b><i>variable</i></b> = <b><i>value</i></b></code>
<code>Set Player Variable At Index(<b><i>player</i></b>, <b><i>variable</i></b>, <b><i>index</i></b>, <b><i>value</i></b>)</code> | <code><b><i>player</i></b>.<b><i>variable</i></b>[<b><i>index</i></b>] = <b><i>value</i></b></code>
<code>Modify Global Variable At Index(<b><i>variable</i></b>, <b><i>index</i></b>, Add, <b><i>value</i></b>)</code> | <code><b><i>variable</i></b>[<b><i>index</i></b>] += <b><i>value</i></b></code>
<code>Modify Player Variable(<b><i>player</i></b>, <b><i>variable</i></b>, Add, <b><i>value</i></b>)</code> | <code><b><i>player</i></b>.<b><i>variable</i></b> += <b><i>value</i></b></code>
<code>Modify Player Variable At Index(<b><i>player</i></b>, <b><i>variable</i></b>, <b><i>index</i></b>, Add, <b><i>value</i></b>)</code> | <code><b><i>player</i></b>.<b><i>variable</i></b>[<b><i>index</i></b>] += <b><i>value</i></b></code>

# Arrays

Workshop function | OverPy representation
----------------- | ---------------
<code>Append To Array(<b><i>array</i></b>, <b><i>value</i></b>)</code> | <code><b><i>array</i></b>.append(<b><i>value</i></b>)</code> <a href="#note-array-1" id="noteref-array-1"><sup>1</sup></a> <a href="#note-array-2" id="noteref-array-2"><sup>2</sup></a>
<code>Remove From Array(<b><i>array</i></b>, <b><i>value</i></b>)</code> | <code><b><i>array</i></b>.exclude(<b><i>value</i></b>)</code>
<code>Index Of Array Value(<b><i>array</i></b>, <b><i>value</i></b>)</code> | <code><b><i>array</i></b>.index(<b><i>value</i></b>)</code>
<code>Empty Array(<b><i>array</i></b>, <b><i>value</i></b>)</code> | <code>[]</code>
<code>Sorted Array(<b><i>array</i></b>, <b><i>valueRankFunction</i></b>)</code> | <code>sorted(<b><i>array</i></b>, lambda <b><i>elem</i></b>: <b><i>valueRankFunction</i></b>)</code> <a href="#note-array-3" id="noteref-array-3"><sup>3</sup></a>
<code>Filtered Array(<b><i>array</i></b>, <b><i>condition</i></b>)</code> | <code>[<b><i>elem</i></b> for <b><i>elem</i></b> in <b><i>array</i></b> if <b><i>condition</i></b>]</code> <a href="#note-array-3"><sup>3</sup></a>
<code>Is True For All(<b><i>array</i></b>, <b><i>condition</i></b>)</code> | <code>all([<b><i>elem</i></b> for <b><i>elem</i></b> in <b><i>array</i></b> if <b><i>condition</i></b>])</code> <a href="#note-array-3"><sup>3</sup></a>
<code>Is True For Any(<b><i>array</i></b>, <b><i>condition</i></b>)</code> | <code>any([<b><i>elem</i></b> for <b><i>elem</i></b> in <b><i>array</i></b> if <b><i>condition</i></b>])</code> <a href="#note-array-3"><sup>3</sup></a>
<code>Array Slice(<b><i>array</i></b>, <b><i>start</i></b>, <b><i>length</i></b>)</code> | <code><b><i>array</i></b>.slice(<b><i>start</i></b>, <b><i>length</i></b>)</code> <a href="#note-array-4" id="noteref-array-4"><sup>4</sup></a>
<code>Array Contains(<b><i>array</i></b>, <b><i>value</i></b>)</code> | <code><b><i>array</i></b> in <b><i>value</i></b></code>
<code>Value In Array(<b><i>array</i></b>, <b><i>index</i></b>)</code> | <code><b><i>array</i></b>[<b><i>index</i></b>]</code>
<code>First Of(<b><i>array</i></b>)</code> | <code><b><i>array</i></b>[0]</code>
<code>Last Of(<b><i>array</i></b>)</code> | <code><b><i>array</i></b>[-1]</code> <a href="#note-array-5" id="noteref-array-5"><sup>5</sup></a>

<a id="note-var-1" href="#noteref-var-1"><sup>1</sup></a> Literal arrays can also be used: <code>[1,2]</code> will resolve to <code>[].append(1).append(2)</code>.  
<a id="note-var-2" href="#noteref-var-2"><sup>2</sup></a> The <code>append()</code> function is really <code>extend()</code>, as <code>[1,2].append([3,4])</code> will result in <code>[1,2,3,4]</code> rather than <code>[1,2,[3,4]]</code>. As such, nested arrays cannot be declared literally.  
<a id="note-var-3" href="#noteref-var-3"><sup>3</sup></a> <code><b><i>elem</i></b></code> represents the <code>Current Array Element</code> workshop value. It must be given a name (usually <code>i</code> or <code>x</code>).  
<a id="note-var-4" href="#noteref-var-4"><sup>4</sup></a> Python's slice syntax <code>[start:end]</code> is not used because the workshop slice is start/length instead of start/end.  
<a id="note-var-5" href="#noteref-var-5"><sup>5</sup></a> You cannot use the special <code>-1</code> value at runtime. As such, setting variable <code>A</code> to <code>-1</code> then accessing <code>array[A]</code> will not return the last element.

# Control flow

Workshop function | OverPy representation
----------------- | ---------------
<code>Skip(<b><i>constant</i></b>)</code> | <code>goto <b><i>label</i></b></code> <a href="#note-ctrl-1" id="noteref-ctrl-1"><sup>1</sup></a>
<code>Skip(<b><i>variable</i></b>)</code> | <code>goto loc+<b><i>variable</i></b></code>
<code>Skip If(<b><i>constant</i></b>, <b><i>condition</i></b>)</code> | <code>if <b><i>condition</i></b>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;goto <b><i>label</i></b></code> <a href="#note-ctrl-1"><sup>1</sup></a>
<code>Skip If(<b><i>variable</i></b>, <b><i>condition</i></b>)</code> | <code>if <b><i>condition</i></b>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;goto loc+<b><i>variable</i></b></code>
<code>Abort</code> | <code>return</code>
<code>Abort If(<b><i>condition</i></b>)</code> | <code>if <b><i>condition</i></b>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>Abort If Condition Is False</code> | <code>if not RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>Abort If Condition Is True</code> | <code>if RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>If(<b><i>condition</i></b>)</code> | <code>if <b><i>condition</i></b>:</code> <a href="#note-ctrl-2" id="noteref-ctrl-2"><sup>2</sup></a>
<code>Else If(<b><i>condition</i></b>)</code> | <code>elif <b><i>condition</i></b>:</code> <a href="#note-ctrl-2"><sup>2</sup></a>
<code>Else</code> | <code>else:</code> <a href="#note-ctrl-2"><sup>2</sup></a>
<code>For Global Variable(<b><i>variable</i></b>, <b><i>start</i></b>, <b><i>stop</i></b>, <b><i>step</i></b>)</code> | <code>for <b><i>variable</i></b> in range(<b><i>start</i></b>, <b><i>stop</i></b>, <b><i>step</i></b>):</code>
<code>For Player Variable(<b><i>player</i></b>, <b><i>variable</i></b>, <b><i>start</i></b>, <b><i>stop</i></b>, <b><i>step</i></b>)</code> | <code>for <b><i>player</i></b>.<b><i>variable</i></b> in range(<b><i>start</i></b>, <b><i>stop</i></b>, <b><i>step</i></b>):</code>
<code>End</code> | *unindent*
<code>Loop</code> |<code>while true</code> <a href="#note-ctrl-3" id="noteref-ctrl-3"><sup>3</sup></a><br>*or*<br><code>continue</code> <a href="#note-ctrl-4" id="noteref-ctrl-4"><sup>4</sup></a>
<code>Loop If(<b><i>condition</i></b>)</code> | <code>while <b><i>condition</i></b></code> <a href="#note-ctrl-3"><sup>3</sup></a><br>*or*<br><code>if <b><i>condition</i></b>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;continue</code> <a href="#note-ctrl-4"><sup>4</sup></a>
<code>Loop If Condition Is False</code> | <code>while not RULE_CONDITION</code> <a href="#note-ctrl-3"><sup>3</sup></a><br>*or*<br><code>if not RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;continue</code> <a href="#note-ctrl-4"><sup>4</sup></a>
<code>Loop If Condition Is True</code> | <code>while RULE_CONDITION</code> <a href="#note-ctrl-3"><sup>3</sup></a><br>*or*<br><code>if RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code> <a href="#note-ctrl-4"><sup>4</sup></a>
<code>While(<b><i>condition</i></b>)</code> | <code>while <b><i>condition</i></b>:</code> <a href="#note-ctrl-2"><sup>2</sup></a>


<a id="note-ctrl-1" href="#noteref-ctrl-1"><sup>1</sup></a> <code><b><i>label</i></b></code> represents the label that the <code>goto</code> instruction will jump to. Labels are an alphanumeric word followed by a colon, such as <code>lbl_0:</code>. They can only be placed after the <code>goto</code> statement, in the same rule.  
<a id="note-ctrl-2" href="#noteref-ctrl-2"><sup>2</sup></a> Currently, these instructions are decompiled using their internal functions such as `__if__()`. In the future, they will be decompiled using the proper structures.  
<a id="note-ctrl-3" href="#noteref-ctrl-3"><sup>3</sup></a> The <code>while</code> instruction is only used if not within another block; in that case, a <code>do:</code> instruction must be added at the beginning of the rule, with the necessary indentation. Note that the <code>while</code> instruction has no colon at the end.  
<a id="note-ctrl-4" href="#noteref-ctrl-4"><sup>4</sup></a> Currently, the <code>continue</code> instruction always goes to the beginning of a do/while loop. This is set to be changed in a future release, where the <code>continue</code> instruction will go to the beginning of the innermost do/while, while, or for loop.  

# Raycasts

Workshop function | OverPy representation
----------------- | ---------------
<code>Is In Line Of Sight(<b><i>start</i></b>, <b><i>end</i></b>, <b><i>barrierLos</i></b>)</code> | <code>raycast(<b><i>start</i></b>, <b><i>end</i></b>, los=<b><i>barrierLos</i></b>).hasLoS()</code>
<code>Raycast Hit Normal(<b><i>start</i></b>, <b><i>end</i></b>, <b><i>include</i></b>, <b><i>exclude</i></b>, <b><i>includePlayerObjects</i></b>)</code> | <code>raycast(<b><i>start</i></b>, <b><i>end</i></b>, include=<b><i>include</i></b>, exclude=<b><i>exclude</i></b>, includePlayersObjects=<b><i>includePlayersObjects</i></b>).getNormal()</code>
<code>Raycast Hit Player(<b><i>start</i></b>, <b><i>end</i></b>, <b><i>include</i></b>, <b><i>exclude</i></b>, <b><i>includePlayerObjects</i></b>)</code> | <code>raycast(<b><i>start</i></b>, <b><i>end</i></b>, include=<b><i>include</i></b>, exclude=<b><i>exclude</i></b>, includePlayersObjects=<b><i>includePlayersObjects</i></b>).getPlayerHit()</code>
<code>Raycast Hit Position(<b><i>start</i></b>, <b><i>end</i></b>, <b><i>include</i></b>, <b><i>exclude</i></b>, <b><i>includePlayerObjects</i></b>)</code> | <code>raycast(<b><i>start</i></b>, <b><i>end</i></b>, include=<b><i>include</i></b>, exclude=<b><i>exclude</i></b>, includePlayersObjects=<b><i>includePlayersObjects</i></b>).getHitPosition()</code>

# Chase

Workshop function | OverPy representation
----------------- | ---------------
<code>Chase Global Variable At Rate(<b><i>variable</i></b>, <b><i>destination</i></b>, <b><i>rate</i></b>, <b><i>reevaluation</i></b>)</code> | <code>chase(<b><i>variable</i></b>, <b><i>destination</i></b>, rate=<b><i>rate</i></b>, <b><i>reevaluation</i></b>)</code>
<code>Chase Global Variable Over Time(<b><i>variable</i></b>, <b><i>destination</i></b>, <b><i>duration</i></b>, <b><i>reevaluation</i></b>)</code> | <code>chase(<b><i>variable</i></b>, <b><i>destination</i></b>, duration=<b><i>duration</i></b>, <b><i>reevaluation</i></b>)</code>
<code>Chase Player Variable At Rate(<b><i>player</i></b>, <b><i>variable</i></b>, <b><i>destination</i></b>, <b><i>rate</i></b>, <b><i>reevaluation</i></b>)</code> | <code>chase(<b><i>player</i></b>.<b><i>variable</i></b>, <b><i>destination</i></b>, rate=<b><i>rate</i></b>, <b><i>reevaluation</i></b>)</code>
<code>Chase Player Variable Over Time(<b><i>player</i></b>, <b><i>variable</i></b>, <b><i>destination</i></b>, <b><i>duration</i></b>, <b><i>reevaluation</i></b>)</code> | <code>chase(<b><i>player</i></b>.<b><i>variable</i></b>, <b><i>destination</i></b>, duration=<b><i>duration</i></b>, <b><i>reevaluation</i></b>)</code>
<code>Stop Chasing Global Variable(<b><i>variable</i></b>)</code> | <code>stopChasingVariable(<b><i>variable</i></b>)</code>
<code>Stop Chasing Player Variable(<b><i>player</i></b>, <b><i>variable</i></b>)</code> | <code>stopChasingVariable(<b><i>player</i></b>.<b><i>variable</i></b>)</code>

# Rounding

Workshop function | OverPy representation
----------------- | ---------------
<code>Round To Integer(<b><i>value</i></b>, Up)</code> | <code>ceil(<b><i>value</i></b>)</code>
<code>Round To Integer(<b><i>value</i></b>, Down)</code> | <code>floor(<b><i>value</i></b>)</code>
<code>Round To Integer(<b><i>value</i></b>, To Nearest)</code> | <code>round(<b><i>value</i></b>)</code>

# Vectors

Workshop function | OverPy representation
----------------- | ---------------
<code>X Component Of(<b><i>vector</i></b>)</code> | <code><b><i>vector</i></b>.x</code>
<code>Y Component Of(<b><i>vector</i></b>)</code> | <code><b><i>vector</i></b>.y</code>
<code>Z Component Of(<b><i>vector</i></b>)</code> | <code><b><i>vector</i></b>.z</code>


# Subroutines

Workshop function | OverPy representation
----------------- | ---------------
<code>Call Subroutine(<b><i>subroutine</i></b>)</code> | <code><b><i>subroutine</i></b>()</code>
<code>Start Rule(<b><i>subroutine</i></b>, <b><i>behavior</i></b>)</code> | <code>async(<b><i>subroutine</i></b>(), <b><i>behavior</i></b>)</code>
