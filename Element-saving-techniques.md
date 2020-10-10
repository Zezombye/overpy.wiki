## How elements are calculated

- One rule takes up one element.
- One action takes up one element.
- One rule condition takes up one element.
- One function takes up one element.
- One literal takes up one element.
  - Localized strings take instead 2 elements.
- One rule condition takes up at least one element (TODO: how many exactly?)
- Each top-level argument of an action or a rule condition takes up one less element than it would otherwise.
- Disabling rules, actions, or conditions do not change the element count.
- Custom game settings, comments and variables do not take up elements.

For example, the following code takes up 4 elements:
```python
rule "Rule 1": #1 element
    @Condition isGameInProgress() == true #1 element
    A = 0 #2 elements
```

- The rule takes up one element.
- The condition takes up one element ; both `isGameInProgress()` and `true` are functions without arguments, which take one element each, but because they are top-level they take one less element, meaning they effectively have 0 element.
- The action takes up two elements: `A` is 0 element because it is top-level, but `0` is 1 element because it is actually `Number(0)`, costing 2-1 = 1 element.

Some constants to keep in mind:

- A number takes up 2 elements.
- A global variable access takes up 2 elements.
- A global variable array index access (such as `A[12]`) takes up 5 elements.
- A custom string takes up a minimum of 5 elements, no matter the content.
- `getAllPlayers()` takes up 3 elements.

## Saving elements

### Numbers

Numbers take up two elements; and that adds up fast. There are ways however to replace some numbers to cost instead 1 element.

**Replacing 0 by `null`**

The `null` value is indistinguishable from `0`, except if it is put literally in some functions such as `hudText`. As such, it is a perfect replacement for `0` and saves one element. Sadly, most input fields will not accept `null`. OverPy does this automatically when possible.

**Replacing 0 by `false`**

In every field where you can input `0`, you can also input `false`, which also saves an element. However, `false` is not a perfect replacement for `0`: it can break some equality checks, breaks when casted to string, and can make some functions bug out, such as `random.uniform`.

The two known cases where you can neither input `false` or `null` without potentially breaking are `random.uniform` and the start of a `range` in a for loop. OverPy also does this optimization automatically when possible.

**Replacing 0 by a function**

For an effective replacement for 0, we must search for functions that would return 0 100% of the time, and that have no argument (else they will not save elements).

