# USB driver setup (you only have to do this once)
## Windows:
- For setting up the generic usb driver we need Zadig, download here: https://zadig.akeo.ie/
- Start Zadig.
- Put the RockPi in maskrom mode, see below.
- In Zadig do: Options --> list all devices.
- Select "Unknown device xxx" and validate the USB id is 2207 330E
- Leave everything default (WinUSB driver) and click "Install driver"
- Wait a while until the generic USB driver is installed and you're done.

# Maskrom mode
- Plug the device via USB.
- Press and hold the maskrom button (right button), then short press reset button (left button).
- Release both buttons
- Now the RockPi is in maskrom mode

# Flashing
## Windows:
- Download and install the Microsoft Visual C++ Redistributable: https://www.microsoft.com/en-us/download/details.aspx?id=48145
- Download the flash tool: https://github.com/Snirpo/rkdeveloptool/releases/download/1.0/rkdeveloptool-windows.zip and unzip somewhere.
- Run ``flash.bat <image file>``


