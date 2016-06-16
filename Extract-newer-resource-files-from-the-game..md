#Update resource files

##Resource folder
PSSE works with a folder named "resources" in its directory:
* If there is no such folder or if files are missing, it creates it and populates it with copies of its built-in files.
* If such folder exists, PSSE will create its databases from the files present instead of using the built-in ones.

The contents of this folder are susceptible to change with each version of PSSE. The _1.3.13_ version contains:
* **MegaStone.bin**: lists every megastone in the game and the pokemon they are destined to.
* **pokemonAbility.bin**: lists every skills and infos about them (such as skill exp needed for each skill level)
* **pokemonData.bin**: lists every pokemon and every info about them (type, talent, BP,...)
* **pokemonLevel.bin**: lists exp needed for each level and BP.
* **stageData.bin**: lists Normal stages.
* **stageDataEvent.bin**: lists Event stages.
* **stageDataExtra.bin**: lists Expert stages.

_tl,dr: PSSE uses files from the game to get stuff like the list of stages and pokemons. Each release is packed with the latest version of these files at the moment of their release but you may want to update them manually, so here's how you do:_

##Update instructions

###Extracting files
Resource files can be obtained from 2 locations:
* **The game's .cxi** contains files from the latest "big" update (downloaded from eshop, updates first or second digit of version number):
* **Extdata** contains files from the latest update (in-game update, changes the last digit of version number) that differ from the latest "big" update (added or changed).

####Game's .cxi
1. Dump the game's cxi using [Braindump](https://github.com/neobrain/braindump/releases).
  1. _download "braindump.7z" an extract it to your SD/3ds folder,_
  2. _launch HBL, select braindump then pokemon shuffle and wait for it to be done._
2. Decrypt that cxi with [Asia81's tool](http://pastebin.com/A1s8cmsD).
  1. _in the archive, launch PackHack/Setup.exe to be able to use the tool,_
  2. _then put the game's cxi in the PackHack folder and launch HackingToolkit3DS.exe_
  3. _type "cxi" then "0004000000141000"
3. Keep the "DecryptedRomFS" folder, in which you'll find a bunch of files with hexadecimal names.

####Extdata
1. Dump the game's extdata
  * using [JK's Save Manager](https://gbatemp.net/threads/release-jks-savemanager-homebrew-cia-save-manager.413143/)
    1. _Download JKSM's cia and install it (you'll need a CFW and a cia manager)._
    2. _Launch it, select "SD/CIA" > "Pokemon Shuffle" > "Export Extdata" > "new" > name it whatever you want._
    3. _Connect your SD card to your computer or use Nintendo's microSD management to copy your extdata, it's located in "JKSV/Extdata/Pokemon Shuffle/<whatever you named it>/arc._    
  * using [Mr Cheeze's Extdata dump](https://dl.dropboxusercontent.com/u/183608682/extdata_dump.zip)
    1. _Download the archive and extract it into your /3ds folder._
    2. _Launch HBL, select extdata dump > "Dump all extdata to sd card" and let it do its job._
    3. _Your files are located into "<extdata_dump.3dsx folder>/dumps/00001410/arc"._
2. Keep the "arc" folder, in which you'll find a bunch of files with hexadecimal names.

###Uncompressing files
1. Download SciresM's [Shuffle Unpacker](https://github.com/supercarotte/Pokemon-Shuffle-Unpacker/releases/download/v1.2.1/Release.7z) and extract the archive somewhere.
2. Launch Pokemon Shuffle Unpacker.exe and uncheck "Rename known files" option or the program will crash.
2. Alt+clic Open button and select your arc folder or DecryptedRomFS folder, then click Go and let it do its magic.
3. Now your folder has been populated by a lot of folders, each containing a lot of files.

###Find needed files
Latest release of PSSE only needs files from the "Configuration Tables (B6680000)" folder. 
This folder contains a bunch of files that haven't been named or given an extension because we disabled the "rename known files" option, but we can find their name by opening them in an Hex editor (such as [HxD](https://mh-nexus.de/en/hxd/), it starts at 0x40). Also, the files are sorted in alphabetical order even though they haven't been renamed.

Here are the files you need to copy and rename into your "resources" folder to update to v1.3.13 of the game:
* 18 : pokemonAbility.bin
* 20 : pokemonData.bin
* 21 : pokemonLevel.bin
* 26 : stageData.bin
* 27 : stageDataEvent.bin
* 28 : stageDataExtra.bin

(Megastone.bin hasn't been updated since v1.3.0 so it's only present in the game's cxi, but this also means you don't need to update it)