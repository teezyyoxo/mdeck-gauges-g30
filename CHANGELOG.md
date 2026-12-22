<!-- SPDX-License-Identifier: MPL-2.0 -->
# MDeck Gauges · Changelog

This fork tracks its own [VERSION](VERSION). The development packages use [`tg-mdeck-gauges`](release/package.args) to keep catalog installations separate.

## 0.1.2 · December 22, 2026

- Center footer instructions and move page dots to the left.

## 0.1.1 · December 22, 2026

During an update, the app now holds its lease and sends heartbeats until Manager ends the check. This check opens no display and requests no vehicle data. Normal launches and permissions are unchanged.

Developer package sequence 1001. In-car validation pending.

## 0.1.0 · December 21, 2026

Development started December 21, 2026. Hardware validation is pending.

### Polling

- Added an independent retry timer for each engine computer. After three misses, delays double from two seconds to a sixteen-second cap. Replies reset the timer.
- Removed the unused `driving.mode` subscription from the package manifest. The RPM, temperature, speed and gear subscriptions remain.
- Added regression checks for the delay cap and recovery. Existing per-bank separation and single-sensor oil pressure behavior remain in place.

### Fork history

- Started the independent preview series with a new [README](README.md), original banner, build steps and roadmap. The QNX build uses VERSION for the startup log. Pass the same version to the packager.
- Based on [mohamaddude1/mdeck-gauges · 0.8.16](https://github.com/mohamaddude1/mdeck-gauges/tree/d6019cdf184d045e020003d6906f00d72e4c9728) at [`d6019cdf`](https://github.com/mohamaddude1/mdeck-gauges/commit/d6019cdf184d045e020003d6906f00d72e4c9728). [Earlier history](https://github.com/mohamaddude1/mdeck-gauges/commits/d6019cdf184d045e020003d6906f00d72e4c9728/) stays with the original project.
