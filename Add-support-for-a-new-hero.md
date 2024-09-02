This guide is targeted at novices who have never touched OverPy, Node.js, or JSON data before.

1. Download DataTool. Unzip it. Place its folder somewhere you remember.

    - Recommended: `%USERPROFILE%\toolchain-release\DataTool.exe`, so you don't have to specify its location when running the script later.

1. Find the location of your Overwatch install folder (much better results when it is installed via Battle.net).

1. Install Node.js if not already installed. Latest LTS or v18+ should do the trick.

1. Open a command line/terminal window, navigate to the overpy folder (usually via `cd /path/to/overpy-folder`). Keep this open, as you'll use it a couple times throughout this guide

1. Install overpy's Node.js dependencies by running the following command: `npm install`

1. After NPM succeeds installing all modules, run the following command (making sure you replace the value for `DATATOOL_PATH` and `OVERWATCH_PATH`): `DATATOOL_PATH="/path/to/DataTool.exe" OVERWATCH_PATH="/path/to/Overwatch-install-folder" node generate-the-other-languages-doc.js --regenerateStringsFile`.

    -  ❗If running the script through WSL, make sure the DataTool path is using a Linux-like path (i.e. `/mnt/c/blablabla`), while the Overwatch path is using Windows-like path (i.e. `C:/blablabla`).

    - This should (re)generate the `strings/strings.json` file with the newest translations from the game.

1. Open `strings/strings.json` in your favorite text editor. Use a text finder tool (usually via `CTRL + F`) to search for the hero's name, its primary fire (left click), secondary fire (right click), ability 1 (Shift key), ability 2 (E key), and ultimate (Q key), and passive (if the hero has one).

    - These have to be as they appear in game! For example, Lucio should be searched as "Lúcio", not "Lucio".

    - You can use the Overwatch wiki to quickly copy these <https://antifandom.com/overwatch/wiki/Heroes#Hero_roster>.

1. You should find one or more entries with the matched text in the `en-US` field: `"en-US": "(text you searched for)"`. That field should be contained inside some curly braces with the key `(some numbers and letters).(a few more numbers and letters)`: `"000000NHERO.07C": { "en-US": "(text you searched for)" }`.

	- In case you find multiple... Uhhh, just pick one at random, I guess. As long as the text contains _only_ what you searched for, then it should be fine... (?.

1. Copy the `(some numbers and letters)` to the **left** of the period. Keep those somewhere for a sec, as we'll need them later.

1. Open `src/data/heroes.ts` in your favorite text editor. Scroll to the very bottom, and add an entry for the new hero right below the previous one (all lowercase).

1. Add a `guid` field, and new subfields for `primaryFire`, `secondaryFire`, `ability1`, `ability2`, and `ultimate` with respective `guid` fields as well. You can leave these values empty. See example below.

    ```js
    const heroKw = {
      // ...
      "previousHero": {
        // ...
      },
      "newHero": {
        "guid": "000000HERON",
        "primaryFire": {
          "guid": "000000PRIMF"
        },
        "secondaryFire": {
            "guid": "000000SCNDF"
        },
        "ability1": {
          "guid": "000000ABIL1"
        },
        "ability2": {
          "guid": "000000ABIL2"
        },
        "ultimate": {
          "guid": "000000ULTIM"
        }
      }
    }
    //end-json
    ```

1. Open Overwatch, create a custom lobby, open Settings → Heroes → (new hero), and keep this screen open.

1. In `src/data/customGameSettings.ts`, scroll to where it says `"heroes": {`, then scroll to `"values": {`.

1. Under `__generalAndEachHero__`, go through each entry.

    - If the entry has an `include` field: add the hero's name to that list if and only if in the custom lobby settings you see that setting.

    - If the entry has an `exclude` field: add the hero's name to that list if and only if in the custom lobby settings you _don't see_ that setting.

    - Entry has neither field: by default, the new hero will have this setting on. If in the custom lobby settings you don't see the setting, then create an `exclude` field and add the hero's name to it.

    - For example, Mercy has `enablePassive` (shown as "Angelic Descent" in game), so we add her to the list `enablePassive.include`. On the other hand, Lúcio doesn't have `projectileGravity%` (shown as "Projectile Gravity" in game), so we add him to the list `projectileGravity%.exclude`.

    - ❗The hero's name you add must match _exactly_ with the name of the entry you added for the new hero in `src/data/heroes.ts`.

1. Do the same for `__eachHero__`.

1. Ok, now for the somewhat complex part: in case there were any settings in the custom lobby page for the hero that you haven't covered yet, or are too custom for the hero in question (for example: ability durations, enabled weapons, etc.), you will need to add an entry for your hero on the same level as the `__generalAndEachHero__` and `__eachHero__` entries you were modifying before. Here, create a new subentry called `values`, and inside add entries for the missing abilities.

    - To make this easier, you can check for other heroes who may have similar settings, and copy their setting. For example, a lot of heroes have an `ability1/ability2Duration%`, which is added manually in their own entry (outside of `__generalAndEachHero__`/`__eachHero__`).

    - Other heroes, like Mercy and Torbjörn, have a `weaponsEnabled` setting, with a dropdown menu to select which weapons the hero could use. If the new hero has a setting like that, in the entries for Mercy and Torbjörn you may find how that should be configured.

    - If your new hero has a setting that doesn't really align with a setting another hero already has, let @netux or @CactusPuppy know, and we should be able to help :).

    - Each setting you add should also have translations, which you must configure via the `guid`. At this point you should have an intuition on how to get those GUIDs from the translation keys in `strings/strings.json`.

    - Below is an example of how this entry would look for a new hero with an "(Ability 1) Duration Scalar" and "Weapons Enabled" setting.

    ```js
    const customGameSettingsSchema = {
      // ...
      "heroes": {
        "values": {
          // ...
          "__eachHero__": { /* ... */ },
          // ...
          "otherHero": {
            "values": {
              // ...
            }
          },
          "newHero": {
            "values": {
              "ability1Duration%": {
                "values": "__percent__",
                "min": 10,
                "max": 500,
                "default": 100,
                "guid": "000000AB1DU"
              },
              "weaponsEnabled": {
                "values": {
                  "all": {
                    "guid": "000000ALLWEA"
                  },
                  "weapon1": {
                    "guid": "000000WEP001"
                  },
                  "weapon1": {
                    "guid": "000000WEP002"
                  }
                }
              }
            }
          }
        }
      }
    }
    ```

1. Finally, in command line/terminal window you had opened at the beginning, run `DATATOOL_PATH="/path/to/DataTool.exe" OVERWATCH_PATH="/path/to/Overwatch-install-folder" node generate-the-other-languages-doc.js`.

    - This should add the translations from `strings/strings.json` to all the stuff you added in `src/data/heroes.ts` and `src/data/customGameSettings.ts`.