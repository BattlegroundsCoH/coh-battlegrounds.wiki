# Introduction
The battlegrounds launcher was developed with support for not just the primary Battlegrounds mod in mind but also for other tuning mods. To implement this the launcher loads a mod package file (a JSON file) that defines the available company types and available game modes. Mod packages also define which tuning mod units are available.

# Mod Package Structure
The mod package file is a JSON file that defines which company types are available, which gamemode to use and which tuning mod to use. It can even be associated with an asset mod. Overall the mod package is of the following structure:
```json
{
  "ID": "mod_xxx",
  "Name": "My Mod Pack",
  "TuningGUID": "000000000000000000000000000000000",
  "GamemodeGUID": "000000000000000000000000000000000",
  "AssetGUID": "000000000000000000000000000000000",
  "LocaleFiles": [],
  "Gamemodes": [],
  "CustomOptions": [],
  "FactionData": [],
  "ParadropUnits": [],
  "VerificationUpgrade": "my_mod_verify",
  "Towing": {
    "IsEnabled": true,
    "IsTowed": "is_towed",
    "IsTowing": "is_towing"
  },
  "AllowSupplySystem": true,
  "AllowWeatherSystem": true,
  "TeamWeaponCaptureSquads": {}
}
```
A full example of a mod package can be found in the `mod_bg` package which is the [default package](https://github.com/JustCodiex/coh2-battlegrounds/blob/beta/main/coh2-battlegrounds/coh2-battlegrounds/bg_common/battlegrounds.mod.package.json) that is shipped with all Battlegrounds distributions. When creating your own mod package you should place the package file in **TBD**. Do **not** modify the default package file as it will cause a checksum problem.


An overview of all parameters and the meaning is found in the table below:
| Property | Description | Optional | Values |
|----------|-------------|:--------:|--------|
| ID | The unique ID of the mod package | | any string |
| Name | The display name (Cannot be localised) | | any string |
| TuningGUID | The mod GUID for the tuning pack (Decides which units are available in a company) | | Mod GUID (16-characters) |
| GamemodeGUID | The gamemode GUID (leave empty to use Battlegrounds GUID) | x | Mod GUID (16-characters) |
| AssetGUID | The asset pack GUID associated with the mod package | x | Mod GUID (16-characters) |
| LocaleFiles | Localisation files used by the packages. | | See [Locale File](https://github.com/JustCodiex/coh2-battlegrounds/blob/beta/main/coh2-battlegrounds/coh2-battlegrounds/bg_common/battlegrounds.mod.package.json) |
| Gamemodes | The game modes that are available in the mod package. | | See [Gamemode](https://github.com/JustCodiex/coh2-battlegrounds/blob/beta/main/coh2-battlegrounds/coh2-battlegrounds/bg_common/battlegrounds.mod.package.json)|
| CustomOptions | Additional options (values are visible in gamemode scripts) | x | Not Implemented |
| FactionData | List of faction-specific data. Only existing factions are supported. You *cannot* create custom factions here. | | See [Factions](https://github.com/JustCodiex/coh2-battlegrounds/blob/beta/main/coh2-battlegrounds/coh2-battlegrounds/bg_common/battlegrounds.mod.package.json) |
| ParadropUnits | List of units that can be paradropped. | x | Squad Blueprint Name |
| VerificationUpgrade | The unique name of the upgrade blueprint that is used to verify the correct tuning mod is picked.| | Upgrade Blueprint Name |
| Towing | Entry for tow settings | | See [Towing](https://github.com/JustCodiex/coh2-battlegrounds/blob/beta/main/coh2-battlegrounds/coh2-battlegrounds/bg_common/battlegrounds.mod.package.json) |
| AllowSupplySystem | Allow matches to be played with the supply system enabled. | | true/false |
| AllowWeatherSystem | Allow matches to be played with the weather system enabled. | | true/false |
| TeamWeaponCaptureSquads | List of capture squads. | x | See [Capture Squads](https://github.com/JustCodiex/coh2-battlegrounds/blob/beta/main/coh2-battlegrounds/coh2-battlegrounds/bg_common/battlegrounds.mod.package.json) |

# Locale Files

# Gamemodes

# Factions

# Towing

# Capture Squads