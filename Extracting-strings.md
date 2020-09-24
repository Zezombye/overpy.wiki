## Explanation

By exploiting the byte limit, it is possible to extract each character from strings, assuming a relatively low amount of possible characters.

Let's say I want to extract the string "OVERPY".

All we can do with strings is concatenation and direct comparison (using the == and != operators). As we cannot do sort comparison (\< or \>) we cannot do a binary search. The only way to extract this string would be to bruteforce, testing if the string is "AAAAAA", "AAAAAB", ..., "ZZZZZZ". Obviously this is impractical within the workshop: even at 128 guesses per tick, it would take more than 10 hours at the worst case.

However, with the byte limit, we can bruteforce each character, making it possible to extract a string in a reasonable time.

Let's assume the byte limit is 8. Therefore, if I try to create a string beyond 8 characters, it will get cut off:
```python
"{}{}".format("1234567", "OVERPY") #"1234567O"
```

The second string is the string we are extracting, while the first string is the "padding string".

We can therefore iterate through each character to extract the first character:

```python
"1234567A" == "1234567O"
"1234567B" == "1234567O"
"1234567C" == "1234567O"
...

"1234567N" == "1234567O"
"1234567O" == "1234567O" #true!
```

We found the first character, which is "O". Therefore, we create a padding string of 6 characters (not 7), and we append "O" to it.
We iterate again:

```python
"123456OA" == "123456OV"
"123456OB" == "123456OV"
...
"123456OV" == "123456OV"
```

We found the 2nd character, which is "V". Create a padding string of 5 characters, append "OV" to it, iterate again:

```python
"12345OVA" == "12345OVE"
"12345OVB" == "12345OVE"
...
"12345OVE" == "12345OVE"
```

We eventually try to iterate at the 7th character (which doesn't exist):

```python
"1OVERPYA" == "1OVERPY"
"1OVERPYB" == "1OVERPY"
...
"1OVERPYZ" == "1OVERPY"
```

We iterated through the whole dictionary (letters from A to Z) and didn't find a match! This means two things: either we reached the end of the string (as is the case here), or there is a character not in our dictionary (such as punctuation or a lowercase letter).

To check if we reached the end of string, we compare the string found so far with the string we are extracting:

```python
"OVERPY" == "OVERPY" #true
```

If this were false, then we are missing a character in our dictionary.

## Example code: Extracting a battletag