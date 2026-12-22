<!-- SPDX-License-Identifier: MPL-2.0 -->
<p align="center">
  <img src="docs/hero.jpg" alt="MDeck Gauges · G30 edition for NBT Evo" width="1200" />
</p>

<p align="center">
  <a href="CHANGELOG.md"><img src="docs/status.svg" alt="Preview 0.1.2 · NBT Evo · Bridge 1.20 · MPL-2.0" width="491" /></a>
</p>

<p align="center">
  <strong>Read both banks at a glance.</strong><br />
  Three pages of live instruments with separate bank readings, peak values and adjustable alerts.
</p>

<p align="center">
  <a href="#on-the-dials">On the dials</a> &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="#build">Build</a> &nbsp;·&nbsp;
  <a href="#roadmap">Roadmap</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
</p>

> [!IMPORTANT]
> **Developer preview.** This fork uses [`tg-mdeck-gauges`](release/package.args) and appears as **MDeck Gauges Dev**. No signed build has been published. Use the controls only while parked.

## On the dials

| Page | Left | Center | Right |
| --- | --- | --- | --- |
| **Engine** | Boost | Oil temperature | Coolant |
| **Temperatures & pressure** | Intake temperature | Oil pressure | Transmission temperature |
| **Fuel** | Lambda | Rail pressure | Voltage |

Turn the wheel, swipe or tap one of the three dots at the lower left to change pages. **OPTIONS** holds peak values, thresholds and units. The Canada preset combines psi with Celsius and km/h. Choose Imperial for psi, Fahrenheit and mph.

## Screenshots

These 0.1.2 simulator screens show both engine layouts and all three pages. The active dot at the lower left marks the current page. Tap a dot to jump to another page.

**Engine · single DME**

![Single-bank engine page with centered page menu hint](screenshots/gauges-single-dme.png)

**Engine · two banks**

![Two-bank engine readings with the first dot selected](screenshots/gauges-sim-page1.png)

**Temperatures and pressure**

![Intake temperature, oil pressure and transmission temperature](screenshots/gauges-sim-page2.png)

**Fuel and voltage**

![Lambda, rail pressure and battery voltage with the third dot selected](screenshots/gauges-sim-page3.png)

## When a bank goes quiet

**Auto** needs replies from one engine computer before it can classify the other as absent. In **Single**, the app skips the second computer. **Twin** keeps the two channels separate. Oil pressure uses the primary sensor only.

After three unsuccessful polls, that bank waits 2, 4, 8 and then 16 seconds between retries. A response restores normal polling for that bank. The header can still receive gear, speed and RPM through iDrive. A missing diagnostic value stays unavailable.

Pressure scaling needs verification against a reference instrument on each engine family. The app only reads vehicle data.

## Updating a Dev install

For 0.1.2, sign sequence **1002** with the same developer key you used for the previous Dev installation. During an update, the app holds its lease and sends heartbeats until Manager ends the check. This check opens no display and requests no vehicle data. Normal launches and permissions are unchanged.

Run `python3 tests/check_update.py PATH_TO_HOST_BINARY` on Linux to check the lease, heartbeats and shutdown with the desktop app. Use a build of `src/main.cpp` linked to the pinned host SDK.

## Build

The host tests need Python 3 and a C++11 compiler. Install Pillow for the optional simulator renders in `screenshots/`.

```sh
make test
make sim
```

Use the [pinned SDK](https://github.com/NBTFoundry/sdk/tree/0ea6d572efcde40a8f32a22d41b224fd50cd980b) in `../sdk` with its submodules. For the head unit, run `make -C ../sdk toolchain` once, then `make qnx`. Signing is a separate step. See the [original build and usage notes](https://github.com/mohamaddude1/mdeck-gauges/blob/d6019cdf184d045e020003d6906f00d72e4c9728/README.md) for additional dependencies and background.

## Roadmap

- [x] Back off each unresponsive bank independently.
- [ ] Compare the three unit presets against reference readings.
- [ ] Measure page-switch latency during extended timeouts on NBT Evo.

## Credits

This independent [NBT Manager](https://github.com/NBTFoundry/manager) fork starts from [mohamaddude1/mdeck-gauges](https://github.com/mohamaddude1/mdeck-gauges/tree/d6019cdf184d045e020003d6906f00d72e4c9728) · [MPL-2.0](LICENSE). Original MDeck work by Moe Ali. The [font license](FONT-LICENSE.txt) and [icon terms](release/ICON-LICENSE.md) travel with the source.

---

<p align="center">
  <strong>G30 &nbsp; / &nbsp; NBT Evo</strong><br />
  <a href="https://github.com/teezyyoxo/mdeck-engine-codes-g30">MDeck Engine Codes</a> &nbsp;·&nbsp; <strong>MDeck Gauges</strong> &nbsp;·&nbsp; <a href="https://github.com/teezyyoxo/mdeck-shift-g30">MDeck Shift</a> &nbsp;·&nbsp; <a href="https://github.com/teezyyoxo/nbt-manager-decks-g30">NBT Manager Decks</a><br />
  <a href="https://github.com/teezyyoxo/bmw-evo-compass-g30">Compass</a> &nbsp;·&nbsp; <a href="https://github.com/teezyyoxo/nf-gauges-g30">Gauges</a> &nbsp;·&nbsp; <a href="https://github.com/teezyyoxo/nf-diagnostics-g30">Diagnostics</a> &nbsp;·&nbsp; <a href="https://github.com/teezyyoxo/nf-aura-g30">Aura</a>
</p>
