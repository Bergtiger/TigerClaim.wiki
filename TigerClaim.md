**TigerClaim** is an add-on for [WorldGuard](https://worldguard.enginehub.org/en/latest/).
It is a simple solution to create Regions for Player.
It allows Player to create their own Region with predefined Flags like greeting, farewell, ice-melt and so on.
TigerClaim supports all Worldguard flags, also all Worldguard flag add-ons.

## Configuration

Once you have run your server with TigerClaim installed, you will find the configuration file inside the _plugins/TigerClaim_ folder: _config.yml_
You can set your config in game with the **/claim set** command.

### Settings
Setting	| Default | Description
 --- | --- | --- 
Time.Pattern|dd-MM-yyyy|Time pattern for claim name pattern
ExpandVert|true|Regions will be automatically expanded to full height
Overlapping|false|Claims can overlap existing Regions. When false this will be prevented
Radius|39|Claims without [WorldEdit](https://worldedit.enginehub.org/en/latest/) selection will be a square with this radius around the player.
Pattern|`-player-_-counter-_-time-`|Claims will be named with this pattern.
Gap|10|Claims need a gap between each other.
Height Min|-64|Claims min height by expand vert.
Height Max|320|Claims max height by expand vert.
Flags|-|Default flags that will be added when a claim is made.

### Constant
Constants are placeholders in the language and configuration file.
If you change constants you have to manually change their occurrence in these files.

## Commands

All commands begin with **/claim [cmd]** followed by parameters.

Command|Parameters|Explanation
--- | --- | ---
claim|-|Creates a Region.
plugin|-|Shows plugin version and configuration.
reload|-|Reloads plugin and configuration.
set|expandvert [true/false]|Set if regions should be automatically expanded vertical.
| |flag [flag] [value]|Set a flag [flag] to choose witch flag you want to set. If no value is given the flag will be removed.
| |gap [number]|Set the number of Blocks that have to be between the new region and old regions. If gap equals 0 the gap will be ignored.
| |time[value]|Set the time-pattern used in the pattern for naming regions.
| |pattern [value]|Set the pattern for naming regions. -player- will be replaced with the player-name and -time- will be replaced with date-pattern
| |radius [number]|Set radius of Blocks around the player for default regions.
| |min [number]|Set minimal height of a region, only by expand vert.
| |max [number]|Set maximal height of a region, only by expand vert.

### Examples

#### /claim claim
If you have the WorldEdit permission, you can select a WorldEdit selection. Cuboid and Polygon selection is supported.
If you do not have permission or have no WorldEdit selection your position is the centre and in the defined radius around you will be created a cuboid region.
You have to confirm the command. After you confirmed with /yes, it will be checked if there are conflicts with exiting region names or overlapping regions.
The counter pattern is only calculated correctly after confirmation.

## Permissions

By default no one can use TigerClaim. In order to work properly for yourself, moderators and players you must provide the proper permissions.
Players normally will only need **tclaim.claim** and **tclaim.limit.[number]** to create their own region.

Permission|Explanation
 --- | ---
tclaim.admin			|Be able to use all commands
tclaim.set			|Be able to use _/claim set_
tclaim.claim			|Be able to use _/claim claim_
tclaim.nolimit			|Be able to make limitless regions
tbuttons.plugin			|Be able to use _/claim plugin_
tbuttons.reload			|Be able to use _/claim reload_
tbuttons.worldedit		|Be able to use WorldEdit regions for _/claim claim_
tclaim.limit.[world].[number]	|Amount of allowed claims per World