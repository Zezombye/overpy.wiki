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
#Should be 511 - STR_MAX_LENGTH - 1 bytes in size. Here, it is 505.
globalvar strBasePadding = p"mjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkflnmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjnlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmnjkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjnkdqfslqfdmjskjsldmkfljmfqsdksfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjsldmkfljmfqsdnsfdkjmlkjlmkmjlksqmjsfdmljkfqdsmjlkdqfslqfdmjskjslnmkfljmfqsdkqsdfmjklqsdfmklsdfmkljfdsqjknlqsdffdnqze"

#These strings can also be generated automatically.
#You need additional padding up to STR_MAX_LENGTH-2.
#The lengths are in reverse because the further you go, the less padding you need.
globalvar strAdditionalPaddings = [
    p"*****",
    p"****",
    p"***",
    p"**",
    p"*",
    p"",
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

## Example code: Extracting a username