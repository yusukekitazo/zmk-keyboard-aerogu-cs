# zmk-keyboard-aerogu-cs

ZMK firmware for aerogu-cs: a column-staggered split keyboard
(17 keys per side, PG1316S switches, PAW3222 trackball on the right)
reusing the aerogu34 assets.

Based on [yusukekitazo/zmk-keyboard-aerogu34](https://github.com/yusukekitazo/zmk-keyboard-aerogu34).
The key matrix, XIAO pin assignment (rows D1/D2/D3/D6,
cols D10/D9/D8/D7 + P0.10, SPI SCK=P0.05 / SDIO=P0.04 / CS=P0.09,
IRQ=D0) and the keymap are identical to aerogu34.
Differences: shield/keyboard name (`aerogu_cs` / `AeroguCS`),
column-stagger physical layout, and the thumb keys' matrix columns
(inner thumb = COL1, outer thumb = COL0, opposite of aerogu34).

Build artifacts: `aerogu_cs_right`, `aerogu_cs_left`, `settings_reset`.
