OverPy supports including custom game settings, using the `settings` keyword:

```js
settings {
    "main": {
        "description": "Zez's Awesome Gamemode | 31ZG4M"
    },
    "gamemodes": {
        "skirmish": {
            "enabledMaps": [
                "horizonLunarColony"
            ]
        },
        "general": {
            "heroLimit": "off",
            "roleLimit": "off"
        }
    },
    "heroes": {
        "allTeams": {
            "junkrat": {
                "enableInfiniteUlt": true,
                "enableSpawningWithUlt": true
            }
        }
    }
}
```

However, until [#149](https://github.com/Zezombye/overpy/issues/149) is implemented, it is advised to create the settings in the Overwatch UI, then to decompile them, due to the lack of autocompletion.