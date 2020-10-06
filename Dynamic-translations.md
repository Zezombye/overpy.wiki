By casting values to string and comparing them to hardcoded strings, it is possible to display strings that are in the player's language.

The value `Map.PRACTICE_RANGE` is one of the few that have separate translations for each language, and is therefore a good language detector. Using a dictionary, we can map the translation of practice range to our translated strings:

```python
print({
 "Practice Range": "english string",
 "Trainingsbereich": "german string",
 "Champ de tir": "french string",
}["{}".format(Map.PRACTICE_RANGE)])
```

It is important however that `"{}".format(Map.PRACTICE_RANGE)` be evaluated client-side. This means it must be in the action directly (cannot be stored into a variable), and the reevaluation must include strings. Else, it will instead take the language of the host when starting the game (unsure).

This dictionary compiles to:

```python
["english string", "german string", "french string"][max(false, ["Practice Range", "Trainingsbereich", "Champ de tir"].index("{0}".format(Map.PRACTICE_RANGE)))]
```

We can save elements by caching the practice range translations. However, this only works if you have translations for each language, and all translations will have to be in the same order:

```python
globalvar practiceRangeTranslations = ["Practice Range", "Trainingsbereich", "Champ de tir"]

print(["english string", "german string", "french string"][max(false, practiceRangeTranslations.index("{0}".format(Map.PRACTICE_RANGE)))])
```

And, to keep it a dictionary, we can make it a JS macro:


```js
const availableLanguages = ["en-US", "de-DE", "fr-FR"]

//check if all languages are here
for (var lang of availableLanguages) {
    if (!translations[lang]) {
        throw new Error("Missing language '"+lang+"'");
    }
}

//check if we put a language that isn't available
for (var key in translations) {
    if (!availableLanguages.includes(key)) {
        throw new Error("Language '"+key+"' is invalid");
    }
}

JSON.stringify(availableLanguages.map(x => translations[x]))+'[max(false, practiceRangeTranslations.index("{0}".format(Map.PRACTICE_RANGE)))]';
```

```python
#!define i18nstr(translations) __script__(i18nstr.js)

print(i18nstr({
    "en-US": "English string",
    "fr-FR": "French string",
    "de-DE": "German string",
}))
```
//todo