# VIA / Vial firmware update
## Necessary instructions

This page provides the Vial firmware for some YDKB keyboards. After updating the firmware, you can use the functions of Vial and modify the keys.

At the same time, this firmware also supports VIA, please refer to the instructions below to import the JSON file into VIA, then VIA can recognize and connect the keyboard.

In order to easily distinguish the firmware version, when the USB is plugged in, the name of the USB device, the firmware that supports VIA / Vial is followed by (VIAL_Dxxx), xxx is the firmware date; and the YDKB is (USB_Dxxx).

For the firmware functions of Vial, please refer to the relevant documents of Vial and qmk. Some detailed functions are different from the firmware of ydkb.io.
. Vial supports many functions, and I am not familiar with all of them. For specific usage, please refer to the relevant help of Vial.

If you encounter a bug, you can contact me in the YDKB QQ group ② "767441859", and I will try to solve it.

If you need source code, you can visit: https://github.com/yangdigi/vial-qmk-v5/tree/ava/keyboards/ydkb/

## A Quick Note for 2025

The Vial firmware provided on this page will gradually begin to support connecting to and configuring keys using https://ydkb.io/ava.

AVA, short for the codename Avalon, is a new online driver for setting up YDKB keyboards. It's based on qmk-vial and also incorporates some of the distinctive features from the previous ydkb.io firmware.


## Currently supported keyboards


### 1 Download the VIA / Vial supported firmware and flash it to the keyboard

If your keyboard already supports VIA / Vial firmware (judging from the name of the USB device), if the version is consistent with the table below, you don’t need to update it repeatedly.

The firmware update method in the table below is consistent with ydkb.io. Most use [Mass Storage Device Bootloader](en/bootloader/msd-bootloader.md).

> [!ydda] Note
> - Updating the firmware may cause the previous button configuration to be reset to default. It is recommended to save and back up the button settings to the local before updating the firmware.
> - If it is `Vial`, use <u>File -> Save current layout</u> to save the current key layout locally. After updating, you can use <u>File -> Load saved layout</u> to import the previously saved layout. Note: The web version of vial.rocks does not support saving and importing.
> - If it is `VIA`, use <u>Save Current Layout</u> in <u>SAVE+LOAD</u> to save the current key layout to the local. After updating, you can use the <u>Load saved layout</u> here to import again.

<br>


| Eevee series??25% | VIA / Vial Firmware | VIA V2 JSON | Supplementary Notes |
| ------------ | ------------------------------------------------------------------------- | -------------------------------------------------------------- | ---- |
| Eevee \#EE60 | [2025-10-03_DPA3](other-firmware/vial/ydkb_eevee_ee60_vial.zip ':ignore') | [JSON](other-firmware/vial/ydkb_eevee_ee60_via.json ':ignore') |      |
| Eevee \#HFKB | [2025-10-03_DPA3](other-firmware/vial/ydkb_eevee_hfkb_vial.zip ':ignore') | [JSON](other-firmware/vial/ydkb_eevee_hfkb_via.json ':ignore') |      |
| Eevee \#HFKB_JP | [2025-10-03_DPA3](other-firmware/vial/ydkb_eevee_hfkb_jp_vial.zip ':ignore') | [JSON](other-firmware/vial/ydkb_eevee_hfkb_jp_via.json ':ignore') |      |
| Eevee \#EE660C | [2025-10-03_DPA3](other-firmware/vial/ydkb_eevee_ee660c_vial.zip ':ignore') | [JSON](other-firmware/vial/ydkb_eevee_ee660c_via.json ':ignore') |      |
| Eevee \#H60EC | [2025-10-03_DPA3](other-firmware/vial/ydkb_eevee_h60ec_vial.zip ':ignore') | [JSON](other-firmware/vial/ydkb_eevee_h60ec_via.json ':ignore') |      |
| Eevee \#40A  | [2025-10-03_DPA3](other-firmware/vial/ydkb_eevee_40a_vial.zip ':ignore')  | [JSON](other-firmware/vial/ydkb_eevee_40a_via.json ':ignore')  |      |
| Eevee \#40B  | [2025-10-03_DPA3](other-firmware/vial/ydkb_eevee_40b_vial.zip ':ignore')  | [JSON](other-firmware/vial/ydkb_eevee_40b_via.json ':ignore')  |      |
| Eevee \#EEPad_23U  | [2025-10-03_DPA3](other-firmware/vial/ydkb_eevee_eepad_23u_vial.zip ':ignore')  | [JSON](other-firmware/vial/ydkb_eevee_eepad_23u_via.json ':ignore')  |      |
| Eevee \#EE80U R1  | [2025-10-03_DPA3](other-firmware/vial/ydkb_ee80u_r1_vial.zip ':ignore')  | [JSON](other-firmware/vial/ydkb_ee80u_r1_via.json ':ignore')  |      |

