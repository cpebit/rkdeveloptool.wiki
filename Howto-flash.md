# Initial setup (you only have to do this once)
## Windows:
- For setting up the generic usb driver we need Zadig, download here: https://zadig.akeo.ie/
- Start Zadig.
- Put the RockPi in maskrom mode, see below.
- In Zadig do: Options --> list all devices.
- Select: Unknown device and validate the USB id is 2207 330E
- Leave everything default (WinUSB driver) and click "Install driver"
- Wait a while until the generic USB driver is installed and you're done.

# Maskrom mode
- Plug the device via USB.
- Press and hold the maskrom button (right button), then short press reset button (left button).
- Release maskrom key (important!)
- Now the RockPi is in maskrom mode


