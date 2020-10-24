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

## Practical code

The byte limit is currently 511 bytes.

```python
#The maximum length of the string to extract. 
#!define STR_MAX_LENGTH 6

#The base string for padding. It could be generated automatically but this saves time.
#Should be 511 - STR_MAX_LENGTH bytes in size. Here, it is 505.
globalvar strBasePadding = "mjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkflnmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjnlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmnjkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjnkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdnsfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjslnmkfljmfqsdkqsdfmjklqsdfmklsdfmkljfdsqjknlqsdffdnqze"

#These strings can also be generated automatically.
#You need additional padding up to STR_MAX_LENGTH-1.
#The lengths are in reverse because the further you go, the less padding you need.
globalvar strAdditionalPaddings = [
    "*****",
    "****",
    "***",
    "**",
    "*",
    "",
]

#The dictionary. It must contain every character we are expecting to encounter in the string to extract.
globalvar dictionary = ["A", "B", "C", "D", "E", "F", "G", "H", "I", "J", "K", "L", "M", "N", "O", "P", "Q", "R", "S", "T", "U", "V", "W", "X", "Y", "Z"]

#The current byte of the string we are extracting.
globalvar currentByte = 0

#For loop index.
globalvar i

#The string we want to extract.
globalvar strToExtract = "OVERPY"

#The string extracted so far.
globalvar strExtracted = ""

#The bytes extracted so far (as a number) This is what will actually be useful.
globalvar bytesExtracted = []

#The string that will serve as padding for finding the n-th byte.
globalvar strPadding

#The string that contains the padding + string to extract.
globalvar strToExtractPadded

rule "Extract the string":

    #Display the string extracted so far.
    print("String extracted: {}".format(strExtracted))

    #Extract the currentByte-th byte of the string.
    for currentByte in range(STR_MAX_LENGTH):

        #Generate the padding: combine the base padding, the additional padding for finding the currentByte-th byte, and the string found so far.
        strPadding = "{}{}{}".format(strBasePadding, strAdditionalPaddings[currentByte], strExtracted)

        #Generate the padding + string to extract, to compare to.
        strToExtractPadded = "{}{}{}".format(strBasePadding, strAdditionalPaddings[currentByte], strToExtract)

        for i in range(len(dictionary)):
            #Test the i-th byte of the dictionary.
            if "{}{}".format(strPadding, dictionary[i]) == strToExtractPadded:
                #The i-th byte is dictionary[i], append to the "extracted so far" variables
                strExtracted = "{}{}".format(strExtracted, dictionary[i])
                bytesExtracted.append(i)

                #We are using a goto here to not break out of the outer loop.
                goto byte_found
            wait()
        
        #If we reached this, then we tested all bytes of the dictionary and none of them matched (else we would've gone to the byte_found label).
        #Therefore, break out of the current loop as it is useless to test any more bytes.
        break
        byte_found:


    #We finished extracting; test if the extraction was successful.
    if strExtracted == strToExtract:
        print("Extraction was successful!")
    else:
        print("Extraction was not successful :(")
```

## Example usage: Displaying an battletag in fullwidth

