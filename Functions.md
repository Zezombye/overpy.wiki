Most function names in OverPy follow these rules:

- The function name is camelCased: `Create Effect` -> `createEffect`.
- Functions that take a player, or player array, as the first argument are member functions: `Teleport(Event Player, Vector(1,2,3))` -> `eventPlayer.teleport(vect(1,2,3))`. Exceptions are ̀`kill()`, ̀`heal()` and `damage()`.
- Event-related variables are keywords: `Event Was Critical Hit` -> `eventWasCriticalHit`. They have a special color in the VS Code extension.
- Function names are sometimes modified to better reflect how they would be in an actual programming language: `Control Mode Scoring Percentage` -> `getControlScorePercentage()`, `Count Of(array)` -> `len(array)`.

It is advised to rely on the VS Code autocompletion. If you cannot find a function name, decompile the workshop function to get the OverPy name.

Below are the functions that have a special syntax. The angled brackets `< >` indicate arguments; these should be replaced by the appropriate arguments.

# Math and Boolean operators
Workshop function | OverPy representation
----------------- | ---------------
`And(<op1>, <op2>)` | `<op1> and <op2>`
`Or(<op1>, <op2>)` | `<op1> or <op2>`
`Not(<op1>)` | `not <op1>`
`Compare(<op1>, <operator>, <op2>)` | `<op1> <operator> <op2>`
`Add(<op1>, <op2>)` | `<op1> + <op2>`
`Subtract(<op1>, <op2>)` | `<op1> - <op2>`
`Multiply(<op1>, <op2>)` | `<op1> * <op2>`
`Divide(<op1>, <op2>)` | `<op1> / <op2>`
`Modulo(<op1>, <op2>)` | `<op1> % <op2>` <a href="#note-op-1" id="noteref-op-1"><sup>1</sup></a>

<a id="note-op-1" href="#noteref-op-1"><sup>1</sup></a> The modulo operator has a higher precedence than the division or multiplication operator.

# Variable assignment and modification

Workshop function | OverPy representation
----------------- | ---------------
`Set Global Variable(<variable>, <value>)` | `<variable> = <value>`
`Modify Global Variable(<variable>, Add, <value>)` | `<variable> += <value>` <a href="#note-var-1" id="noteref-var-1"><sup>1</sup></a>
`Modify Global Variable(<variable>, Append To Array, <value>)` | `<variable>.append(<value>)`
`Modify Global Variable(<variable>, Divide, <value>)` | `<variable> /= <value>`
`Modify Global Variable(<variable>, Max, <value>)` | `<variable> max= <value>`
`Modify Global Variable(<variable>, Min, <value>)` | `<variable> min= <value>`
`Modify Global Variable(<variable>, Modulo, <value>)` | `<variable> %= <value>`
`Modify Global Variable(<variable>, Raise To Power, <value>)` | `<variable> **= <value>`
`Modify Global Variable(<variable>, Remove From Array By Index, <value>)` | `del <variable>[<value>]`
`Modify Global Variable(<variable>, Remove From Array By Value, <value>)` | `<variable>.remove(<value>)` <a href="#note-var-2" id="noteref-var-2"><sup>2</sup></a>
`Modify Global Variable(<variable>, Subtract, <value>)` | `<variable> -= <value>` <a href="#note-var-3" id="noteref-var-3"><sup>3</sup></a>

<a id="note-var-1" href="#noteref-var-1"><sup>1</sup></a> `<variable>++` can be used if `<value>` is 1.  
<a id="note-var-2" href="#noteref-var-2"><sup>2</sup></a> Unlike Python, this removes all occurrences of the value in the specified array.  
<a id="note-var-2" href="#noteref-var-3"><sup>3</sup></a> `<variable>--` can be used if `<value>` is 1.  

For player variables, `<player>.` is prepended to the variable. For array indexes, `[<index>]` is appended to the variable. For example:

Workshop function | OverPy representation
----------------- | ---------------
`Set Global Variable At Index(<variable>, <index>, <value>)` | `<variable>[<index>] = <value>`
`Set Player Variable(<player>, <variable>, <value>)` | `<player>.<variable> = <value>`
`Set Player Variable At Index(<player>, <variable>, <index>, <value>)` | `<player>.<variable>[<index>] = <value>`
`Modify Global Variable At Index(<variable>, <index>, Add, <value>)` | `<variable>[<index>] += <value>`
`Modify Player Variable(<player>, <variable>, Add, <value>)` | `<player>.<variable> += <value>`
`Modify Player Variable At Index(<player>, <variable>, <index>, Add, <value>)` | `<player>.<variable>[<index>] += <value>`

# Arrays

Workshop function | OverPy representation
----------------- | ---------------
`Append To Array(<array>, <value>)` | `<array>.append(<value>)` [1][2]
`Remove From Array(<array>, <value>)` | `<array>.exclude(<value>)`
`Empty Array(<array>, <value>)` | `[]`
`Sorted Array(<array>, <valueRankFunction>)` | `sorted(<array>, lambda <elem>: <valueRankFunction>)` (3)
`Filtered Array(<array>, <condition>)` | `[<elem> for <elem> in <array> if <condition>]` (3)
`Is True For All(<array>, <condition>)` | `all([<elem> for <elem> in <array> if <condition>])` (3)
`Is True For Any(<array>, <condition>)` | `any([<elem> for <elem> in <array> if <condition>])` (3)

(1) Literal arrays can also be used: `[1,2]` will resolve to `[].append(1).append(2)`.  
(2) The `append()` function is really `extend()`, as `[1,2].append([3,4])` will result in `[1,2,3,4]` rather than `[1,2,[3,4]]`. As such, nested arrays cannot be declared literally.  
(3) `<elem>` represents the `Current Array Element` workshop value. It must be given a name (usually `i` or `x`).  