| Keyboard??25% | VIA / Vial Firmware | VIA V2 JSON | Supplementary Notes |
| ------------------ | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------- |
| BLE660C/BLE980C    | [2025-10-03_DPA3](other-firmware/vial/ydkb_ble660c_980c_vial.zip ':ignore')   | [JSON](other-firmware/vial/ydkb_ble660c_980c_via.json ':ignore') | in LAYOUTS to choose 660c or 980c |
| HHKB BLE           | [2025-10-03_DPA3](other-firmware/vial/ydkb_hhkb_ble_vial.zip ':ignore')       | [JSON](other-firmware/vial/ydkb_hhkb_ble_via.json ':ignore') | Select US / JP in LAYOUTS |
| Chicory            | [2025-10-03_DPA3](other-firmware/vial/ydkb_chicory_vial.zip ':ignore')        | [JSON](other-firmware/vial/ydkb_chicory_via.json ':ignore')        |                     |
| Duang60 v1         | [2025-10-03_DPA3](other-firmware/vial/ydkb_duang60v1_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_duang60v1_via.json ':ignore')      |                     |
| Duang60 v2         | [2026-02-29_DQ26](other-firmware/vial/ydkb_duang60v2_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_duang60v2_via.json ':ignore')      |                     |
| Just68 v2          | [2025-10-03_DPA3](other-firmware/vial/ydkb_just68v2_vial.zip ':ignore')       | [JSON](other-firmware/vial/ydkb_just68v2_via.json ':ignore')       |                     |
| Louise             | [2025-10-03_DPA3](other-firmware/vial/ydkb_louise_vial.zip ':ignore')        | [JSON](other-firmware/vial/ydkb_louise_via.json ':ignore')         |                     |
| Minira v2          | [2025-10-03_DPA3](other-firmware/vial/ydkb_minira_v2_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_minira_v2_via.json ':ignore')      |                     |
| Pearly v1          | [2025-10-03_DPA3](other-firmware/vial/ydkb_pearly_v1_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_pearly_v1_via.json ':ignore')      |                     |
| Pearly v2          | [2025-10-03_DPA3](other-firmware/vial/ydkb_pearly_v2_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_pearly_v2_via.json ':ignore')      |                     |
| Xikii i6x          | [2024-06-22_DO6M](other-firmware/vial/ydkb_xikii_i6x_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_xikii_i6x_via.json ':ignore')      |                     |
| Xikii i8x          | [2024-06-22_DO6M](other-firmware/vial/ydkb_xikii_i8x_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_xikii_i8x_via.json ':ignore')      |                     |
| Xikii i104         | [2024-06-22_DO6M](other-firmware/vial/ydkb_xikii_i104_vial.zip ':ignore')     | [JSON](other-firmware/vial/ydkb_xikii_i104_via.json ':ignore')     |                     |
| Xikii Sasuke No.01 | [2022-12-22_DMCM](other-firmware/vial/ydkb_xikii_sasuke01_vial.zip ':ignore') | [JSON](other-firmware/vial/ydkb_xikii_sasuke01_via.json ':ignore') |                     |
| YDPM40BLE          | [2025-10-03_DPA3](other-firmware/vial/ydkb_ydpm40ble_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_ydpm40ble_via.json ':ignore')      |                     |
| Y80-11900          | [2026-06-16_DQ6G](other-firmware/vial/ydkb_y80_11900_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_y80_11900_via.json ':ignore')      |                     |

