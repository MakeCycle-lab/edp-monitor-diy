# eDP Monitor DIY

Everything you need to bring an **eDP panel** back to life — driver boards + device adapters.

All iPad screens are eDP panels (directly compatible with a DisplayPort signal), so this repository also covers turning salvaged iPad screens into external monitors.

An iPad monitor build typically consists of five parts: a **mainboard**, an **LCD adapter**, a **touch adapter**, a **touch controller**, and a **case**. The mainboard is reusable across devices, while the LCD adapter, touch adapter and case are the device-specific parts — one set per device, and the case is typically device-private. The touch controller is optional and shared across all mainboards, and the case design ships with each adapter package.

**Assembly**: pick your device → open its adapter folder → the adapter's readme tells you which mainboard to use → download production files from the linked Release.

## Mainboards

| Mainboard | Input → Output | Panel Connection | Versions | Status |
| :--- | :--- | :--- | :--- | :--- |
| **[main-board-dptoipad-lite](main-board-dptoipad-lite/)** | DP → eDP (direct) | Any eDP panel via 40-pin FPC adapter (ready-made adapters for salvaged iPad screens) | [VER260108](main-board-dptoipad-lite/VER260108/) | ✅ Released |
| main-board-dptoipad-pro | DP → eDP (direct) | Any eDP panel via 40-pin FPC adapter | VER260723 | 📄 Docs pending |
| main-board-ncs8803 | HDMI → eDP | generic eDP panels | — | 🚧 Planned |
| main-board-cs5801 | HDMI → eDP | generic eDP panels | — | 🚧 Planned |
| main-board-ldr6023 | USB-C → eDP | generic eDP panels | — | 🚧 Planned |
| main-board-pd-mcu | USB-C → eDP | generic eDP panels | — | 🚧 Planned |

## Touch Controllers

The touch controller is **optional** and **shared across all mainboards**. Controller designs live in the [touch-controllers](https://github.com/MakeCycle-lab/touch-controllers) repo.

## iPad Adapters

The **LCD adapter**, **touch adapter** and **case** are the device-specific parts — one set per device, and the case is typically device-private. The table below shows the design completion status of the **LCD adapter**, **touch adapter** and **complete monitor** for each iPad model.

Most iPads come in **Wi-Fi** and **Cellular** variants that share the same screen and touch hardware. Look up the **AXXXX** number on the back of your device and use the table below to find the matching adapter.

| # | Your Model | Lcd Adapter | Touch Adapter | Complete Monitor |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **a1416 (iPad 3)** | Done | Done | Done |
| 2 | **a1458 (iPad 4)** | Same as No. 1 | Same as No. 1 | Same as No. 1 |
| 3 | **a1474 (iPad Air 1)** | In Development | In Development | In Development |
| 4 | **a1566 (iPad Air 2)** | In Development | In Development | In Development |
| 5 | **a2197 (iPad 7)** | In Development | In Development | In Development |
| 6 | **a1673 (Pro 9.7)** | In Development | In Development | In Development |
| 7 | **a1822 (iPad 5)** | Use No. 3's LCD adapter | Use No. 3's touch adapter | In Development |
| 8 | **a1893 (iPad 6)** | Use No. 3's LCD adapter | In Development | In Development |
| 9 | **a2270 (iPad 8)** | Use No. 3's LCD adapter | Use No. 5's touch adapter | In Development |
| 10 | **a2602 (iPad 9)** | Use No. 3's LCD adapter | Use No. 5's touch adapter | In Development |
| 11 | **a1489 (mini 2)** | In Development | In Development | In Development |
| 12 | **a1599 (mini 3)** | Use No. 11's LCD adapter | Use No. 11's touch adapter | In Development |
| 13 | **a1538 (mini 4)** | In Development | In Development | In Development |
| 14 | **a2133 (mini 5)** | In Development | In Development | In Development |

> **ℹ️ Whether a panel lights up is decided by the source ↔ panel handshake, not by this table.**
> eDP *is* DisplayPort. Whether a given source can drive a given panel depends on the link negotiation between them — specifically whether the source accepts the panel's **EDID** (including EDID forwarded through a converter chip). The adapters listed above exist because devices like iPads use a **non-standard panel connector** — they solve the connector problem, not source compatibility.
