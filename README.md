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

Mainboard and touch-controller repositories will be linked here once they are set up.

## About the build

An iPad monitor build has five parts: a **mainboard**, an **LCD adapter**, a **touch adapter**, a **touch controller** and a **case**. The mainboard is reusable across devices; the LCD adapter, touch adapter and case are device-specific. The touch controller is optional and shared across mainboards. Each device repository contains the files for its own LCD and touch adapter.

> **ℹ️ Whether a panel lights up depends on the source ↔ panel handshake, not on this map.**
> eDP *is* DisplayPort. Whether a source can drive a panel depends on link negotiation — specifically whether the source accepts the panel's **EDID** (including EDID forwarded through a converter chip). The adapters exist because iPads use a non-standard panel connector: they solve the connector problem, not source compatibility.
