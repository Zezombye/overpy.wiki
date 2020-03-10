# Inline if/else

You can use Python's inline if/else construct: 

```python
A = 3 if B == 4 else 5
```

This is internally resolved to:
```python
A = [5,3][1*not (B == 4)]
```

Note that boolean operators also short-circuit, allowing you to do Bash-like inline if/else:

```python
A = C and B or D
#equivalent to:
A = B if C else D
```

However, OverPy always compiles to the first form, due to the fact that boolean operators do not accept all values.

This is also useful for dynamic strings:

```python
"{} {} left".format(nbEnemies, "enemies" if nbEnemies > 1 else "enemy")
```

# Switches

Switches are a good way to transform an if/elif/else chain into something more optimized:

```python
switch A:
    case Hero.ANA:
        B = 2
        break
    case Hero.ASHE:
        B = 3
        break
    default:
        B = 4
```

This is equivalent to:
```python
if A == Hero.ANA:
    B = 2
elif A == Hero.ASHE:
    B = 3
else:
    B = 4
```

However, the switch statement compiles to a `Skip` with automatically calculated indexes, which has the advantage of not reevaluating `A`.

Keep in mind that fallthrough is enabled, so if you don't have a `break` instruction, the execution continues to the next `case` statement.

# Dictionaries

In the above case, we always set the same variable. Therefore, a dictionary can be used:

```python
B = {
    0: 4,
    Hero.ANA: 2,
    Hero.ASHE: 3,
}[A]
```

The workshop has no concept of exceptions, and therefore if a key doesn't exist, the first value of the dictionary is taken.

This dictionary is internally converted to:
```python
B = [4, 2, 3][[0, Hero.ANA, Hero.ASHE].index(A)]
```

Therefore, a dictionary cannot be declared alone; it must always be accessed.

# Inline arrays

Inline arrays, such as `[1,2,3]` are extremely useful, even if simple to use. They allow completely bypassing the need for strings in variables.

Here is for example some code that displays a progress bar:

```python
@Rule "Player is resurrecting"
@Event eachPlayer
if eventPlayer.isRezzing:
    do:
        if eventPlayer.rezTimer/REZ_DURATION*10 > eventPlayer.progressBarInt:
            destroyHudText(eventPlayer.progressHudText)
            wait(0.016)
            if eventPlayer.rezTimer < REZ_DURATION/10:
                createRezHud("Resurrecting {}... □□□□□□□□□□".format(eventPlayer.rezTarget))
            elif eventPlayer.rezTimer < REZ_DURATION/10*2:
                createRezHud("Resurrecting {}... ■□□□□□□□□□".format(eventPlayer.rezTarget))
            elif eventPlayer.rezTimer < REZ_DURATION/10*3:
                createRezHud("Resurrecting {}... ■■□□□□□□□□".format(eventPlayer.rezTarget))
            elif eventPlayer.rezTimer < REZ_DURATION/10*4:
                createRezHud("Resurrecting {}... ■■■□□□□□□□".format(eventPlayer.rezTarget))
            elif eventPlayer.rezTimer < REZ_DURATION/10*5:
                createRezHud("Resurrecting {}... ■■■■□□□□□□".format(eventPlayer.rezTarget))
            elif eventPlayer.rezTimer < REZ_DURATION/10*6:
                createRezHud("Resurrecting {}... ■■■■■□□□□□".format(eventPlayer.rezTarget))
            elif eventPlayer.rezTimer < REZ_DURATION/10*7:
                createRezHud("Resurrecting {}... ■■■■■■□□□□".format(eventPlayer.rezTarget))
            elif eventPlayer.rezTimer < REZ_DURATION/10*8:
                createRezHud("Resurrecting {}... ■■■■■■■□□□".format(eventPlayer.rezTarget))
            elif eventPlayer.rezTimer < REZ_DURATION/10*9:
                createRezHud("Resurrecting {}... ■■■■■■■■□□".format(eventPlayer.rezTarget))
            else:
                createRezHud("Resurrecting {}... ■■■■■■■■■□".format(eventPlayer.rezTarget))
            eventPlayer.progressHudText = getLastCreatedText()
        wait(0.1)
    while RULE_CONDITION
```