| KBDFans Keyboard??25% | VIA / Vial Firmware | VIA V2 JSON | Supplementary Notes |
| -------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ---- |
| Aepex                | [2026-05-09_DQ59](other-firmware/vial/ydkb_kbdfans_aepex_vial.zip ':ignore')         | [JSON](other-firmware/vial/ydkb_kbdfans_aepex_via.json ':ignore')         |      |
| Aepex EC             | [2026-05-09_DQ59](other-firmware/vial/ydkb_kbdfans_aepex_ec_vial.zip ':ignore')         | [JSON](other-firmware/vial/ydkb_kbdfans_aepex_ec_via.json ':ignore')         |      |
| Agar                 | [2025-11-19_DPBJ](other-firmware/vial/ydkb_kbdfans_agar_vial.zip ':ignore')            | [JSON](other-firmware/vial/ydkb_kbdfans_agar_via.json ':ignore')            |      |
| Agar EC              | [2026-10-12_DQAB](other-firmware/vial/ydkb_kbdfans_agar_ec_vial.zip ':ignore')         | [JSON](other-firmware/vial/ydkb_kbdfans_agar_ec_via.json ':ignore')         |      |
| Agar Micro           | [2026-05-09_DQ59](other-firmware/vial/ydkb_kbdfans_agar_micro_vial.zip ':ignore')         | [JSON](other-firmware/vial/ydkb_kbdfans_agar_micro_via.json ':ignore')         |      |
| Agar Micro EC        | [2026-10-11_DQAB](other-firmware/vial/ydkb_kbdfans_agar_micro_ec_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_kbdfans_agar_micro_ec_via.json ':ignore')      |      |
| Agar Mini            | [2025-11-19_DPBJ](other-firmware/vial/ydkb_kbdfans_agar_mini_vial.zip ':ignore')         | [JSON](other-firmware/vial/ydkb_kbdfans_agar_mini_via.json ':ignore')         |      |
| Agar Mini EC         | [2025-09-28_DP9S](other-firmware/vial/ydkb_kbdfans_agar_mini_ec_vial.zip ':ignore')         | [JSON](other-firmware/vial/ydkb_kbdfans_agar_mini_ec_via.json ':ignore')         |      |
| Boomerang            | [2025-11-19_DPBJ](other-firmware/vial/ydkb_kbdfans_boomerang_vial.zip ':ignore')       | [JSON](other-firmware/vial/ydkb_kbdfans_boomerang_via.json ':ignore')       |      |
| Boop65               | [2024-11-25_DOBP](other-firmware/vial/ydkb_kbdfans_boop65_vial.zip ':ignore')          | [JSON](other-firmware/vial/ydkb_kbdfans_boop65_via.json ':ignore')          |      |
| Cat60                | [2026-11-12_DQBC](other-firmware/vial/ydkb_kbdfans_cat60_vial.zip ':ignore')           | [JSON](other-firmware/vial/ydkb_kbdfans_cat60_via.json ':ignore')           |      |
| Chamber              | [2026-09-16_DQ9G](other-firmware/vial/ydkb_kbdfans_chamber_vial.zip ':ignore')         | [JSON](other-firmware/vial/ydkb_kbdfans_chamber_via.json ':ignore')         |      |
| CHIEN CHAUD          | [2026-11-25_DQBP](other-firmware/vial/ydkb_kbdfans_chienchaud_vial.zip ':ignore')         | [JSON](other-firmware/vial/ydkb_kbdfans_chienchaud_via.json ':ignore')         |      |
| Dusk67               | [2024-11-25_DOBP](other-firmware/vial/ydkb_kbdfans_dusk67_vial.zip ':ignore')          | [JSON](other-firmware/vial/ydkb_kbdfans_dusk67_via.json ':ignore')          |      |
| Eden v2              | [2026-08-23_DQ8N](other-firmware/vial/ydkb_kbdfans_eden_v2_vial.zip ':ignore')         | [JSON](other-firmware/vial/ydkb_kbdfans_eden_v2_via.json ':ignore')         |      |
| KBD8x Mk3            | [2024-11-25_DOBP](other-firmware/vial/ydkb_kbdfans_kbd8xmk3_vial.zip ':ignore')        | [JSON](other-firmware/vial/ydkb_kbdfans_kbd8xmk3_via.json ':ignore')        |      |
| KBD8x Mk3 OG         | [2024-11-25_DOBP](other-firmware/vial/ydkb_kbdfans_kbd8xmk3_og_vial.zip ':ignore')     | [JSON](other-firmware/vial/ydkb_kbdfans_kbd8xmk3_og_via.json ':ignore')     |      |
| Kunlun               | [2023-07-15_DN7F](other-firmware/vial/ydkb_kunlun_vial.zip ':ignore')                  | [JSON](other-firmware/vial/ydkb_kunlun_via.json ':ignore')                  |      |
| Margo OG             | [2024-11-25_DOBP](other-firmware/vial/ydkb_kbdfans_margo_og_vial.zip ':ignore')                | [JSON](other-firmware/vial/ydkb_kbdfans_margo_og_via.json ':ignore')                |      |
| Mountain             | [2023-07-15_DN7F](other-firmware/vial/ydkb_mountain_vial.zip ':ignore')                | [JSON](other-firmware/vial/ydkb_mountain_via.json ':ignore')                |      |
| Onibi                | [2026-02-24_DQ2O](other-firmware/vial/ydkb_kbdfans_onibi_vial.zip ':ignore')           | [JSON](other-firmware/vial/ydkb_kbdfans_onibi_via.json ':ignore')            |      |
| PAVLOV               | [2024-06-23_DO6N](other-firmware/vial/ydkb_jolteon_pavlov_vial.zip ':ignore')          | [JSON](other-firmware/vial/ydkb_jolteon_pavlov_via.json ':ignore')          |      |
| Redux60RGB ANSI      | [2026-12-12_DQCC](other-firmware/vial/ydkb_kbdfans_redux60rgb_ansi_vial.zip ':ignore') | [JSON](other-firmware/vial/ydkb_kbdfans_redux60rgb_ansi_via.json ':ignore') |      |
| Taco(75%)            | [2024-11-25_DOBP](other-firmware/vial/ydkb_kbdfans_taco75_vial.zip ':ignore')          | [JSON](other-firmware/vial/ydkb_kbdfans_taco75_via.json ':ignore')          |      |
| Taco Pad             | [2024-11-25_DOBP](other-firmware/vial/ydkb_kbdfans_tacopad_vial.zip ':ignore')         | [JSON](other-firmware/vial/ydkb_kbdfans_tacopad_via.json ':ignore')         |      |
| Tofu-fa              | [2024-11-25_DOBP](other-firmware/vial/ydkb_kbdfans_tofufa_vial.zip ':ignore')          | [JSON](other-firmware/vial/ydkb_kbdfans_tofufa_via.json ':ignore')          |      |
| Tofu Pad             | [2026-09-16_DQ9G](other-firmware/vial/ydkb_kbdfans_tofu_pad_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_kbdfans_tofu_pad_via.json ':ignore')      |      |
| Tofu60 3.0           | [2025-11-19_DPBJ](other-firmware/vial/ydkb_kbdfans_tofu60_3_0_vial.zip ':ignore')          | [JSON](other-firmware/vial/ydkb_kbdfans_tofu60_3_0_via.json ':ignore')          |      |
| Tofu60 3.0 EC        | [2026-10-04_DQA4](other-firmware/vial/ydkb_kbdfans_tofu60_v3_ec_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_kbdfans_tofu60_v3_ec_via.json ':ignore')      |      |
| Tofu65 3.0           | [2025-11-19_DPBJ](other-firmware/vial/ydkb_kbdfans_tofu65_3_0_vial.zip ':ignore')          | [JSON](other-firmware/vial/ydkb_kbdfans_tofu65_3_0_via.json ':ignore')          |      |
| Tofu65 3.0 EC        | [2026-10-11_DQAB](other-firmware/vial/ydkb_kbdfans_tofu65_v3_ec_vial.zip ':ignore')      | [JSON](other-firmware/vial/ydkb_kbdfans_tofu65_v3_ec_via.json ':ignore')      |      |
| Tofu TKL 3.0         | [2026-11-28_DQBS](other-firmware/vial/ydkb_kbdfans_tofu_tkl_3_0_vial.zip ':ignore')    | [JSON](other-firmware/vial/ydkb_kbdfans_tofu_tkl_3_0_via.json ':ignore')    |      |
| Tofu TKL x Lucy      | [2026-12-08_DQC8](other-firmware/vial/ydkb_kbdfans_tofu_tkl_lucy_vial.zip ':ignore')    | [JSON](other-firmware/vial/ydkb_kbdfans_tofu_tkl_lucy_via.json ':ignore')    |      |
| Tofull               | [2026-10-18_DQAI](other-firmware/vial/ydkb_kbdfans_tofull_vial.zip ':ignore')    | [JSON](other-firmware/vial/ydkb_kbdfans_tofull_via.json ':ignore')    |      |
| Uni88                | [2024-07-27_DO7R](other-firmware/vial/ydkb_kbdfans_uni88_vial.zip ':ignore')           | [JSON](other-firmware/vial/ydkb_kbdfans_uni88_via.json ':ignore')           |      |
| YD67BLE (KBD67 lite) | [2024-06-22_DO6M](other-firmware/vial/ydkb_yd67ble_vial.zip ':ignore')                 | [JSON](other-firmware/vial/ydkb_yd67ble_via.json ':ignore')                 |      |


