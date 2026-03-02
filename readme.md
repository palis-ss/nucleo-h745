# Nucleo-H745
I created this project as a template for stm32H7 dual-core programming.

## Notes
### Changes to project's structure
The project's structure is modified from what the CubeMX generates as following:
- Rename ```Makefile``` to ```Makefile_```
- Move stuff in `Makefile_/CM4` to `CM4` and the same goes for `CM7`.
- Move `Makefile_/Makefile` to the project root folder
- Now we can remove the `Makefile_` folder
- For the `Makefile`'s in the `CM4` and `CM7` folders, change the relative paths of the source code and include files accordingly.
- For the `Makefile` in the project root, change the `clean:` as such 

 ``` 
 clean:
    cd CM4 && $(MAKE) clean
	cd CM7 && $(MAKE) clean
 ```
 
 You may have to recheck if you regenerate the project in the CubeMX.

 Actually, you don't have to follow the way I did here.  It should be fine as it is for the generated script, except for the `Make clean` part.

### On the power supply option
You have to select SMPS as the power supply for the Nucleo board.  But by doing so, your clocks are limited to only 400MHz on the M7 core and 200MHz on the M4 core.  The MX framework won't allow higher clock rates for some reason.  It simply just won't compile.

<img src="img/power_options.png" width=750>

Selecting a different clock source here requires a corresponding change to the hardware settings by making changes to some solder bridges.  If you somehow have made a mistake by selecting mismatched power options, it's very likely that your board will freeze, that is, it will get stuck in a deadlock somewhere during power-up. Unfortunately, the ST-Link won't even be able to connect in the state.  In order to fix this problem, you have to pull high the BOOT0 pin, which will allow you to connect to the ST-Link.  Once connected, you simply perform a full chip erase.  You can remove the pull-high on BOOT0 afterwards, then everything goes back to normal.

Refer to the [STM32H7 Nucleo-144 boards User Manaul (UM2408)](ref/um2408-stm32h7-nucleo144-boards-mb1363-stmicroelectronics.pdf), page 25-26 for more details.


## How to program
Use the `STM32CubeProgrammer`

- First, make sure you set the Option Bytes as following

  <img src="img/OB_stm32h7.png" width=750>


- Next, program each core separately.
  - You can choose either one to be the first.  You have the option of Full chip erase on this one.
  - For the next core, make sure you unselect the option "Full chip erase".
  - Later on, you may rebuild just one of the cores.  Of course, you don't want to Full-chip erase in that case.
  - Disconnect the ST-Link after programming each core.  This seems like a bug in the Programmer, so live with it for now.

  <img src="img/fullchip_erase.png" width=470>
