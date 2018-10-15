Welcome to the BMSBattery_S_controllers_firmware wiki!

**Tutorial**

See pages 01 ... 05

A tutorial in german language is available also:
[German](https://www.pedelecforum.de/wiki/doku.php?id=elektrotechnik:open_source_firmware_fuer_sxxs_ktxx_-controller)

***
**FAQs**

**Q:** Can I use a KT36/48 ZWS type controller

**A:** As the ZWS type has no phase current sensor, you can't use the simplified FOC with it. You can disable FOC in the setup, but the motor will not run with best efficiency in this case. Much energy will be blown into heat.  It's better to use KT36/48 SVP type.
***
**Q:** Can I use the controller without a display?

**A:** Yes, you have to connect the red to the blue wire of the display connector to switch on the system. If you have no switch in your battery, you can install a little switch to the display connector, the current on the blue wire is quite small, so you don't need a big switch.
***
**Q:** The motor doesn't turn, just makes noise and draws current.

**A:** Make sure, that you have chosen the right hall- and phasewire combination. There are many [possible combinations](https://endless-sphere.com/forums/viewtopic.php?p=711261#p711261), only one works properly. If the motor still doesn't start, try different values for _Motor specific angle_. Try in both directions in steps of 5

***
**Q:** The command window shows errors while compiling and/or flashing.

**A:** 1. Please check, if the SDCC.exe (3.7.0) is located in this path

`C:\SDCC\usr\local\bin`

If not, please adapt the first line of the start_compiling.bat according to your file system.

2. Please check, if the STVP_CmdLine.exe is located in this path

`C:\Program Files (x86)\STMicroelectronics\st_toolset\stvp`

If not, please adapt the first line of the start_compiling.bat according to your file system.
