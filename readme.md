# Gauntlet board for SpecNext

The arcade board of [our Gauntlet core](https://github.com/StalePixels/Gauntlet-for-SpecNext) for the ZX Spectrum Next. These versions fit the smaller FPGA of the Next and use its SRAM.

This is a changed copy of **[Arcade-Gauntlet_MiSTer, by d18c7db](https://github.com/MiSTer-devel/Arcade-Gauntlet_MiSTer)**. For the original project, its documentation and its issues, go there.

## What we changed

The branch `specnext` is the original at commit [`2f17ec4`](https://github.com/MiSTer-devel/Arcade-Gauntlet_MiSTer/commit/2f17ec4) with these changes:

- `rtl/gauntlet/main_board.vhd` is `MAIN.vhd` with another 68000, and with the RAM outside.
- `rtl/gauntlet/sound_board.vhd` is `AUDIO.vhd` with the RAM outside, and with its own mixer.
- `rtl/gauntlet/playfield_scroll.vhd` is `PFHS.vhd` with its small memory in LUTs.
- `rtl/gauntlet/gauntlet_board.vhd` is `GAUNTLET.vhd` with our main and sound boards, and with the RAM of both CPUs outside.

[See every changed line](https://github.com/StalePixels/gauntlet-board-for-SpecNext/compare/2f17ec4...specnext). The licences are those of the original.

---

The README of the original project follows.

# Atari Gauntlet FPGA Arcade
by Alex (https://github.com/d18c7db)..

## About
This is an FPGA implementation of Atari's arcade game "Gauntlet" from 1985, based on the SP-284 schematic circuit diagram.  

It successfully runs all three games Gauntlet, Gauntlet II and Vindicators II that run on the original arcade. All sounds are implemeted, Pokey, YM2151 and TMS5220 Voice Synthesis Processor (see my [TMS5220 repository](https://github.com/d18c7db/TMS5220_FPGA) for more details on the VSP).  

[![Gauntlet Tile](doc/images/MAME_G1.png)](doc/images/MAME_G1.png)
[![Gauntlet 2 Title](doc/images/MAME_G2.png)](doc/images/MAME_G2.png)
[![Vindicators II Tile](doc/images/MAME_V2.png)](doc/images/MAME_V2.png)  

The videos below show some of the problems encountered earlier in the development.  

Youtube video of Gauntlet:  
[![Gauntlet running on FPGA](https://img.youtube.com/vi/7A2k7wLUSUU/0.jpg)](https://www.youtube.com/watch?v=7A2k7wLUSUU)

Additional video of FPGA running Gauntlet II ROMs  
[![Gauntlet II running on FPGA](https://img.youtube.com/vi/HNHAjOb2i3s/0.jpg)](https://www.youtube.com/watch?v=HNHAjOb2i3s)

The implementation is functional right now, can coin up and start game, known problems are as follows:

* Game EPROM is implemented as RAM so game settings are lost on power off.

## MiSTer Install
The core <b>must have</b> a [SDRAM expansion](https://github.com/MiSTer-devel/Main_MiSTer/wiki/SDRAM-Board) daughterboard in order to play correctly on a [MiSTer](https://github.com/MiSTer-devel/Main_MiSTer/wiki) FPGA board. This applies to all three games namely Gauntlet, Gauntlet II and Vindicators part II. Without the SDRAM, the core will still run and display some text but will be missing the sprites and background textures (graphics).  

This repository follows the standard folder structure for distributing MiSTer files.  

ROMs are not included so in order to use this arcade, you need to provide the correct game ROM.  

*WARNING:* In order to play Vindicators part 2, you must run the python script "descramble_2J.py 136059-1184.2j 136059-1184.des.2j" then copy the binary output file 136059-1184.des.2j into the zip file with the original ROMs.  

To simplify the process .mra files are provided in the releases folder, that specify the required ROMs with checksums. The .zip filename refers to the corresponding ROM file of the MAME project.

Please refer to https://github.com/MiSTer-devel/Main_MiSTer/wiki/Arcade-Roms for information on how to setup and use the environment.

Quickreference for folders and file placement:

/_Arcade/<game name>.mra  
/_Arcade/cores/<game name>.rbf  
/_Arcade/mame/<mame rom>.zip  

Gauntlet currently supports up to 4 joysticks for 4 players. MAME keys layout is available for (up, down, left, right, fire, start/magic, coin) as follows: player 1 (up, down left, right, left ctrl, left alt, 5), player 2 (R, F, D, G, A, S, 6), player 3 (I, K, J, L, right ctrl, right shift) and player 4 on numeric pad (num 8, num 2, num 4, num 6, num 0, num .)  

The tank controls used in Vindicators are mapped to one joystick. For Vindicators keyboard is supported, 5,6 are coin, 1,2 start game, QWERASDF and YUIOHJKL controls for player 1 and 2 respectively. Joysticks are connected but may need remapping.  

### Pipistrello
see original project: https://github.com/d18c7db/Gauntlet_FPGA

