# Initial (first) flash

For Windows please first install the USB driver: https://github.com/Snirpo/rkdeveloptool/wiki/USB-driver-setup-for-Windows

Because the maskrom button is messed up we need to first get it into maskrom mode from the factory firmware for the initial flash (yes, I know, this sucks :( ).
- First download the android sdk platform tools: https://developer.android.com/studio/releases/platform-tools
- And rkdeveloptool: https://github.com/Snirpo/rkdeveloptool/releases/download/1.0/rkdeveloptool-windows.zip. Please follow the instructions in the README on how to install.
- Execute "adb reboot bootloader" in a terminal, the device is now in "flash mode"
- From the root of the rkdeveloptool folder execute:
```
Linux

sudo ./bin/rkdeveloptool_linux wl 0 <image file>
sudo ./bin/rkdeveloptool_linux rd

macOS

sudo ./bin/rkdeveloptool_macos wl 0 <image file>
sudo ./bin/rkdeveloptool_macos rd

Windows

bin/rkdeveloptool_windows.exe wl 0 <image file>
bin/rkdeveloptool_windows.exe rd
```

# Normal flash
- Put the device into flash mode by pressing the button once.
- You can now flash with the respective flash_*.bat/sh commands for your OS.