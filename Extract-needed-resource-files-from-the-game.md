# Update resource files

## "resources" folder
PSSE works with a bunch of resource files, which need to be updated alongside your game.
My releases always contain the latest resource files at the time I publish them, but the games gets updates more often than PSSE so you may want to update them manually.

> While it's possible to input older resource files that way I don't recommend it unless you are 100% sure you know why you'd want to do that.

To do so, just create a folder named `resources` in the same directory as PSSE.exe and put the resource files in it. PSSE will look for the following files (as for _v1.4.7_) in this folder and load them instead of its default built-in files if found :
* **MegaStone.bin**: lists every megastone in the game and the pokemon they are destined to.
* **MissionCard.bin** : contains a list of available cards and missions for each card.
* **pokemonAbility.bin**: lists every skills and infos about them (such as skill exp needed for each skill level)
* **pokemonData.bin**: lists every pokemon and every info about them (type, talent, BP,...)
* **pokemonLevel.bin**: lists exp needed for each level and BP.
* **stageData.bin**: lists Normal stages.
* **stageDataEvent.bin**: lists current Event stages.
* **stageDataExtra.bin**: lists Expert stages.
* **Pokedex_US.bin**: contains a lot of strings from the game, mostly here to give the descriptions of each skill.
* **PokeLoad.bin**: lists which stages can be randomly picked in Survival mode depending on the step you're on.

> Make sure the files you put in your `resources` folder are correctly named, or PSSE won't recognize them.

_tl,dr: PSSE uses files from the game. Each release is packed with the latest version of these files at their time, but if you want to work properly on higher versions of the game you'll need to fetch them manually. Here's how you do:_

## Update instructions

### Extract files
Resource files can be obtained from 2 locations:
* **The game's .cia** contains files from the last "big" update (downloaded from eshop, updates first or second digit of version number)
* **Extdata** contains files from the latest update (in-game update, only changes the last digit of version number) _that differ from the latest "big" update_ (added or changed).

> Unless a version 1.5 or higher has been released for Shuffle you won't need to extract files from the .cia, so chances are you should take a look at the "From extdata" section instead.

#### From game's .cia
> You'll need to have Luma3DS 8.0+ correctly installed on your 3DS for this, check [3ds.guide](http://3ds.guide) if you don't know where to get started on this. The following instructions have been taken from [here](https://3ds.guide/godmode9-usage) (_Dumping a Title_ section).
1. Boot your device while holding (Start) to launch the Luma3DS chainloader menu
2. Launch GodMode9 by pressing (A)
3. Navigate to `[A:] SYSNAND SD` then `title`
4. Navigate to `00040000` then `00141000`
5. Navigate to `content`
6. Press (A) on the .tmd file to select it, then select “TMD file options…”, then select “Build CIA (standard)”. This will output the game's .cia in `/gm9/out` on your SD card.
> While on “TMD file options…” menu you can select “Show title info” to check that you selected the correct title. If you see Pokemon Shuffle's icon you're good to go.
7. Power down your console (R+Start) and insert your SD card into your computer. 
8. Copy the game's .cia from `/gm9/out` on your SD card to your computer and rename it to something simpler like `shuffle.cia`
9. Decrypt that cia with [Asia81's tool](http://pastebin.com/A1s8cmsD).
   1. _in the archive, launch PackHack/Setup.exe  to be able to use the tool (you only need to do this once),_
   2. _then put the game's cia in the PackHack folder and launch HackingToolkit3DS.exe_
   3. _type `CE` then `shuffle.cia` (or whatever you named your cia file)._
10. Keep only the `ExtractedRomFS` folder, in which you'll find a bunch of files with hexadecimal names.

#### From extdata
1. Dump the game's extdata
  * using [JK's Save Manager](https://gbatemp.net/threads/release-jks-savemanager-homebrew-cia-save-manager.413143/)
    1. _Download JKSM's cia and install it (you'll need a CFW and a cia manager)._
    2. _Launch it, select `SD/CIA` > `Pokemon Shuffle` > `Export Extdata` > `new` > name it whatever you want (I use the game's version number)._
    3. _It'll be located in `JKSV/Extdata/Pokemon Shuffle/[whatever you named it]/arc`._
  * using SaveDataFilter (no link because it's an official SDK tool)
    1. _Download SDF's cia and install it (you'll need a CFW and a cia manager)._
    2. _Launch it, press Right to go to the `Ext` tab and search for the `00001410` folder._
    3. _Press Y to export it to your SD card. It'll be located in `SD:/filer/ExtData/[date]/00001410/arc`._
  * using [Mr Cheeze's Extdata dump](https://dl.dropboxusercontent.com/u/183608682/extdata_dump.zip) (outdated)
    1. _Download the archive and extract it into your /3ds folder._
    2. _Launch HBL, select extdata dump > `Dump all extdata to sd card` and let it do its job._
    3. _Your files will be located into `[extdata_dump.3dsx folder]/dumps/00001410/arc`._

2. Keep the `arc` folder, in which you'll find a bunch of files with hexadecimal names. Stick your SD card in your computer or use Nintendo's microSD management app to transfer it.

### Uncompress files
1. Download my fork of SciresM's [Shuffle Unpacker](https://github.com/supercarotte/Pokemon-Shuffle-Unpacker/releases/download/v1.2.1.2/Release.7z).
2. Extract the archive somewhere and launch Pokemon Shuffle Unpacker.exe.
2. Drag&Drop your `arc` or `ExtractedRomFS` folder into the Unpacker's window and let it do its magic.
3. When you see `Complete!` written (don't forget to scroll down) that means the Unpacker is done. Now your `arc` or `ExtractedRomFS` folder has been populated by a lot of folders, each containing a lot of files.

### Find needed files
Latest release of PSSE only needs files from the "Configuration Tables (B6680000)" and "Message_US (F0540012)" folders. 
Some files will be renamed already if you left the "Rename Known Files" option checked. Files that haven't been renamed, you can find their name by opening them in an Hex editor (such as [HxD](https://mh-nexus.de/en/hxd/), it's usually written in the file's first few lines).
![HxD example](https://i.imgur.com/50c5I0T.png)

If a file is not present in Extdata, that means it hasn't been updated since the last "big" update. Skip them if there wasn't any "big" (downloaded via eshop) release since PSSE's last release, otherwise you need to dump and extract the game's .cia to find them.

For example, in the game's 1.4.7 extdata you'll find most resource files except for 3 : `Megastone.bin` and `PokemonLevel.bin` weren't updated since v1.4.0 and `MissionCard.bin` is present but unrenamed (open `Configuration Tables (B6680000)/07` in HxD, you'll see `MissionCard` written in the top lines of the right column).