Welcome to the wummle arkos fork wiki!

Please Note this fork is only for the RG351M/P the RG351V is still being supported by the original author here https://github.com/christianhaitian/arkos

11/08/2024 

Full install image created by Slayer366 with all updates up till 11/08/2024

download links [Media fire](https://www.mediafire.com/file_premium/brbg76vp1whtq15/ArkOS_RG351P_wuMMLe_Slayer366_07052024.img.xz/file) and [Google Drive](https://drive.google.com/file/d/1_wrPQ0eYRkjbkElK8GEUPzr1jNmzbaH_/view?usp=drive_link)

05/11/2023

Thanks again to Slayer366

Update Retroarch to v1.16.0

Update PPSSPP to v1.16.6

Update Fake08 standalone Pico-8 emulator

Update pico8.sh script to address inability to quit Fake08 Pico-8 emulator (gptokeyb -1 should have been gptokeyb -sudokill)

Update flycast libretro cores

Update reicast libretro cores


26/08/2023

Thanks to Slayer366



Add quicknes core for NES and Famicom Disk System

Add fceumm core to Famicom system

Add supafaust core for SNES

Add 32bit gpsp core for GBA

Add A5200 core as additional core for Atari 5200

Add puae2021 core for Amiga

Add Gearsystem and picodrive cores for Sega Master System

Add Gearsystem core for Game Gear

Add gearcoleco core for colecovision \n"

Add fbneo as optional core for NeoGeo CD

Add coolCV core for colecovision

Add race core for SNK - NeoGeo Pocket & NeoGeo Pocket Color

Add Fake08 emulator for PICO-8

Update cap32 core for Amstrad CPC and GX4000

Add Arduboy

Add vic20 as separate system

Add microvision

Add mame2003_plus to arcade, cps1, cps2, and cps3

Update ECWolf to 1.4.1 and add mods support

Rebuild retroarch and retroarch32 v1.15.0 to resolve microstutter issues

Add retroarch video filters

Add retroarch audio filters


Add prg, d71, d81, nib, tap, and vsf support for C64

Add sgd support for Genesis and MD

Add chd support for Amiga CD32

Add .cmd extension support for PC98

Add .mov extension for video player

Add cpc and 7z support for Amstrad CPC

Add 7z support for NeoGeo Pocket and NeoGeo Pocket Color

Add GLideN64 plugin for mupen64plus standalone

Update OpenBOR

Update PPSSPPSDL to v1.15.3-26

Update NesBox Theme

Add tool to remove ._ Mac files

Change mednafen_vb options CPU emulation to fast (VirtualBoy)

Enable Threaded DSP for 3DO by default

Default mgba libretro emulator governor to performance

Force the use of older SDL2 for hypseus due to audio sync issue

Updates for Duckstation (PSX)

Add widescreen mode support for mupen64plus-glide64mk2

Install and link new SDL 2.0.2800.2 (aka SDL 2.0.28.2)


**30/03/2023**

Thanks to Slayer366

Update SDL2 to v2.0.26.2

Update RetroArch to v1.15.0

Add Swanstation core for PSX

Update Mupen64Plus

Fix/Update GZDoom to reflect new SDL2-2.0.26.2

Update filebrowser CLI executable

Update Drastic and ScummVM launch scripts

**03/03/2023**

Thanks to Slayer366

Add GZDoom, update oga_controls quitter, set ecwolf default res to 480x320

Fixed oga_controls in opt/quitter

Update PPSSPP to v1.14.4

update RetroArch to 1.14.0


**02/10/2022**

Updated info files in retroarch to make save states work for the rumble cores and added mgba core to GBC as requested

If after doing the update the save states still dont work in retroarch and retroarch32 go to online updater and select update core info files

**06/06/2022**

Updated SDL libraries to allow games like Celeste and Timespinners to work 


**14/05/2022**

Changed exfat fuse to exfat linux thanks to christian for the info

Updated Retroarch to 1.10.3

**14/02/2022**

Update RetroArch and RetroArch32 to 1.10.0

pcsx_rearmed_peops retroarch core added

More hacks folders added as requested

351Files added to tools

**14/01/2022**

Update RetroArch and RetroArch32 to 1.9.14

Add Megaduck system

Add Retroarch32 GPSP Gameboy advance core as requested

Add Retroarch NP2KAI core for PC98 as requested

Found that on latest retroarch GX4000 runs slow so now launch this system with RetroArch 1.9.6 

**17/11/2021**

Update RetroArch and RetroArch32 to 1.9.13

Updated Emulation Station display settings were missing

Updated PPSSPP to newer commit of 1.12.13 

Cleared cache files in /var to make room for future updates

**21/10/2021**

Updated RetroArch and RetroArch32 to 1.9.11

Updated Emulation Station

Added ThemeMaster to options tools don't update this the update it gets seems to be the OGS version and breaks it

Added Sateliview

Added Astrocade

**09/05/2021**

Missing cue in playstation in es_systems.cfg fixed

EasyRPG fixed thank you Christian Haitian for pointing me in the right direction :)

**09/04/2021**

Video of features and guide to wolfenstien 3d resolution change : https://www.youtube.com/watch?v=4gbIcwdsha0

Updated Retroarch and Rertroarch32 to 1.9.8

Added ecwolf standalone

Added PortMaster to Options/Tool section thank you christian (See https://github.com/christianhaitian/arkos/wiki/PortMaster for more info)

Added Wolfenstein system to Emulationstation

Added genesis_plus_gx_wide 64bit as a selectable core for Sega Genesis and Sega Megadrive systems. (https://www.libretro.com/index.php/genesis-plus-gx-wide-now-available-for-libretroretroarch/)
   * It's also been added for Sega Master System and Sega CD as there's been reports that it works for some games on these systems as well.

Updated PPSSPP to 1.11.3


**08/09/2021**
added Streets of Rage Remake and fixed the missing PSX file types

**for streets of rage**

Look for v5.1 of SoRR (NOT VERSION 5.2 AS IT HAS SLOWDOWN ISSUES ON THIS SETUP), and you can use either the windows or linux/debian version it does not matter which. Once you have the files, you will extract them to /roms/ports/sorr .  You should have a /mod folder, a /palettes folder, and SorR.dat file in this location in order for the game to work.

**07/15/2021**
Latest release uses the update.sh (link here https://drive.google.com/file/d/1xruAtB5-euyzXfAHA77YxTTibGo19w9o/view?usp=sharing ) file running via a filemanager on the RG351M/P to download the latest update and change the update path to this repository. See youtube video https://www.youtube.com/watch?v=Y9wxFIOhn4g

**Changes from ArkOS Final.**

Updated RetroArch to 1.9.6

Added the SNES Superfaust core

Added support for the Amstrad GX4000 console

Added the M3U generator scripts from the V build thanks to Christian see release v1.7 (05/20/2021) on the RG351V changelog 




