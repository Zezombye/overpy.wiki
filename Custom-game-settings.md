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

You can also declare settings in a JSON file:

```js
settings "settings.opy.json"
```

This will allow for autocompletion using the JSON schema.