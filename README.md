# iPad 6 (A1893) DIY Monitor

Turn the iPad 6 (A1893) screen into a DIY monitor.
Original touchscreen: Display only.

This repository contains build notes only. There are no board files here — the iPad 6 LCD adapter is shared with the iPad Air 1 / iPad 5.

## Compatibility

The iPad 6 (A1893) LCD is treated as the same as the iPad Air 1 (A1474): same outline and same pinout. Whether the built-in driver chip is the same has not been verified. A DisplayPort source does link and display successfully on this panel.

The iPad 6 touch panel uses more pins than the GT9110 supports, so no touch adapter was designed for it. Its outline matches the Air 1 panel, but the FPC is different.

For more information, see the [iPad Air 1 / iPad 5 repository](https://github.com/MakeCycle-lab/ipad-air1-ipad5-diy-touchscreen-monitor), which contains the shared LCD adapter, enclosure and accessories.

## Build options

Both options reuse Air 1 parts:

1. **Display only** — use the Air 1 enclosure, accessories and LCD adapter. Keep the iPad 6 touch panel as a decorative cover glass (no touch function). No touch adapter and no touch controller needed.
2. **With touch** — use the Air 1 enclosure, accessories and LCD adapter. Discard the iPad 6 touch panel; use the Air 1 touch panel, the Air 1 touch adapter and the CH554 touch controller instead.

## Parts in other repositories

- LCD adapter, enclosure and accessories: [ipad-air1-ipad5-diy-touchscreen-monitor](https://github.com/MakeCycle-lab/ipad-air1-ipad5-diy-touchscreen-monitor)
- Touch adapter (option 2): the same Air 1 repository above
- Touch controller (option 2): [touch-controllers](https://github.com/MakeCycle-lab/touch-controllers) — CH554
- Mainboards: see the [eDP Monitor DIY map](https://github.com/MakeCycle-lab/edp-monitor-diy) for the available boards.

> **ℹ️ Whether a panel lights up depends on the source ↔ panel handshake.**
> eDP *is* DisplayPort. Whether a source can drive a panel depends on link negotiation — specifically whether the source accepts the panel's **EDID** (including EDID forwarded through a converter chip). The adapters exist because iPads use a non-standard panel connector: they solve the connector problem, not source compatibility.