The following keyboard uses VIA V3 JSON. Also, please use the version provided at https://github.com/yangdigi/vial-gui/releases/ for Vial.

| KBDFans Keyboard??25% | VIA / Vial Firmware | VIA V3 JSON | Supplementary Notes |
| -------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ---- |
| Athena1800      | [2026-09-24_DQ9O](other-firmware/vial/kbdfans_athena1800_vial.zip ':ignore')     | [JSON](other-firmware/vial/kbdfans_athena1800_via_v3.json ':ignore')     |      |
| Athena1800 RGB  | [2026-10-14_DQAE](other-firmware/vial/kbdfans_athena1800_rgb_vial.zip ':ignore') | [JSON](other-firmware/vial/kbdfans_athena1800_rgb_via_v3.json ':ignore') |      |
| Athena75        | [2026-09-24_DQ9O](other-firmware/vial/kbdfans_athena75_vial.zip ':ignore')       | [JSON](other-firmware/vial/kbdfans_athena75_via_v3.json ':ignore')       |      |
| Athena75 RGB    | [2026-09-24_DQ9O](other-firmware/vial/kbdfans_athena75_rgb_vial.zip ':ignore')   | [JSON](other-firmware/vial/kbdfans_athena75_rgb_via_v3.json ':ignore')   |      |

