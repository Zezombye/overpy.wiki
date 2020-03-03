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
<code>And(<i><span style='color:"#005cc5";'>op1</span></i>, <i><span class="pl-c1">op2</span></i>)</code> | <code><i><span class="pl-c1">op1</span></i> and <i><span class="pl-c1">op2</span></i></code>
<code>Or(<i><span class="pl-c1">op1</span></i>, <i><span class="pl-c1">op2</span></i>)</code> | <code><i><span class="pl-c1">op1</span></i> or <i><span class="pl-c1">op2</span></i></code>
<code>Not(<i><span class="pl-c1">op1</span></i>)</code> | <code>not <i><span class="pl-c1">op1</span></i></code>
<code>Compare(<i><span class="pl-c1">op1</span></i>, <i><span class="pl-c1">operator</span></i>, <i><span class="pl-c1">op2</span></i>)</code> | <code><i><span class="pl-c1">op1</span></i> <i><span class="pl-c1">operator</span></i> <i><span class="pl-c1">op2</span></i></code>
<code>Add(<i><span class="pl-c1">op1</span></i>, <i><span class="pl-c1">op2</span></i>)</code> | <code><i><span class="pl-c1">op1</span></i> + <i><span class="pl-c1">op2</span></i></code>
<code>Subtract(<i><span class="pl-c1">op1</span></i>, <i><span class="pl-c1">op2</span></i>)</code> | <code><i><span class="pl-c1">op1</span></i> - <i><span class="pl-c1">op2</span></i></code>
<code>Multiply(<i><span class="pl-c1">op1</span></i>, <i><span class="pl-c1">op2</span></i>)</code> | <code><i><span class="pl-c1">op1</span></i> * <i><span class="pl-c1">op2</span></i></code>
<code>Divide(<i><span class="pl-c1">op1</span></i>, <i><span class="pl-c1">op2</span></i>)</code> | <code><i><span class="pl-c1">op1</span></i> / <i><span class="pl-c1">op2</span></i></code>
<code>Modulo(<i><span class="pl-c1">op1</span></i>, <i><span class="pl-c1">op2</span></i>)</code> | <code><i><span class="pl-c1">op1</span></i> % <i><span class="pl-c1">op2</span></i></code> <a href="#note-op-1" id="noteref-op-1"><sup>1</sup></a>
<code>Raise To Power(<i><span class="pl-c1">op1</span></i>, <i><span class="pl-c1">op2</span></i>)</code> | <code><i><span class="pl-c1">op1</span></i> ** <i><span class="pl-c1">op2</span></i></code>

<a id="note-op-1" href="#noteref-op-1"><sup>1</sup></a> The modulo operator has a higher precedence than the division or multiplication operator.

# Variables

