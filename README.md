# eDP Monitor DIY

A map repository for building external monitors from salvaged iPad eDP panels.

Each device (or group of compatible devices) has its own repository with the schematic, Gerber, BOM and build photos. Pick your model below.

## Device repositories — start here

| Device | Original touchscreen | Repository |
| :--- | :--- | :--- |
| iPad 2 | Yes | [ipad2-diy-touchscreen-monitor](https://github.com/MakeCycle-lab/ipad2-diy-touchscreen-monitor) |
| iPad 3 / iPad 4 | Yes | [ipad3-ipad4-diy-touchscreen-monitor](https://github.com/MakeCycle-lab/ipad3-ipad4-diy-touchscreen-monitor) |
| iPad Air 1 / iPad 5 | Yes | [ipad-air1-ipad5-diy-touchscreen-monitor](https://github.com/MakeCycle-lab/ipad-air1-ipad5-diy-touchscreen-monitor) |
| iPad Air 2 | Yes | [ipad-air2-diy-touchscreen-monitor](https://github.com/MakeCycle-lab/ipad-air2-diy-touchscreen-monitor) |
| iPad mini 2 / iPad mini 3 | Yes | [ipad-mini2-mini3-diy-touchscreen-monitor](https://github.com/MakeCycle-lab/ipad-mini2-mini3-diy-touchscreen-monitor) |
| iPad mini 4 | Yes | [ipad-mini4-diy-touchscreen-monitor](https://github.com/MakeCycle-lab/ipad-mini4-diy-touchscreen-monitor) |
| iPad 7 / iPad 8 / iPad 9 | Yes | [ipad7-ipad8-ipad9-diy-touchscreen-monitor](https://github.com/MakeCycle-lab/ipad7-ipad8-ipad9-diy-touchscreen-monitor) |
| iPad 6 | Display only | [ipad6-diy-monitor](https://github.com/MakeCycle-lab/ipad6-diy-monitor) |
| iPad mini 5 | Display only | [ipad-mini5-diy-monitor](https://github.com/MakeCycle-lab/ipad-mini5-diy-monitor) |
| iPad Pro 9.7 (A1673) | Display only | [ipad-pro9.7-diy-monitor](https://github.com/MakeCycle-lab/ipad-pro9.7-diy-monitor) |

## Shared boards

| Board | Role | Repository |
| :--- | :--- | :--- |
| Mainboard (DP → eDP) | Drives any eDP panel through device display sub-boards, with touch support | [mainboard-dptoipad-pro](https://github.com/MakeCycle-lab/mainboard-dptoipad-pro) |

Touch-controller repositories will be linked here once they are set up.

## About the build — modular by design

A build is assembled from five interchangeable modules:

| Module | Role | Shared or device-specific |
| :--- | :--- | :--- |
| **Mainboard** | Video input → eDP output; DP, HDMI and USB-C input variants exist | Shared — pairs with any matching sub-boards |
| **Display sub-board** | Adapts a specific panel connector (e.g. an iPad FPC) to the mainboard | Device-specific |
| **Touch sub-board** | Routes the panel's touch lines to the touch controller | Device-specific |
| **Touch controller** | Turns the panel's touch data into standard USB HID input | Optional; shared across mainboards |
| **Case** | Mechanical housing for a specific device | Device-specific |

The mainboard and the device-specific parts are normally interchangeable: any mainboard — whether it takes DP, HDMI or USB-C input — can be paired with the display and touch sub-boards made for a given device, and the same sub-boards can be reused with a different mainboard later. Choose the mainboard that matches your video source, choose the sub-boards that match your panel, and combine them.

Each device repository contains the files for its own display and touch sub-boards. Note that for some future devices the touch controller and the display sub-board may be merged into a single combined board.
