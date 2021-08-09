Welcome to the wummle arkos fork wiki!

Please Note this fork is only for the RG351M/P the RG351V is still being supported by the original author here https://github.com/christianhaitian/arkos

Known issues
The function PS1 - Show only M3U files doesn't work you need to edit the etc\emulationstation\es_systems.cfg PSX section to remove the files types you dont want listed in the PS1 section

08/09/2021
added Streets of Rage Remake and fixed the missing PSX file types

for streets of rage

Look for v5.1 of SoRR (NOT VERSION 5.2 AS IT HAS SLOWDOWN ISSUES ON THIS SETUP), and you can use either the windows or linux/debian version it does not matter which. Once you have the files, you will extract them to /roms/ports/sorr .  You should have a /mod folder, a /palettes folder, and SorR.dat file in this location in order for the game to work.

07/15/2021
Latest release uses the update.sh (link here https://drive.google.com/file/d/1xruAtB5-euyzXfAHA77YxTTibGo19w9o/view?usp=sharing ) file running via a filemanager on the RG351M/P to download the latest update and change the update path to this repository. See youtube video https://www.youtube.com/watch?v=Y9wxFIOhn4g

Changes from ArkOS Final.

Updated RetroArch to 1.9.6

Added the SNES Superfaust core

Added support for the Amstrad GX4000 console

Added the M3U generator scripts from the V build thanks to Christian see release v1.7 (05/20/2021) on the RG351V changelog 

Known issue.
The PS1 system has ISO, BiN and CUE missing from the es_system.cfg this will be fixed on the next release for now either use the M3U generator or make your own M3U files to get around this