Workshop function | OverPy representation
----------------- | ---------------
<code>Global Variable(<i><span class="pl-c1">variable</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i></code>
<code>Set Global Variable(<i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i> = <i><span class="pl-c1">value</span></i></code>
<code>Modify Global Variable(<i><span class="pl-c1">variable</span></i>, Add, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i> += <i><span class="pl-c1">value</span></i></code> <a href="#note-var-1" id="noteref-var-1"><sup>1</sup></a>
<code>Modify Global Variable(<i><span class="pl-c1">variable</span></i>, Append To Array, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i>.append(<i><span class="pl-c1">value</span></i>)</code>
<code>Modify Global Variable(<i><span class="pl-c1">variable</span></i>, Divide, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i> /= <i><span class="pl-c1">value</span></i></code>
<code>Modify Global Variable(<i><span class="pl-c1">variable</span></i>, Max, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i> max= <i><span class="pl-c1">value</span></i></code>
<code>Modify Global Variable(<i><span class="pl-c1">variable</span></i>, Min, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i> min= <i><span class="pl-c1">value</span></i></code>
<code>Modify Global Variable(<i><span class="pl-c1">variable</span></i>, Modulo, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i> %= <i><span class="pl-c1">value</span></i></code>
<code>Modify Global Variable(<i><span class="pl-c1">variable</span></i>, Raise To Power, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i> **= <i><span class="pl-c1">value</span></i></code>
<code>Modify Global Variable(<i><span class="pl-c1">variable</span></i>, Remove From Array By Index, <i><span class="pl-c1">value</span></i>)</code> | <code>del <i><span class="pl-c1">variable</span></i>[<i><span class="pl-c1">value</span></i>]</code>
<code>Modify Global Variable(<i><span class="pl-c1">variable</span></i>, Remove From Array By Value, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i>.remove(<i><span class="pl-c1">value</span></i>)</code> <a href="#note-var-2" id="noteref-var-2"><sup>2</sup></a>
<code>Modify Global Variable(<i><span class="pl-c1">variable</span></i>, Subtract, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i> -= <i><span class="pl-c1">value</span></i></code> <a href="#note-var-3" id="noteref-var-3"><sup>3</sup></a>

<a id="note-var-1" href="#noteref-var-1"><sup>1</sup></a> <code><i><span class="pl-c1">variable</span></i>++</code> can be used if <code><i><span class="pl-c1">value</span></i></code> is 1.  
<a id="note-var-2" href="#noteref-var-2"><sup>2</sup></a> Unlike Python, this removes all occurrences of the value in the specified array.  
<a id="note-var-3" href="#noteref-var-3"><sup>3</sup></a> <code><i><span class="pl-c1">variable</span></i>--</code> can be used if <code><i><span class="pl-c1">value</span></i></code> is 1.  

For player variables, <code><i><span class="pl-c1">player</span></i>.</code> is prepended to the variable. For array indexes, <code>[<i><span class="pl-c1">index</span></i>]</code> is appended to the variable. For example:

Workshop function | OverPy representation
----------------- | ---------------
<code>Player Variable(<i><span class="pl-c1">player</span></i>, <i><span class="pl-c1">variable</span></i>)</code> | <code><i><span class="pl-c1">player</span></i>.<i><span class="pl-c1">variable</span></i></code>
<code>Set Global Variable At Index(<i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">index</span></i>, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i>[<i><span class="pl-c1">index</span></i>] = <i><span class="pl-c1">value</span></i></code>
<code>Set Player Variable(<i><span class="pl-c1">player</span></i>, <i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">player</span></i>.<i><span class="pl-c1">variable</span></i> = <i><span class="pl-c1">value</span></i></code>
<code>Set Player Variable At Index(<i><span class="pl-c1">player</span></i>, <i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">index</span></i>, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">player</span></i>.<i><span class="pl-c1">variable</span></i>[<i><span class="pl-c1">index</span></i>] = <i><span class="pl-c1">value</span></i></code>
<code>Modify Global Variable At Index(<i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">index</span></i>, Add, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">variable</span></i>[<i><span class="pl-c1">index</span></i>] += <i><span class="pl-c1">value</span></i></code>
<code>Modify Player Variable(<i><span class="pl-c1">player</span></i>, <i><span class="pl-c1">variable</span></i>, Add, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">player</span></i>.<i><span class="pl-c1">variable</span></i> += <i><span class="pl-c1">value</span></i></code>
<code>Modify Player Variable At Index(<i><span class="pl-c1">player</span></i>, <i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">index</span></i>, Add, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">player</span></i>.<i><span class="pl-c1">variable</span></i>[<i><span class="pl-c1">index</span></i>] += <i><span class="pl-c1">value</span></i></code>

# Arrays

Workshop function | OverPy representation
----------------- | ---------------
<code>Append To Array(<i><span class="pl-c1">array</span></i>, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">array</span></i>.append(<i><span class="pl-c1">value</span></i>)</code> <a href="#note-array-1" id="noteref-array-1"><sup>1</sup></a> <a href="#note-array-2" id="noteref-array-2"><sup>2</sup></a>
<code>Remove From Array(<i><span class="pl-c1">array</span></i>, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">array</span></i>.exclude(<i><span class="pl-c1">value</span></i>)</code>
<code>Index Of Array Value(<i><span class="pl-c1">array</span></i>, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">array</span></i>.index(<i><span class="pl-c1">value</span></i>)</code>
<code>Empty Array(<i><span class="pl-c1">array</span></i>, <i><span class="pl-c1">value</span></i>)</code> | <code>[]</code>
<code>Sorted Array(<i><span class="pl-c1">array</span></i>, <i><span class="pl-c1">valueRankFunction</span></i>)</code> | <code>sorted(<i><span class="pl-c1">array</span></i>, lambda <i><span class="pl-c1">elem</span></i>: <i><span class="pl-c1">valueRankFunction</span></i>)</code> <a href="#note-array-3" id="noteref-array-3"><sup>3</sup></a>
<code>Filtered Array(<i><span class="pl-c1">array</span></i>, <i><span class="pl-c1">condition</span></i>)</code> | <code>[<i><span class="pl-c1">elem</span></i> for <i><span class="pl-c1">elem</span></i> in <i><span class="pl-c1">array</span></i> if <i><span class="pl-c1">condition</span></i>]</code> <a href="#note-array-3"><sup>3</sup></a>
<code>Is True For All(<i><span class="pl-c1">array</span></i>, <i><span class="pl-c1">condition</span></i>)</code> | <code>all([<i><span class="pl-c1">elem</span></i> for <i><span class="pl-c1">elem</span></i> in <i><span class="pl-c1">array</span></i> if <i><span class="pl-c1">condition</span></i>])</code> <a href="#note-array-3"><sup>3</sup></a>
<code>Is True For Any(<i><span class="pl-c1">array</span></i>, <i><span class="pl-c1">condition</span></i>)</code> | <code>any([<i><span class="pl-c1">elem</span></i> for <i><span class="pl-c1">elem</span></i> in <i><span class="pl-c1">array</span></i> if <i><span class="pl-c1">condition</span></i>])</code> <a href="#note-array-3"><sup>3</sup></a>
<code>Array Slice(<i><span class="pl-c1">array</span></i>, <i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">length</span></i>)</code> | <code><i><span class="pl-c1">array</span></i>.slice(<i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">length</span></i>)</code> <a href="#note-array-4" id="noteref-array-4"><sup>4</sup></a>
<code>Array Contains(<i><span class="pl-c1">array</span></i>, <i><span class="pl-c1">value</span></i>)</code> | <code><i><span class="pl-c1">array</span></i> in <i><span class="pl-c1">value</span></i></code>
<code>Value In Array(<i><span class="pl-c1">array</span></i>, <i><span class="pl-c1">index</span></i>)</code> | <code><i><span class="pl-c1">array</span></i>[<i><span class="pl-c1">index</span></i>]</code>
<code>First Of(<i><span class="pl-c1">array</span></i>)</code> | <code><i><span class="pl-c1">array</span></i>[0]</code>
<code>Last Of(<i><span class="pl-c1">array</span></i>)</code> | <code><i><span class="pl-c1">array</span></i>[-1]</code> <a href="#note-array-5" id="noteref-array-5"><sup>5</sup></a>

<a id="note-var-1" href="#noteref-var-1"><sup>1</sup></a> Literal arrays can also be used: <code>[1,2]</code> will resolve to <code>[].append(1).append(2)</code>.  
<a id="note-var-2" href="#noteref-var-2"><sup>2</sup></a> The <code>append()</code> function is really <code>extend()</code>, as <code>[1,2].append([3,4])</code> will result in <code>[1,2,3,4]</code> rather than <code>[1,2,[3,4]]</code>. As such, nested arrays cannot be declared literally.  
<a id="note-var-3" href="#noteref-var-3"><sup>3</sup></a> <code><i><span class="pl-c1">elem</span></i></code> represents the <code>Current Array Element</code> workshop value. It must be given a name (usually <code>i</code> or <code>x</code>).  
<a id="note-var-4" href="#noteref-var-4"><sup>4</sup></a> Python's slice syntax <code>[start:end]</code> is not used because the workshop slice is start/length instead of start/end.  
<a id="note-var-5" href="#noteref-var-5"><sup>5</sup></a> You cannot use the special <code>-1</code> value at runtime. As such, setting variable <code>A</code> to <code>-1</code> then accessing <code>array[A]</code> will not return the last element.

# Control flow

Workshop function | OverPy representation
----------------- | ---------------
<code>Skip(<i><span class="pl-c1">constant</span></i>)</code> | <code>goto <i><span class="pl-c1">label</span></i></code> <a href="#note-ctrl-1" id="noteref-ctrl-1"><sup>1</sup></a>
<code>Skip(<i><span class="pl-c1">variable</span></i>)</code> | <code>goto loc+<i><span class="pl-c1">variable</span></i></code>
<code>Skip If(<i><span class="pl-c1">constant</span></i>, <i><span class="pl-c1">condition</span></i>)</code> | <code>if <i><span class="pl-c1">condition</span></i>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;goto <i><span class="pl-c1">label</span></i></code> <a href="#note-ctrl-1"><sup>1</sup></a>
<code>Skip If(<i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">condition</span></i>)</code> | <code>if <i><span class="pl-c1">condition</span></i>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;goto loc+<i><span class="pl-c1">variable</span></i></code>
<code>Abort</code> | <code>return</code>
<code>Abort If(<i><span class="pl-c1">condition</span></i>)</code> | <code>if <i><span class="pl-c1">condition</span></i>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>Abort If Condition Is False</code> | <code>if not RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>Abort If Condition Is True</code> | <code>if RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code>
<code>If(<i><span class="pl-c1">condition</span></i>)</code> | <code>if <i><span class="pl-c1">condition</span></i>:</code> <a href="#note-ctrl-2" id="noteref-ctrl-2"><sup>2</sup></a>
<code>Else If(<i><span class="pl-c1">condition</span></i>)</code> | <code>elif <i><span class="pl-c1">condition</span></i>:</code> <a href="#note-ctrl-2"><sup>2</sup></a>
<code>Else</code> | <code>else:</code> <a href="#note-ctrl-2"><sup>2</sup></a>
<code>For Global Variable(<i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">stop</span></i>, <i><span class="pl-c1">step</span></i>)</code> | <code>for <i><span class="pl-c1">variable</span></i> in range(<i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">stop</span></i>, <i><span class="pl-c1">step</span></i>):</code>
<code>For Player Variable(<i><span class="pl-c1">player</span></i>, <i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">stop</span></i>, <i><span class="pl-c1">step</span></i>)</code> | <code>for <i><span class="pl-c1">player</span></i>.<i><span class="pl-c1">variable</span></i> in range(<i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">stop</span></i>, <i><span class="pl-c1">step</span></i>):</code>
<code>End</code> | *unindent*
<code>Loop</code> |<code>while true</code> <a href="#note-ctrl-3" id="noteref-ctrl-3"><sup>3</sup></a><br>*or*<br><code>continue</code> <a href="#note-ctrl-4" id="noteref-ctrl-4"><sup>4</sup></a>
<code>Loop If(<i><span class="pl-c1">condition</span></i>)</code> | <code>while <i><span class="pl-c1">condition</span></i></code> <a href="#note-ctrl-3"><sup>3</sup></a><br>*or*<br><code>if <i><span class="pl-c1">condition</span></i>:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;continue</code> <a href="#note-ctrl-4"><sup>4</sup></a>
<code>Loop If Condition Is False</code> | <code>while not RULE_CONDITION</code> <a href="#note-ctrl-3"><sup>3</sup></a><br>*or*<br><code>if not RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;continue</code> <a href="#note-ctrl-4"><sup>4</sup></a>
<code>Loop If Condition Is True</code> | <code>while RULE_CONDITION</code> <a href="#note-ctrl-3"><sup>3</sup></a><br>*or*<br><code>if RULE_CONDITION:</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;return</code> <a href="#note-ctrl-4"><sup>4</sup></a>
<code>While(<i><span class="pl-c1">condition</span></i>)</code> | <code>while <i><span class="pl-c1">condition</span></i>:</code> <a href="#note-ctrl-2"><sup>2</sup></a>


<a id="note-ctrl-1" href="#noteref-ctrl-1"><sup>1</sup></a> <code><i><span class="pl-c1">label</span></i></code> represents the label that the <code>goto</code> instruction will jump to. Labels are an alphanumeric word followed by a colon, such as <code>lbl_0:</code>. They can only be placed after the <code>goto</code> statement, in the same rule.  
<a id="note-ctrl-2" href="#noteref-ctrl-2"><sup>2</sup></a> Currently, these instructions are decompiled using their internal functions such as `__if__()`. In the future, they will be decompiled using the proper structures.  
<a id="note-ctrl-3" href="#noteref-ctrl-3"><sup>3</sup></a> The <code>while</code> instruction is only used if not within another block; in that case, a <code>do:</code> instruction must be added at the beginning of the rule, with the necessary indentation. Note that the <code>while</code> instruction has no colon at the end.  
<a id="note-ctrl-4" href="#noteref-ctrl-4"><sup>4</sup></a> Currently, the <code>continue</code> instruction always goes to the beginning of a do/while loop. This is set to be changed in a future release, where the <code>continue</code> instruction will go to the beginning of the innermost do/while, while, or for loop.  

# Raycasts

Workshop function | OverPy representation
----------------- | ---------------
<code>Is In Line Of Sight(<i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">end</span></i>, <i><span class="pl-c1">barrierLos</span></i>)</code> | <code>raycast(<i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">end</span></i>, los=<i><span class="pl-c1">barrierLos</span></i>).hasLoS()</code>
<code>Raycast Hit Normal(<i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">end</span></i>, <i><span class="pl-c1">include</span></i>, <i><span class="pl-c1">exclude</span></i>, <i><span class="pl-c1">includePlayerObjects</span></i>)</code> | <code>raycast(<i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">end</span></i>, include=<i><span class="pl-c1">include</span></i>, exclude=<i><span class="pl-c1">exclude</span></i>, includePlayersObjects=<i><span class="pl-c1">includePlayersObjects</span></i>).getNormal()</code>
<code>Raycast Hit Player(<i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">end</span></i>, <i><span class="pl-c1">include</span></i>, <i><span class="pl-c1">exclude</span></i>, <i><span class="pl-c1">includePlayerObjects</span></i>)</code> | <code>raycast(<i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">end</span></i>, include=<i><span class="pl-c1">include</span></i>, exclude=<i><span class="pl-c1">exclude</span></i>, includePlayersObjects=<i><span class="pl-c1">includePlayersObjects</span></i>).getPlayerHit()</code>
<code>Raycast Hit Position(<i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">end</span></i>, <i><span class="pl-c1">include</span></i>, <i><span class="pl-c1">exclude</span></i>, <i><span class="pl-c1">includePlayerObjects</span></i>)</code> | <code>raycast(<i><span class="pl-c1">start</span></i>, <i><span class="pl-c1">end</span></i>, include=<i><span class="pl-c1">include</span></i>, exclude=<i><span class="pl-c1">exclude</span></i>, includePlayersObjects=<i><span class="pl-c1">includePlayersObjects</span></i>).getHitPosition()</code>

# Chase

Workshop function | OverPy representation
----------------- | ---------------
<code>Chase Global Variable At Rate(<i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">destination</span></i>, <i><span class="pl-c1">rate</span></i>, <i><span class="pl-c1">reevaluation</span></i>)</code> | <code>chase(<i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">destination</span></i>, rate=<i><span class="pl-c1">rate</span></i>, <i><span class="pl-c1">reevaluation</span></i>)</code>
<code>Chase Global Variable Over Time(<i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">destination</span></i>, <i><span class="pl-c1">duration</span></i>, <i><span class="pl-c1">reevaluation</span></i>)</code> | <code>chase(<i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">destination</span></i>, duration=<i><span class="pl-c1">duration</span></i>, <i><span class="pl-c1">reevaluation</span></i>)</code>
<code>Chase Player Variable At Rate(<i><span class="pl-c1">player</span></i>, <i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">destination</span></i>, <i><span class="pl-c1">rate</span></i>, <i><span class="pl-c1">reevaluation</span></i>)</code> | <code>chase(<i><span class="pl-c1">player</span></i>.<i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">destination</span></i>, rate=<i><span class="pl-c1">rate</span></i>, <i><span class="pl-c1">reevaluation</span></i>)</code>
<code>Chase Player Variable Over Time(<i><span class="pl-c1">player</span></i>, <i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">destination</span></i>, <i><span class="pl-c1">duration</span></i>, <i><span class="pl-c1">reevaluation</span></i>)</code> | <code>chase(<i><span class="pl-c1">player</span></i>.<i><span class="pl-c1">variable</span></i>, <i><span class="pl-c1">destination</span></i>, duration=<i><span class="pl-c1">duration</span></i>, <i><span class="pl-c1">reevaluation</span></i>)</code>
<code>Stop Chasing Global Variable(<i><span class="pl-c1">variable</span></i>)</code> | <code>stopChasingVariable(<i><span class="pl-c1">variable</span></i>)</code>
<code>Stop Chasing Player Variable(<i><span class="pl-c1">player</span></i>, <i><span class="pl-c1">variable</span></i>)</code> | <code>stopChasingVariable(<i><span class="pl-c1">player</span></i>.<i><span class="pl-c1">variable</span></i>)</code>

# Rounding

Workshop function | OverPy representation
----------------- | ---------------
<code>Round To Integer(<i><span class="pl-c1">value</span></i>, Up)</code> | <code>ceil(<i><span class="pl-c1">value</span></i>)</code>
<code>Round To Integer(<i><span class="pl-c1">value</span></i>, Down)</code> | <code>floor(<i><span class="pl-c1">value</span></i>)</code>
<code>Round To Integer(<i><span class="pl-c1">value</span></i>, To Nearest)</code> | <code>round(<i><span class="pl-c1">value</span></i>)</code>

# Vectors

Workshop function | OverPy representation
----------------- | ---------------
<code>X Component Of(<i><span class="pl-c1">vector</span></i>)</code> | <code><i><span class="pl-c1">vector</span></i>.x</code>
<code>Y Component Of(<i><span class="pl-c1">vector</span></i>)</code> | <code><i><span class="pl-c1">vector</span></i>.y</code>
<code>Z Component Of(<i><span class="pl-c1">vector</span></i>)</code> | <code><i><span class="pl-c1">vector</span></i>.z</code>


# Subroutines

Workshop function | OverPy representation
----------------- | ---------------
<code>Call Subroutine(<i><span class="pl-c1">subroutine</span></i>)</code> | <code><i><span class="pl-c1">subroutine</span></i>()</code>
<code>Start Rule(<i><span class="pl-c1">subroutine</span></i>, <i><span class="pl-c1">behavior</span></i>)</code> | <code>async(<i><span class="pl-c1">subroutine</span></i>(), <i><span class="pl-c1">behavior</span></i>)</code>
