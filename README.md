# NOTORYX T-Deck releases

Firmware downloads for **NOTORYX T-Deck**, independent firmware that turns the
LilyGo T-Deck and T-Deck Plus into a standalone [MeshCore](https://meshcore.io)
messenger with the BLACKOUT interface. Two editions: NOTORYX Core and NOTORYX Pro.

Downloads will appear on the [Releases](../../releases) page.

## Status

Test builds only. **No build has been run on a physical T-Deck yet.** Only flash
a spare unit you can restore.

## Files in each release

| File | Use | Flash at |
| --- | --- | --- |
| `notoryx-tdeck-<edition>-factory.bin` | First install. Replaces the firmware on the device | `0x0` |
| `notoryx-tdeck-<edition>-app.bin` | Update from an earlier NOTORYX T-Deck build | `0x10000` |
| `SHA256SUMS.txt` | Checksums for every file | |

Attach the antenna before switching the device on: sending without one can
damage the radio. Back up anything you need, including the device's MeshCore
identity, before a first install.

Open source components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