> [!ydda] Note for Linux users
> - Due to some permission issues, you cannot directly connect to the keyboard when using the online version through a browser.
> - I personally recommend that Linux users download the local version of VIA or Vial and run it.


### 2 Connect Vial

Vial does not require a separate json file, it can be used by connecting to its software.

Vial's local software download can be found at: https://get.vial.today/download/ , and its use can be found in other content of this document.

You can also use the online version https://vial.rocks/ .

Keyboards like Athena that use the RP2040 controller cannot be compatible with the online version of Vial for AVA / VIA / Vial in a single firmware. To use it, you need to download the desktop version from https://github.com/yangdigi/vial-gui/releases/. This version merely adds support for VIA PROTOCOL 12.

### 3 Connect VIA

For local software downloads of VIA, see: https://github.com/the-via/releases/releases

Its use can be found on the official website: https://www.caniusevia.com/

If you use a version higher than VIA 2.0.4, or the online version [https://usevia.app/](https://usevia.app/), please open `Show Design Tab` in `SETTINGS` first, and then It may be necessary to set `Render Mode` to `3D`.

![|700](assets/via-ydkb-21.jpg)

Then in `DESIGN`, based on the display on the page, select `Use V2 definitions (deprecated)` to ensure it supports V2 JSON files. If the downloaded JSON file name contains the word "v3", then this option does not need to be selected. 

Then use `Load` to load the json file to be recognized and loaded normally.

![|700](assets/via-ydkb-22.jpg)

Finally, connect the keyboard. If there is a problem with the display when the `Render Mode` is `2D`, switch to `3D`. Click the icon in the picture below and select keyboard connection.

![|700](assets/via-ydkb-23.jpg)


## Additional instructions

### 1 Bluetooth function button
Several function setting buttons of Bluetooth, when setting in Vial / VIA, use several buttons in User / CUSTOM to control.

In addition to setting the buttons yourself, the following four main Bluetooth functions have corresponding <kbd>LShift+RShift+xx</kbd> shortcut keys.

![|700](assets/vial-ydkb-ble51.jpg)
![|700](assets/via-ydkb-ble51.jpg)

| Key | Function | The default shortcut comand keys |
| -------------- | --------------- | -------------------------- |
| BT/USB | Switch USB or Bluetooth connection | <kbd>LShift+RShift+U</kbd> |
| BLERST/RESET | is used to reset the Bluetooth | <kbd>LShift+RShift+B</kbd> |
| BAT% | Text output remaining battery | <kbd>LShift+RShift+V</kbd> |
| LkMode | enters the Lock Mode. | <kbd>LShift+RShift+L</kbd> |

At present, the Bluetooth function of the firmware on this page has the following differences from the firmware of ydkb.io (there may be changes in the future).

1. Because there is no LEDMAP function, the upper and lower case indicators do not work in Bluetooth mode. But it can still indicate Bluetooth connection status, low battery, etc.
2. It is not supported to use YDKB Tool to modify the Bluetooth name. But you can use the YDKB firmware to modify it first, and then refresh the Vial firmware.
3. Does not support switching between Bluetooth devices, but supports switching between Bluetooth and USB.

If you encounter problems such as connection when using Bluetooth, you can still solve it according to [BLE Series Troubleshooting Guide](en/ble-series/troubleshooting.md).

### 2 RGB control
The control of RGB is different from that of qmk. Please refer to [rgblight](en/features/rgblight.md) for the instructions of RGB control in some firmwares on this page.

When setting in Vial / VIA, use a few buttons in User / CUSTOM to control.

> [!ydda] If there is no button as shown below in User / CUSTOM
> - Some keyboards do not have RGB control keys in User / CUSTOM, but use VIA / Vial's own key controls.

Among them, the keys to control Mode (mode) / HUE (hue) / SAT (saturation) / LUM (brightness) do not need to be set for both addition and subtraction. You can press and hold <kbd>Shift</kbd> + the corresponding RGB control key to perform the reverse operation. For example, the function of <kbd>Shift</kbd>+<kbd>HUE++</kbd> is <kbd>HUE-</kbd>.

![|700](assets/vial-ydkb-rgb.jpg)
![|700](assets/via-ydkb-rgb.jpg)

If RGB is supported but there is no above button in User / CUSTOM, you can use the corresponding button of Vial to control it, as shown below.

![|700](assets/vial-ydkb-rgb2.png)

### 3 monochrome backlight
Use the VIA / Vial's backlit control buttons. However, due to the large size of the compiled firmware, many keyboards do not support the breathing mode of the backlight, but only support brightness adjustment.

### 4 Macro Macro
It is currently not supported to directly set macros such as {KC_XXX} in VIA. If you want to use complex consecutive keystroke macros, use the Vial setting. After setting, you can also choose to use it in VIA, but some garbled characters are displayed in VIA.



## Attachment: three-digit date display method
| Year | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | ... |
| --- ||||||||||||||
| Display | J | K | L | M | N | O | P | Q | R | S | T | U | ... |

| Month | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- |||||||||||||
| Display | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C |

| Day | 1...9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| ---- |||||||||||||
| Display | 1...9 | A  | B  | C  | D  | E  |  F | G  | H  | I  | J  | K |
| Day |  21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 | 31 ||
| Display |  L | M | N | O | P | Q | R | S | T | U | V ||