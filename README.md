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

<!-- disclaimer:start -->
## Disclaimer

### Radio use and FCC rules

NOTORYX T-Deck is firmware that makes a radio transmit. Installing it can change how the radio behaves, and a device's equipment authorization may not cover it with this firmware. This firmware is not FCC certified, doesn't grant a license and doesn't decide whether a setting is legal. You are responsible for what your radio transmits. Before you transmit, check your exact radio, antenna, firmware, settings and region against the manufacturer's instructions and the rules that apply to you.

- **United States, license-free use (FCC Part 15):** check the equipment authorization for your device and follow its conditions on antenna, power, installation and RF exposure. Being inside 902–928 MHz doesn't make every radio, antenna, power level, bandwidth or operating mode legal. Part 15 devices must not cause harmful interference and must accept any they receive. If the FCC tells you to stop because of harmful interference, stop until it is fixed.
- **Amateur radio (FCC Part 97):** if you operate under amateur rules instead, you need the right license and must follow the rules on bands, station identification and permitted traffic. Messages encoded to obscure their meaning are restricted, so don't assume that mesh encryption is allowed on amateur bands.
- **Outside the United States:** follow your own regulator. Frequencies, power, antenna limits, permitted modes and duty-cycle limits differ, so don't copy settings from another country without checking.

Official references: [FCC equipment authorization search](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm), [47 CFR § 15.5 (Part 15 conditions)](https://www.ecfr.gov/current/title-47/section-15.5), [§ 15.203 (antennas)](https://www.ecfr.gov/current/title-47/section-15.203), [§ 15.247 (spread-spectrum and digitally modulated devices)](https://www.ecfr.gov/current/title-47/section-15.247) and [§ 97.113 (prohibited amateur transmissions)](https://www.ecfr.gov/current/title-47/section-97.113). This is general information, not legal advice or a ruling on your equipment.

### Privacy and limits

- **Off-grid doesn't mean anonymous.** Public channels, node names, adverts and shared positions can be seen by anyone in range, and online too if a node that hears them passes them on. Before you share an export, log or screenshot, take out private messages, node IDs, addresses, locations and keys.
- **Flashing erases things.** A first install replaces the firmware on the device. Back up what you need, including the MeshCore identity, and attach the antenna before you switch it on.
- **Never run on a real T-Deck.** It compiles and passes its tests on a computer. Only flash a spare unit you can restore.
- **Not for emergencies or life safety.** Delivery and range are never guaranteed. Carry another way to call for help, such as a phone, a satellite messenger or a locator beacon.
<!-- disclaimer:end -->