This can be converted to a switch:
```python
@Rule "Player is resurrecting"
@Event eachPlayer
if eventPlayer.isRezzing:
    do:
        if eventPlayer.rezTimer/REZ_DURATION*10 > eventPlayer.progressBarInt:
            destroyHudText(eventPlayer.progressHudText)
            wait(0.016)
            switch floor(eventPlayer.rezTimer/10):
            case 1:
                createRezHud("Resurrecting {}... □□□□□□□□□□".format(eventPlayer.rezTarget))
            case 2:
                createRezHud("Resurrecting {}... ■□□□□□□□□□".format(eventPlayer.rezTarget))
            case 3:
                createRezHud("Resurrecting {}... ■■□□□□□□□□".format(eventPlayer.rezTarget))
            case 4:
                createRezHud("Resurrecting {}... ■■■□□□□□□□".format(eventPlayer.rezTarget))
            case 5:
                createRezHud("Resurrecting {}... ■■■■□□□□□□".format(eventPlayer.rezTarget))
            case 6:
                createRezHud("Resurrecting {}... ■■■■■□□□□□".format(eventPlayer.rezTarget))
            case 7:
                createRezHud("Resurrecting {}... ■■■■■■□□□□".format(eventPlayer.rezTarget))
            case 8:
                createRezHud("Resurrecting {}... ■■■■■■■□□□".format(eventPlayer.rezTarget))
            case 9:
                createRezHud("Resurrecting {}... ■■■■■■■■□□".format(eventPlayer.rezTarget))
            default:
                createRezHud("Resurrecting {}... ■■■■■■■■■□".format(eventPlayer.rezTarget))
            eventPlayer.progressHudText = getLastCreatedText()
        wait(0.1)
    while RULE_CONDITION
```

The loop can completely be removed by using a dictionary and another rule, which also removes the artifacts caused by hud text creation:

```python
@Rule "Player is resurrecting"
@Event eachPlayer
if eventPlayer.isRezzing:
    createRezHud("Resurrecting {}... {}".format(eventPlayer.rezTarget, {
        0: "□□□□□□□□□□",
        1: "■□□□□□□□□□",
        2: "■■□□□□□□□□",
        3: "■■■□□□□□□□",
        4: "■■■■□□□□□□",
        5: "■■■■■□□□□□",
        6: "■■■■■■□□□□",
        7: "■■■■■■■□□□",
        8: "■■■■■■■■□□",
        9: "■■■■■■■■■□",
    }[floor(eventPlayer.rezTimer/10)]))
    eventPlayer.progressHudText = getLastCreatedText()

@Rule "player is no longer resurrecting"
@Event eachPlayer
if not eventPlayer.isRezzing:
    destroyHudText(eventPlayer.progressHudText)
```

As the dictionary value is always a number, we can use inline arrays:

```python
@Rule "Player is resurrecting"
@Event eachPlayer
if eventPlayer.isRezzing:
    createRezHud("Resurrecting {}... {}".format(eventPlayer.rezTarget, [
        "□□□□□□□□□□",
        "■□□□□□□□□□",
        "■■□□□□□□□□",
        "■■■□□□□□□□",
        "■■■■□□□□□□",
        "■■■■■□□□□□",
        "■■■■■■□□□□",
        "■■■■■■■□□□",
        "■■■■■■■■□□",
        "■■■■■■■■■□",
    ][floor(eventPlayer.rezTimer/10)]))
    eventPlayer.progressHudText = getLastCreatedText()

@Rule "player is no longer resurrecting"
@Event eachPlayer
if not eventPlayer.isRezzing:
    destroyHudText(eventPlayer.progressHudText)
```

Keep in mind that internal arrays are compiled using the `Append To Array` function, which functions like Python's `extend()`, meaning that `[[1,2],[3,4]]` will actually be `[1,2,3,4]`. For this reason, you also cannot use arrays as keys for dictionaries, or `case` values.
