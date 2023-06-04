
# INI SETTINGS
The usual

## [PlatformIO Documentation](https://docs.platformio.org/en/latest/)
The usual
```ini
...

build_flags = -DNAME=HELLO

monitor_speed = 115200

lib_deps = BlahBlah

extra_scripts = extra_script.py

...
```
<hr>

# CUSTOMISE
Common ( optional  ) Settings

## custom_name
Change ELF, HEX, BIN filename<br>
Default value: APPLICATION<br>

**_Default value mean Missing value_**

## custom_linker
Change Linker Script<br>
Default value: Project/stm/xxxxx_FLASH.ld

## custom_optimization
Default value: -Os

## custom_STM32CP ( uploader )
Change path to STM32_Programmer_CLI (exe)<br>
Default value: C:/Program Files/STMicroelectronics/STM32Cube/STM32CubeProgrammer/bin/STM32_Programmer_CLI
<br>is selected with **upload_protocol = stlink** ( Default value )

## custom_STM32LC ( uploader )
Change path to ST-LINK_CLI (exe)<br>
Default value: C:/Program Files (x86)/STMicroelectronics/STM32 ST-LINK Utility/ST-LINK Utility/ST-LINK_CLI
<br>is selected with **upload_protocol = stlinkv1**