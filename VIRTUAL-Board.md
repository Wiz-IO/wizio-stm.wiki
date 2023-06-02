# VIRTUAL Board
ST have too many microcontrolers, so use **STM32VIRTUAL** board and add the following settings to the Project INI<br>
The values can be found in the **makefile** and the linker script

```ini
; VIRTUAL BOARD CONFIG
custom_section      = STM32F1
custom_subsection   = STM32F100xB
custom_mcu          = STM32F100RBTx
custom_cortex       = -mcpu=cortex-m3, -mthumb

custom_ram_size     = 8192
custom_rom_size     = 131072
```

## custom_section      = STM32F1
used to include the HAL drivers<br>
custom_subsection + xx_HAL_Driver = [STM32F1xx_HAL_Driver](https://github.com/Wiz-IO/framework-wizio-stm/tree/main/Drivers)

## custom_subsection   = STM32F100xB
used to enable HAL Driver = **-D STM32F100xB**

## custom_mcu          = STM32F100RBTx
used to select tlinker script<br>

## custom_cortex       = -mcpu=cortex-m3, -mthumb