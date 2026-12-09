# qmk_lily58
qmk config for my lily58

# flashing

One-time setup (Arch):
```
sudo pacman -S qmk
qmk setup
ln -s ~/workspace/keyboard_firmware ~/qmk_firmware/keyboards/lily58/keymaps/rlipperts
```

Flash (repeat for each half, with the USB cable plugged into that half):
```
qmk flash -kb lily58/rev1 -km rlipperts
```
Press the reset button when it prints "Waiting for bootloader". Without `-km` it flashes QMK's `default` keymap instead of this one.

# TODO

- LOWER: make the Left Ctrl position (currently `` ` ``) and the Right Shift position (currently `|`) transparent, so Ctrl and Shift work while LOWER is held. Left Shift already works there. `` ` `` and `|` need a new spot first.
