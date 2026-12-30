# SAT Tracker for Icom

> [!WARNING]
> **IC-9700 users: do not update to Icom firmware 1.60 if you want to keep using SAT Tracker.**
> [Icom confirms](https://www.icomjapan.com/support/firmware_driver/4836/) that after installing 1.60 you cannot return to 1.50 or earlier.
> The current IC-9700 E build requires SQ6EMM `9700E150_20261119v14` based on Icom 1.50.

FM satellite tracking on **IC-705** and **IC-9700**, using SQ6EMM firmware **20261119v14**. SAT selects a satellite pass, calculates Doppler correction and adjusts the uplink/downlink frequencies. Profiles for ISS, SO-50, AO-91, AO-123 and SO-131 are included.

**SAT never keys PTT. Use STOP before switching off the radio**, and check that the original frequencies and modes have returned. EXIT only hides the running app.

| Radio | Current app | Position / internet | Tracking display | Install and use |
| --- | --- | --- | --- | --- |
| IC-705 E, Icom 1.40 base | 0.42-DECODE | Internal GPS / Wi-Fi | SAT DECODE window | [IC-705 guide](sd-card/IC-705/README.md) |
| IC-705 J, Icom 1.40 base | **0.42-J1 — hardware tested** | Internal GPS / Wi-Fi | SAT DECODE window | [IC-705 J guide](sd-card/IC-705-J/README.md) |
| IC-9700 E, Icom 1.50 base | 0.67 | Manual position / LAN | Apps panel | [IC-9700 guide](sd-card/IC-9700/README.md) |

The versions are **not interchangeable**. Obtain the matching firmware and ICAP runtime files from [SQ6EMM](https://github.com/sq6emm/icom-custom-firmware); they are not included here. Stock Icom firmware cannot run these apps.

## IC-705

![SAT tracking ISS on IC-705](docs/images/sat-ic705.png)

Uses the native scrolling SAT DECODE window for pass information, geometry and uplink/downlink frequencies. The photograph shows operator-controlled TX; SAT does not start transmissions.

**IC-705 J tested:** Dana **VE3DS** tested [SAT 0.42-J1](sd-card/IC-705-J/README.md) on a physical Japanese IC-705 and confirmed that it works. Thank you, Dana! Use its separate app and matching J runtime bundle.

## IC-9700

![SAT TRACKER on IC-9700 (0.64 screenshot)](docs/images/sat-ic9700.png)

Start **SAT TRACKER** from Apps. It downloads orbital data over LAN, then starts tracking automatically. If the download fails, it tries valid saved data. No separate updater or PC/NAS gateway is needed during operation.

The app uses native SAT/DUAL operation with the downlink on MAIN and uplink on SUB. Doppler correction continues during operator-controlled TX. Position is configured in `SATPOS.CFG`; the display is the Apps panel, not DECODE.

Version **0.67** keeps the startup refusal reason on screen until STOP. See the [IC-9700 troubleshooting guide](sd-card/IC-9700/README.md#startup-troubleshooting). On an IC-9700 with SAT disabled, the panel displayed `Enable SAT / DUAL` until the operator pressed STOP.

Version **0.66** refreshes only changed Apps rows, reducing unnecessary screen updates. The owner reports improved menu responsiveness in a radio test. The three-generation, size-limited log history introduced in 0.65 is retained; this does not establish a fix for the earlier freeze.

## Download structure

```text
sd-card/
  IC-705/          European IC-705 guide and Apps/SAT.app, SAT.CFG
  IC-705-J/        Japanese IC-705 guide and hardware-tested Apps/SAT.app
  IC-9700/         IC-9700 guide and its Apps files
  SHA256SUMS.txt   Checksums for the distributed app/config files
tools/
  install_9700.py  First installation / update, including private TLS setup
  update_tle.py    Optional computer-based orbital update
```

This repository contains the current app binaries, installation files and short user guides. Development sources, analyses, diagnostic apps and logs remain local.

Experimental software, without warranty. Predictions do not confirm that a satellite repeater is operational; check its current operating information before transmitting. The merged IC-9700 startup and STOP restoration have been tested on the owner's radio; this does not validate every operating condition.

ICAP and the required firmware are by [Dawid SQ6EMM](https://github.com/sq6emm/icom-custom-firmware). The IC-705 DECODE approach was inspired by [EA5JLJ's SKIM](https://github.com/ea5jlj/skim-ic705).

[Satellite configuration](docs/CONFIG.md) · [Orbital data](docs/TLE.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Checksums](sd-card/SHA256SUMS.txt)

---

If you enjoy SAT Tracker, you can [buy me a coffee](https://www.buymeacoffee.com/ok2ikt). Completely optional — thanks for your support!

<a href="https://www.buymeacoffee.com/ok2ikt"><img src="docs/images/buy-me-a-coffee.png" alt="Buy me a coffee QR code" width="110"></a>