Battletags (well, without the #1234 part as we cannot get it in the workshop) are of a length of maximum 12 characters. However, this does not mean 12 bytes, as players can have characters over 1 byte (strings are encoded in UTF-8, so any character not in the ascii table will be at least 2 bytes). This example only focuses on alphanumeric characters that are 1 byte, meaning it will not be able to extract any battletag having accented characters, CJK characters, etc.

![](https://i.imgur.com/NU7X94a.png)

```python

#The maximum length of a battletag is 12 bytes.
#!define STR_MAX_LENGTH 12

#The base string for padding. It could be generated automatically but this saves time.
#Should be 511 - STR_MAX_LENGTH bytes in size. Here, it is 499 bytes.
globalvar strBasePadding = "mjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkflnmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjnlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmnjkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjnkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdnsfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjslnmkfljmfqsdkqsdfmjklqsdfmklsdfnkaqsdfqsd\nazfer"

#These strings will be generated automatically.
globalvar paddingChar = "*"
globalvar strAdditionalPaddings = [""]

#Battletags do not accept any symbols.
globalvar dictionary = [
    "A", "B", "C", "D", "E", "F", "G", "H", "I", "J", "K", "L", "M", "N", "O", "P", "Q", "R", "S", "T", "U", "V", "W", "X", "Y", "Z",
    "a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z",
    "0", "1", "2", "3", "4", "5", "6", "7", "8", "9",
]

globalvar fullwidthLetters = [
    w"A", w"B", w"C", w"D", w"E", w"F", w"G", w"H", w"I", w"J", w"K", w"L", w"M", w"N", w"O", w"P", w"Q", w"R", w"S", w"T", w"U", w"V", w"W", w"X", w"Y", w"Z",
    w"a", w"b", w"c", w"d", w"e", w"f", w"g", w"h", w"i", w"j", w"k", w"l", w"m", w"n", w"o", w"p", w"q", w"r", w"s", w"t", w"u", w"v", w"w", w"x", w"y", w"z",
    w"0", w"1", w"2", w"3", w"4", w"5", w"6", w"7", w"8", w"9",
]

globalvar i

rule "Generate the padding strings":
    for i in range(STR_MAX_LENGTH-1):
        #Insert at the beginning of the array
        strAdditionalPaddings = "{}{}".format(strAdditionalPaddings[0], paddingChar).concat(strAdditionalPaddings)

#These are now player-specific variables as we extract each player's battletag.
playervar currentByte = 0
playervar i
playervar strToExtract = "{}".format(eventPlayer)
playervar strExtracted = ""
playervar bytesExtracted = []
playervar strPadding
playervar strToExtractPadded

#Whether the player's name was extracted successfully, and we could convert it to full width.
playervar couldNameBeExtracted
#The player's fullwidth battletag.
playervar fullwidthBattletag = ""


rule "Extract the battletag":
    @Event eachPlayer

    #Display the battletag extracted so far.
    print("battletag extracted for {}: {}".format(eventPlayer, eventPlayer.strExtracted))

    #Extract the currentByte-th byte of the string.
    for eventPlayer.currentByte in range(STR_MAX_LENGTH):

        #Generate the padding: combine the base padding, the additional padding for finding the currentByte-th byte, and the string found so far.
        eventPlayer.strPadding = "{}{}{}".format(strBasePadding, strAdditionalPaddings[eventPlayer.currentByte], eventPlayer.strExtracted)

        #Generate the padding + string to extract, to compare to.
        eventPlayer.strToExtractPadded = "{}{}{}".format(strBasePadding, strAdditionalPaddings[eventPlayer.currentByte], eventPlayer.strToExtract)

        for eventPlayer.i in range(len(dictionary)):
            #Test the i-th byte of the dictionary.
            if "{}{}".format(eventPlayer.strPadding, dictionary[eventPlayer.i]) == eventPlayer.strToExtractPadded:
                #The i-th byte is dictionary[i], append to the "extracted so far" variables
                eventPlayer.strExtracted = "{}{}".format(eventPlayer.strExtracted, dictionary[eventPlayer.i])
                eventPlayer.bytesExtracted.append(eventPlayer.i)

                #We are using a goto here to not break out of the outer loop.
                goto byte_found
            wait()
        
        #If we reached this, then we tested all bytes of the dictionary and none of them matched (else we would've gone to the byte_found label).
        #Therefore, break out of the current loop as it is useless to test any more bytes.
        break
        byte_found:


    #We finished extracting; abort if the extraction was not successful.
    if eventPlayer.strExtracted != eventPlayer.strToExtract:
        eventPlayer.couldNameBeExtracted = false
        print("battletag of {} could not be extracted".format(eventPlayer))
        return

    eventPlayer.couldNameBeExtracted = true

    #Generate the player's fullwidth battletag
    for eventPlayer.i in range(len(eventPlayer.bytesExtracted)):
        eventPlayer.fullwidthBattletag = "{}{}".format(eventPlayer.fullwidthBattletag, fullwidthLetters[eventPlayer.bytesExtracted[eventPlayer.i]])

    print("fullwidth battletag of {}: {}".format(eventPlayer, eventPlayer.fullwidthBattletag))
```

It would be possible to extract characters of more than 1 byte, however this would require a change in the extraction loop and an understanding of UTF-8 encoding.

For example, the characters `é` and `à` are respectively encoded as `c3 a9` and `c3 a0`. Meanwhile, the characters `¤` and `²` are encoded as `c2 a4` and `c2 b2`. This means that if the extractor matches `é`, it matched a `c3` byte and the character could be `é` or `à` (or maybe another unicode character which is not in the dictionary). The extractor must not append anything to the extracted string, but this time redo the test with a padding of length `511-2` on both sides (instead of `511-1`). This is left as an exercise to the reader.

# PTR stuff

Thanks to the introduction of the PTR string functions (`substring`, `strLen` and `strContains`), several improvements can be made.

## Binary search (untested)

For decompiling raw data, the same method of using a dictionary must be used. However, we can now store the whole dictionary in a string (so the best size for the dictionary goes from 10 to at least 128, most of the time 256, 384 or 512).

Moreover, the decompression speed increases tremendously thanks to `strContains`, which allows the use of a [binary search](https://www.khanacademy.org/computing/computer-science/algorithms/binary-search/a/binary-search).

Let us first determine the size of the dictionary that can be stored in a string. The string byte limit is 511, this means:

- 126 1-byte characters (all characters below 0x80, except `\0`)
- (511-126)/2 = 192 2-bytes characters (and a remaining 0.5 we cannot use :( )

This makes for a dictionary of base 318, which is pretty good. The size may vary, as the "<" and ">" characters may be actually 2 bytes, and it may be possible to use invalid unicode characters above 0xF4. You can of course go beyond that base, but you'll then have to store your dictionary in multiple strings, making your decompressor a bit more complex.

Once you have the whole dictionary in a string, you simply do a binary search with an algorithm like this (untested):

```python
dict = "\u0001\u0002...ABCDEF...{|}~...àç²¤"
charToFind = substring(data, 0, 1)
start = 0
end = 318

while True:
    if strContains(substring(dict, start, floor((start+end)/2)), charToFind):
        end = floor((start+end)/2)
    else:
        start = floor((start+end)/2)
    if end-start == 1:
        break #found the index, which is start
```

## String compression (PTR)


String compression can now be done without a dictionary, as you don't need to know all characters. Let's say I want to store the strings `["Some", "Random", "Strings"]`. This allows for 3 methods of compression:

### Method 1: Storing the lengths

The strings are concatenated in strings without a separator character, then the lengths of each string are stored in a separate array.

```
lengths = [4, 6, 7]
strings = ["SomeRandomStrings"]
```

The decompressor then iterates on the `lengths` array, does some string slices on `strings[0]`, and moves to `strings[1]` if the sum of all decompressed strings so far exceeds 128 characters.

This will most of the time be the least effective method, and method 3 should be considered.

### Method 2: Using a separator

The strings are concatenated in strings, this time using a separator character. Here it is ";", but you can use any unicode character, even ones that are not assigned (as long as they are valid).

```
strings = ["Some;Random;Strings"]
```

The decompressor then iterates through `strings[0]`, adds it to the decompressed string, then moves to the next one when it encounters the separator character.

This method is the most efficient space-wise, however it takes a lot of time compared to method 3, as it must iterate on every character.

### Method 3: Uniform length strings

Here, the length of the longest string is 7. We can add zero-width spaces to the strings so that they all are 7 characters long, then decode like in method 1 but with a constant length.

```
length = 7
strings = ["Some\z\z\zRandom\z;Strings"]
```

There may be however very few strings that are very long (for example, one string of 100 characters, while all the others are under 10 characters). A way to treat this would be to split the long string into several 10 character long strings, then concatenate it.

There may also be problems with the string byte limit, which is 511 characters. You can use `\u0001` as a zero-width space that takes two less bytes if that is a problem.

This method will likely be the best of all 3 for compressing plaintext strings.