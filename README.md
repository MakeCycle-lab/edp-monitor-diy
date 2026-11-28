# eDP Monitor DIY

Everything you need to bring an **eDP panel** back to life — driver boards + device adapters.

All iPad screens are eDP panels (directly compatible with a DisplayPort signal), so this repository also covers turning salvaged iPad screens into external monitors.

## How It Works

Modular design, three parts:

| Part | Role | Where |
| :--- | :--- | :--- |
| **Mainboard** | The reusable driver board (video in → eDP out) | This repo, top level (`main-board-*`) |
| **Device Adapter** | The board-specific connector part for a device | This repo, top level (`adapters-*`) |
| **Touch Controller** | Optional, shared across all mainboards | [touch-controllers](https://github.com/MakeCycle-lab/touch-controllers) repo |

**Assembly**: pick your device → open its adapter folder → the adapter's readme tells you which mainboard to use → download production files from the linked Release.

Folder names are self-explanatory: the `adapters-` prefix marks a device adapter, followed by the device and its model name — for example `adapters-ipad3-a1416`, where "iPad 3" is the common name and "A1416" is the model number (other regions may use other A14xx numbers). The part after the prefix has no fixed format; it just tells you what the board is, so another adapter could simply be `adapters-surface-pro4`. The `main-board-` prefix marks a driver board. Inside a board folder, one `VERyyMMdd` folder per PCB release date.

## Mainboards

| Mainboard | Input → Output | Panel Connection | Versions | Status |
| :--- | :--- | :--- | :--- | :--- |
| **[main-board-dptoipad-lite](main-board-dptoipad-lite/)** | DP → eDP (direct) | Any eDP panel via 40-pin FPC adapter (ready-made adapters for salvaged iPad screens) | [VER260108](main-board-dptoipad-lite/VER260108/) | ✅ Released |
| **main-board-dptoipad-pro** | DP → eDP (direct) | Any eDP panel via 40-pin FPC adapter | VER260723 | 📄 Docs pending |
| **main-board-ncs8803** | HDMI → eDP | generic eDP panels | — | 🚧 Planned |
| **main-board-cs5801** | HDMI → eDP | generic eDP panels | — | 🚧 Planned |
| **main-board-ldr6023** | USB-C → eDP | generic eDP panels | — | 🚧 Planned |
| **main-board-pd-mcu** | USB-C → eDP | generic eDP panels | — | 🚧 Planned |

## iPad Adapters

| Adapter | Device | Status |
| :--- | :--- | :--- |
| **[adapters-ipad3-a1416](adapters-ipad3-a1416/)** | iPad 3 / iPad 4 | ✅ Released |
| adapters-ipad-air1-a1474 | iPad Air 1 / iPad 5 / iPad 6 / iPad 8 / iPad 9 | 📄 In Development |
| adapters-ipad-air2-a1566 | iPad Air 2 | 📄 In Development |
| adapters-ipad7-a2197 | iPad 7 | 📄 In Development |
| adapters-ipadpro97-a1673 | iPad Pro 9.7 | 📄 In Development |
| adapters-ipadmini2-a1489 | iPad mini 2 / mini 3 | 📄 In Development |
| adapters-ipadmini4-a1538 | iPad mini 4 | 📄 In Development |
| adapters-ipadmini5-a2133 | iPad mini 5 | 📄 In Development |

Most iPads come in **Wi-Fi** and **Cellular** variants that share the same screen and touch hardware. Look up the **AXXXX** number on the back of your device and use the table below to find the matching adapter.

| Your Model | Lcd Adapter | Touch Adapter |
| :--- | :--- | :--- |
| **a1416 (iPad 3)** | adapters-ipad3-a1416 | adapters-ipad3-a1416 |
| **a1458 (iPad 4)** | adapters-ipad3-a1416 | adapters-ipad3-a1416 |
| **a1474 (iPad Air 1)** | adapters-ipad-air1-a1474 | In Development |
| **a1566 (iPad Air 2)** | adapters-ipad-air2-a1566 | In Development |
| **a2197 (iPad 7)** | adapters-ipad7-a2197 | In Development |
| **a1673 (Pro 9.7)** | adapters-ipadpro97-a1673 | In Development |
| **a1489 (mini 2)** | adapters-ipadmini2-a1489 | In Development |
| **a1538 (mini 4)** | adapters-ipadmini4-a1538 | In Development |
| **a2133 (mini 5)** | adapters-ipadmini5-a2133 | In Development |
| **a1822 (iPad 5)** | adapters-ipad-air1-a1474 | adapters-ipad-air1-a1474 |
| **a1893 (iPad 6)** | adapters-ipad-air1-a1474 | In Development |
| **a2270 (iPad 8)** | adapters-ipad-air1-a1474 | adapters-ipad7-a2197 |
| **a2602 (iPad 9)** | adapters-ipad-air1-a1474 | adapters-ipad7-a2197 |
| **a1599 (mini 3)** | adapters-ipadmini2-a1489 | adapters-ipadmini2-a1489 |

> **ℹ️ Whether a panel lights up is decided by the source ↔ panel handshake, not by this table.**
> eDP *is* DisplayPort. Whether a given source can drive a given panel depends on the link negotiation between them — specifically whether the source accepts the panel's **EDID** (including EDID forwarded through a converter chip). The adapters listed above exist because devices like iPads use a **non-standard panel connector** — they solve the connector problem, not source compatibility.
