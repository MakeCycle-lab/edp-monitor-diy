# eDP Monitor DIY

## Device repositories — start here

Each device (or group of compatible devices) has its own repository with the schematic, PCB, Gerber, BOM, controller files and build photos. Pick your model:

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

Shared boards (mainboard, touch controller) will be linked here once their repositories are set up. The sections below describe the original all-in-one layout and are kept for reference.

Everything you need to bring an **eDP panel** back to life — driver boards + device adapters.

All iPad screens are eDP panels (directly compatible with a DisplayPort signal), so this repository also covers turning salvaged iPad screens into external monitors.

An iPad monitor build typically consists of five parts: a **mainboard**, an **LCD adapter**, a **touch adapter**, a **touch controller**, and a **case**. The mainboard is reusable across devices, while the LCD adapter, touch adapter and case are the device-specific parts — one set per device. The touch controller is optional and shared across all mainboards, and the case design ships with each adapter package.

**Assembly**: pick your device → open its adapter folder → the adapter's readme tells you which mainboard to use → download production files from the linked Release.

## Mainboards

<table width="100%">
  <thead>
    <tr><th>Mainboard</th><th>Input → Output</th><th>Completed Versions</th></tr>
  </thead>
  <tbody>
    <tr><td>main-board-dptoipad-lite</td><td>DP → eDP (direct)</td><td><a href="main-board-dptoipad-lite/VER260108/">VER260108</a></td></tr>
    <tr><td>main-board-dptoipad-pro</td><td>DP → eDP (direct)</td><td>VER260723</td></tr>
    <tr><td>main-board-ncs8803</td><td>HDMI → eDP</td><td>—</td></tr>
    <tr><td>main-board-cs5801</td><td>HDMI → eDP</td><td>—</td></tr>
    <tr><td>main-board-ldr6023</td><td>USB-C → eDP</td><td>—</td></tr>
    <tr><td>main-board-pd-mcu</td><td>USB-C → eDP</td><td>—</td></tr>
  </tbody>
</table>

## Touch Controllers

The touch controller is **optional** and **shared across all mainboards**. Controller designs live in the [touch-controllers](https://github.com/MakeCycle-lab/touch-controllers) repo.

## iPad Adapters

The **LCD adapter**, **touch adapter** and **case** are the device-specific parts — one set per device. The table below shows the design completion status of the **LCD adapter**, **touch adapter** and **complete monitor** for each iPad model.

Most iPads come in **Wi-Fi** and **Cellular** variants that share the same screen and touch hardware. Look up the **AXXXX** number on the back of your device and use the table below to find the matching adapter.

| # | Your Model | Lcd Adapter | Touch Adapter | Complete Monitor |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **a1416 (iPad 3)** | Done | Done | Done |
| 2 | **a1458 (iPad 4)** | Same as No. 1 | Same as No. 1 | Same as No. 1 |
| 3 | **a1474 (iPad Air 1)** | Not Done | Not Done | Not Done |
| 4 | **a1566 (iPad Air 2)** | Not Done | Not Done | Not Done |
| 5 | **a2197 (iPad 7)** | Same as No. 3 | Not Done | Not Done |
| 6 | **a1673 (Pro 9.7)** | Not Done | Not Done | Not Done |
| 7 | **a1822 (iPad 5)** | Use No. 3's LCD adapter | Use No. 3's touch adapter | Not Done |
| 8 | **a1893 (iPad 6)** | Use No. 3's LCD adapter | Not Done | Not Done |
| 9 | **a2270 (iPad 8)** | Use No. 3's LCD adapter | Use No. 5's touch adapter | Not Done |
| 10 | **a2602 (iPad 9)** | Use No. 3's LCD adapter | Use No. 5's touch adapter | Not Done |
| 11 | **a1489 (mini 2)** | Not Done | Not Done | Not Done |
| 12 | **a1599 (mini 3)** | Use No. 11's LCD adapter | Use No. 11's touch adapter | Not Done |
| 13 | **a1538 (mini 4)** | Not Done | Not Done | Not Done |
| 14 | **a2133 (mini 5)** | Not Done | Not Done | Not Done |

> **ℹ️ Whether a panel lights up is decided by the source ↔ panel handshake, not by this table.**
> eDP *is* DisplayPort. Whether a given source can drive a given panel depends on the link negotiation between them — specifically whether the source accepts the panel's **EDID** (including EDID forwarded through a converter chip). The adapters listed above exist because devices like iPads use a **non-standard panel connector** — they solve the connector problem, not source compatibility.
