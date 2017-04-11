# Update resource files

## "resources" folder
PSSE works with a bunch of resource files, which need to be updated with every update of the game.
My releases always contain the latest resource files at the time I publish them, but the games gets updates more often than PSSE so you may want to update them manually.
To do so, just create a folder named **resources** in the same directory as PSSE.exe and put the resource files in it, PSSE will use them instead of its built-in ones.

The contents of this folder are susceptible to change with each version of PSSE. The latest (_1.4.7_) version contains:
* **MegaStone.bin**: lists every megastone in the game and the pokemon they are destined to.
* **MissionCard.bin** : contains a list of available cards and missions for each card.
* **pokemonAbility.bin**: lists every skills and infos about them (such as skill exp needed for each skill level)
* **pokemonData.bin**: lists every pokemon and every info about them (type, talent, BP,...)
* **pokemonLevel.bin**: lists exp needed for each level and BP.
* **stageData.bin**: lists Normal stages.
* **stageDataEvent.bin**: lists current Event stages.
* **stageDataExtra.bin**: lists Expert stages.
* **Pokedex_US.bin**: contains a lot of strings from the game, mostly here to give the description of each skill.

> Make sure the files you put in your _resources_ folder are correctly named, or PSSE won't recognize them.

_tl,dr: PSSE uses files from the game to get stuff like the list of stages and pokemons. Each release is packed with the latest version of these files at the moment of their release but you may want to update them manually, so here's how you do:_

## Update instructions

### Extract files
Resource files can be obtained from 2 locations:
* **The game's .cxi** contains files from the last "big" update (downloaded from eshop, updates first or second digit of version number):
* **Extdata** contains files from the latest update (in-game update, changes the last digit of version number) _that differ from the latest "big" update_ (added or changed).

#### From game's .cxi
1. Dump the game's cxi using [Braindump](https://github.com/neobrain/braindump/releases).
  1. _download "braindump.7z" an extract it to your SD/3ds folder,_
  2. _launch HBL, select braindump then pokemon shuffle and wait for it to be done._
2. Stick your SD card in your computer or use Nintendo's microSD management app to transfert the .cxi file on your computer.
3. Decrypt that cxi with [Asia81's tool](http://pastebin.com/A1s8cmsD).
  1. _in the archive, launch PackHack/Setup.exe to be able to use the tool,_
  2. _then put the game's cxi in the PackHack folder and launch HackingToolkit3DS.exe_
  3. _type "cxi" then "0004000000141000"._
3. Keep the "ExtractedRomFS" folder, in which you'll find a bunch of files with hexadecimal names.

#### From extdata
1. Dump the game's extdata
  * using [JK's Save Manager](https://gbatemp.net/threads/release-jks-savemanager-homebrew-cia-save-manager.413143/)
    1. _Download JKSM's cia and install it (you'll need a CFW and a cia manager)._
    2. _Launch it, select "SD/CIA" > "Pokemon Shuffle" > "Export Extdata" > "new" > name it whatever you want (I use the game's version number)._
    3. _It'll be located in "JKSV/Extdata/Pokemon Shuffle/[whatever you named it]/arc._
  * using SaveDataFilter (no link because it's an official SDK tool)
    1. _Download SDF's cia and install it (you'll need a CFW and a cia manager)._
    2. _Launch it, press Right to go to "Ext" tab and search for the "00001410" folder._
    3. _Press Y to export it to your SD card. It'll be located in SD:/filer/ExtData/[date]/00001410/arc._
  * using [Mr Cheeze's Extdata dump](https://dl.dropboxusercontent.com/u/183608682/extdata_dump.zip)
    1. _Download the archive and extract it into your /3ds folder._
    2. _Launch HBL, select extdata dump > "Dump all extdata to sd card" and let it do its job._
    3. _Your files will be located into "[extdata_dump.3dsx folder]/dumps/00001410/arc"._

2. Keep the "arc" folder, in which you'll find a bunch of files with hexadecimal names. Stick your SD card in your computer or use Nintendo's microSD management app to transfer it.

### Uncompress files
1. Download my fork of SciresM's [Shuffle Unpacker](https://github.com/supercarotte/Pokemon-Shuffle-Unpacker/releases/download/v1.2.1.2/Release.7z).
2. Extract the archive somewhere and launch Pokemon Shuffle Unpacker.exe.
2. Alt+clic Open button and select your arc folder or DecryptedRomFS folder (or drag&drop it), then click Go and let it do its magic.
3. Now your folder has been populated by a lot of folders, each containing a lot of files.

### Find needed files
Latest release of PSSE only needs files from the "Configuration Tables (B6680000)" and "Message_US (F0540012)" folders. 
Some files will be renamed already if you left the "Rename Known Files" option checked. Files that haven't been renamed, you can find their name by opening them in an Hex editor (such as [HxD](https://mh-nexus.de/en/hxd/), it's usually written in the file's first few lines).

If a file is not present in Extdata, that means it hasn't been updated since the last "big" update. Skip them if there wasn't any "big" (downloaded via eshop) release since PSSE's last release, otherwise you need to dump and extract the game's .cxi to find them.

For example, in the game's 1.4.7 extdata you'll find most resource files except for 3. Two aren't present because they weren't updated since v1.4.0 (Megastone.bin and PokemonLevel.bin), and one is present but unrenamed (Configuration Tables (B6680000)/07, which is MissionCard.bin if you open it in an Hex editor).