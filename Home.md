Welcome to the Fishing wiki!

## Video Overview ( Original Creator is Colon Blow ) 
[![Alt text](https://img.youtube.com/vi/ZKO_OYChGrY/0.jpg)](https://www.youtube.com/watch?v=ZKO_OYChGrY)

## Overview
The yellow fishing rod acts like a wooden spear, Red fishing Pole acts like a stone spear with a fishing bonus. Depending on what spear you make them from.

Players can use Spear, Bow, or Crossbow to fish up fish and minnows from Rivers and Open water areas.  Jabbing, Throwing, or Shooting Water gives players a chance for a successful catch. The new casting mode allows players to typecast command while holding a spear to "cast" fish. Bonuses are granted depending on the time of day, quality of weapon, what you wear, and what have on you. By default, there is a very small chance of random loot crates as well. arg...buried treasure mateys !!

**How to Fish**
First, Head off and find some water. You need to be within a few meters or even standing in it. Take your Spear and jab the water floor and then you have a chance to haul in a fish. You can also use your Bow, Compound Bow, or Crossbow to get near the water and shoot at it.

Or, while holding a handmade fishing pole and looking at water, type `/castpole` or in F1 console type `castpole`, then a Bobber will appear out in the water and a countdown bar will appear onscreen. when the bar disappears, you will either catch something or not !!

**Modifiers/Options to Chance to Catch fish**
*   Using Wood Spear or Bow gives the player a default chance to catch fish.
*   Bonus if using a Stone Spear or Crossbow or Compound Bow
*   Bonus if wearing Boonie cap
*   Bonus for carrying Pookie Bear on you :)
*   Bonus when Fishing around Sunrise and Sunset times.

**Current Available Catch:**
*   Dingus Fish - Common fish
*   Red Snapper  - Common fish
*   Atlantic Cod  - UnCommon fish
*   Bass - Rare fish
*   Medium Trout - Rare
*   Khan Fish - Super Rare
*   Random Item - by default, if a fish is caught, there is a very small chance to also pull up a loot crate.

Loot crates include: Basic, Elite, Mine, Normal, Normal2

## Permissions
- `fishing.allowed` - will allow authorized players/group to be able to fish with bow, spear, crossbow or if they have a castable fishing pole already.
- `fishing.makepole` - will allow authorized players/groups to make the castable fishing poles.
- `fishing.repairpole` - Gives the ability to repair their fishing poles using the chat command and costs wood!
- `fishing.unlimited` - Poles never lose condition with this perm.

## Commands
**Mouse**
- `Left Mouse Button` - while looking at water and holding a handmade fishing pole, this will "cast" a fishing line out in the water. A fishing bobber will appear at the fishing location. Once the on-screen timer goes down. it will return a fish or not. :)

**Chat**
- `/castpole` - while looking at water and holding a handmade fishing pole, this will "cast" a fishing line out in the water. A fishing bobber will appear at fishing location. Once the on-screen timer goes down. it will return a fish or not. :)
- `/makepole` - while holding any type of spear, type this and it will make a brand new handmade fishing pole and place it in your inventory.
- `/fishchance`   -  returns the percentage chance you will catch a fish and the current time of day. 
- `/repairpole`   -repairs their fishing poles using the chat command and costs wood!

**Console**
- `castpole` - while looking at water and holding a handmade fishing pole, this will "cast" a fishing line out in the water. A fishing bobber will appear at fishing location. Once the on-screen timer goes down. it will return a fish or not. :)
- `makepole` - while holding any type of spear, type this and it will make a brand new handmade fishing pole and place it in your inventory.

