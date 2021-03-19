# BetaFlight
[![ScreenShot](https://github.com/betaflight/betaflight/raw/master/docs/assets/images/bf_logo.png)](https://github.com/betaflight/betaflight)

For [Unified Targets](https://github.com/betaflight/betaflight/wiki/Unified-Targets) only.

### How to flash:
- [download](https://github.com/mbilozub/fpv_custom_mods/tree/master/mods/dji-warning/betaflight) firmware (STM32F405, STM32F411, STM32F745 or STM32F7X2) or build with patch, flash ([guide](https://oscarliang.com/flash-update-betaflight/), [example](https://take.ms/wD7UuQ))
- select your board from list, connect and apply custom default settings
- apply your custom settings

### How to enable:
- go to OSD tab
- enable checkboxes for Warnings and Craft Name
- enable Unknown1 checkbox in warnings box (https://take.ms/Lxnv8) or ```set osd_warn_dji = ON``` from CLI
 
---

### This will not work if a USB cable is connected. To check if everything is working properly, disconnect the USB and reconnect the battery. - Note! Disabled from version 4.2.8.

###### About version 4.3 - the changes are all the same, but the version has not been tested on real FC.