# Rules

A rule starts with the `@Rule "rule name"` annotation and ends with another `@Rule` annotation, or the end of the file.

Rule-specific data is also in annotations. They can be in any order, though note the `@Rule` annotation must always be the first one.

The different annotations are:

- `@Event global`: specifies the event type, such as `global` or `eachPlayer`.
- `@Team all`: the team targeted by this rule (can be omitted). Valid values are: `all`, `1`, `2`
- `@Slot 11`: the slots targeted by this rule (can be omitted). Valid values are `0`-`11`.
- `@Hero widowmaker`: the hero targeted by this rule (can be omitted).
- `@SuppressWarnings w_unsuitable_event`: suppresses a warning for this rule (instead of globally).
- `@Disabled`: generates the rule as disabled.

# Subroutines

The special "subroutine" event type is represented with python's function syntax. As such, a rule with a subroutine "mySub" would be:

```python
@Rule "rule_name"
def mySub():
    A = 2
```

The `def` statement must cover the whole rule. Due to the limitations of the workshop subroutines, no parameters are allowed, and no return value is allowed.

# Rule conditions

A rule condition is represented by an `if` statement. An `if` statement is interpreted as a rule condition if:

- The `if` statement is the first instruction of the rule.
- The `if` statement has no indentation.
- The `if` statement covers the whole rule, with no `else` or `elif`.

For example, in the following rule:

```python
@Rule "rule1"
@Event global
if A == 2:
    if B == 3:
        C = 2
```

The first `if` is interpreted as a rule condition, while the second `if` is interpreted as a normal condition (and compiled as actions).

Multiple conditions are represented by the `and` operator in a rule condition, as long as the `and` operator is not within parentheses:

```python
@Rule "rule2"
@Event global
if A == 2 and (B == 3 and C == 4):
    C = 4
```

This will generate a rule with 2 separate rule conditions `A == 2` and `B == 3 and C == 4`.