## Conifguration
```json
{
  "CatchSoundEffect": "assets/unimplemented/fishing_rod/vm_fishing_rod/catch_fish.prefab",
  "MissedSoundEffect": "assets/unimplemented/fishing_rod/vm_fishing_rod/catch_empty.prefab",
  "RepairSoundEffect": "assets/bundled/prefabs/fx/repairbench/itemrepair.prefab",
  "ChatPrefix": "<color=#32CD32>Fishing</color>: ",
  "UsePopup": true,
  "UseFishIcons": true,
  "DefaultFishIcon": "https://i.imgur.com/rBEmhpg.png",
  "IconDisplayTime": 6.0,
  "ShowFishCatchIconAnchorMin": "0.220 0.03",
  "ShowFishCatchIconAnchorMax": "0.260 0.10",
  "UseServerRewards": false,
  "UseEconomics": true,
  "UseCustom": false,
  "CurrencyShortname": "scrap",
  "CurrencySkin": 0,
  "CurrencyName": "",
  "UseRandomLootBox": true,
  "LootBoxDespawnTime": 200.0,
  "EnableSpearTimer": true,
  "ReAttackTimer": 6.0,
  "EnableCastTimer": true,
  "TimeTillReCastPole": 6.0,
  "EnableConditionLoss": true,
  "RepairItemCost": 10,
  "MaxItemCondition": 150.0,
  "ConditionLossMax": 5.0,
  "ConditionLossMin": 1.0,
  "DefaultCatchChance": 100,
  "WeaponModifier": false,
  "WeaponModifierBonus": 10,
  "AttireModifier": false,
  "AttireModifierBonus": 10,
  "AttireBonousID": -23994173,
  "ItemModifier": false,
  "ItemModifierBonus": 10,
  "ItemBonusID": -1651220691,
  "TimeModifier": false,
  "FishConfigs": [
    {
      "DisplayName": "Red Snapper",
      "Icon": "https://i.imgur.com/vvovLM2.png",
      "SkinID": 2489018062,
      "Amount": 1,
      "Currency": 1.0,
      "Rarity": 30.0
    },
    {
      "DisplayName": "Bass",
      "Icon": "https://i.imgur.com/RYnkZbr.png",
      "SkinID": 2489017909,
      "Amount": 1,
      "Currency": 1.0,
      "Rarity": 10.0
    },
    {
      "DisplayName": "Alantic Cod",
      "Icon": "https://i.imgur.com/Y0H9VNF.png",
      "SkinID": 2489017761,
      "Amount": 1,
      "Currency": 1.0,
      "Rarity": 20.0
    },
    {
      "DisplayName": "Medium Trout",
      "Icon": "https://i.imgur.com/JgNvQlm.png",
      "SkinID": 2489017627,
      "Amount": 1,
      "Currency": 1.0,
      "Rarity": 8.0
    },
    {
      "DisplayName": "Khan Fish",
      "Icon": "https://i.imgur.com/MBiW2G7.png",
      "SkinID": 2489010628,
      "Amount": 1,
      "Currency": 1.0,
      "Rarity": 2.0
    },
    {
      "DisplayName": "Dingus Fish",
      "Icon": "",
      "SkinID": 2421824368,
      "Amount": 1,
      "Currency": 1.0,
      "Rarity": 30.0
    }
  ],
  "LootBoxConfigs": [
    {
      "DisplayName": "Common Crate",
      "Rarity": 40,
      "Prefab": "assets/bundled/prefabs/radtown/crate_normal.prefab"
    },
    {
      "DisplayName": "Second Common Crate",
      "Rarity": 30,
      "Prefab": "assets/bundled/prefabs/radtown/crate_normal_2.prefab"
    },
    {
      "DisplayName": "Basic Crate",
      "Rarity": 20,
      "Prefab": "assets/bundled/prefabs/radtown/crate_basic.prefab"
    },
    {
      "DisplayName": "Mine Crate",
      "Rarity": 8,
      "Prefab": "assets/bundled/prefabs/radtown/crate_mine.prefab"
    },
    {
      "DisplayName": "Elite Crate",
      "Rarity": 2,
      "Prefab": "assets/bundled/prefabs/radtown/crate_elite.prefab"
    }
  ],
  "TimeConfigs": [
    {
      "After": 0.0,
      "Before": 4.0,
      "CatchChanceBonous": 3
    },
    {
      "After": 8.0,
      "Before": 12.0,
      "CatchChanceBonous": 5
    },
    {
      "After": 16.0,
      "Before": 20.0,
      "CatchChanceBonous": 7
    },
    {
      "After": 20.0,
      "Before": 24.0,
      "CatchChanceBonous": 10
    }
  ]
}
```

## Localization
```json
{
  "missed": "Dang the fish got away...",
  "notlookingatwater": "You must be aiming at the water!",
  "notstandinginwater": "You must be standing in water!",
  "alreadyfishing": "You are already fishing dingus!",
  "toosoon": "Please wait to try that again!",
  "cantmove": "You must stay still while fishing!",
  "wrongweapon": "You are not holding a fishing pole!",
  "correctitem": "You must be holding a spear to make a fishing pole!",
  "fishcaught": "You've reeled in {0}, {1}, \n rarity for this fish is {2}%",
  "fishcaughtmoney": "You've reeled in {0}, {1}, \n Earned {2} coins \n Rarity {3}%",
  "randomitem": "You found something in the water!?",
  "chancetext1": "Your chance to catch a fish is : {0}",
  "chancetext2": "at Current time of : ",
  "NoItem": "You are not holding a fishing pole!",
  "Repaired": "Your fishing pole has been repaired!",
  "NotEnough": "You did not have enough wood {0} \n To repair your rod",
  "AlreadyMax": "Is already at max repairability!",
  "Warning": "Warning total combined Catch chances cannot exceed 100%",
  "ErrorName": "Aye fishy needs a name! {0}\n Please update config, you got nothing!",
  "LootBox": "Hey! Your fishing line got caught on something!? \n {0}"
}
```

* This update 2.0.15
* Added Working Zlevels Support Patch/feature update pending on the Zelvels plugin.
* Added Experimental PlayerChallenges Support
* Added API system

* This update 2.0.14
* Fixed not being able to craft multiple poles with /makepole command 
* Fixed losing a stack of spears.
* Added basic value updater feature to config. 

* This update 2.0.13
* Fixes Global broadcast issue when having popups enabled.

* This Beta Update 2.0.12
* This update fixes being able to fish anywhere issues.

* This Beta Update 2.0.11 /work in progress! 
* Fixed Pollution of oxide naming space
* Added Image Library Support
* Updated Image URL links
* Removed more missed debug code. 
* Performance Improvements

* This Beta Update 2.0.01
* Fixed Sound/Effect issues
* Converted to a CovalencePlugin
* Re-structured the code order to not be spaghetti
* Removed Debug code
* Fixed Compound Bow fuck up during re-write.

* This is a 2.0.0 release
The cs file for the beta will be called Tsuri as to not conflict with the master branch!
Once ready the Fishing master branch will get updated. ( Officially )

Known Bugs ( Animations/Sounds affect nearby player if too close )

* Added SkinId Support
* Added Custom Name Support
* Added Icon timer config option
* Added Icon Position settings in the config
* Added Durability options on the fishing pole
* Added a repair pole chat command that costs wood and the amount
* New chat command is /repairpole
* Added sound effects/animation
* Added PopupNotification Plugin Support
* Added Currency Integration features
* Added New permission fishing.unlimited ( lets you bypass the condition loss while fishing if enabled )
* Had to repair a lot of the old code logic took days to debug it all...
* New Features
* Create as many fish as you want inside the config
* The same goes for the Custom Time bonus chances
* Same for the LootBoxCrates
* Much more to be done/in the works

Warning! 
Adding more fish or changing the default fish values
is not recommended unless you make sure total fishes Percentages
= 100%! you cannot exceed this value yet at this time. 
The same goes for the LootBoxCrate values! 

Warning! 
Any/All Bonus Chance modifiers that are enabled! + the Default Catch Chance!
Must not exceed 100%! ( at this time will be more adjustable later )

Warning! Fish names shouldn't be empty! Name those fishy's! :D