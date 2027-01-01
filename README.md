# SAT Tracker for Icom

> [!WARNING]
> **IC-9700 users: do not update to Icom firmware 1.60 if you want to keep using SAT Tracker.**
> [Icom confirms](https://www.icomjapan.com/support/firmware_driver/4836/) that after installing 1.60 you cannot return to 1.50 or earlier.
> The current IC-9700 E build requires SQ6EMM `9700E150_20261119v14` based on Icom 1.50.

SAT Tracker selects FM satellite passes, calculates Doppler correction and adjusts the uplink and downlink frequencies on the IC-705 and IC-9700. It includes profiles for ISS, SO-50, AO-91, AO-123 and SO-131.

**SAT never keys PTT.** EXIT only hides the running app. To finish tracking, press **STOP**, wait and verify the original radio settings before switching off.

## Firmware compatibility and test downloads

**[Download Windows 11 Setup 1.6 (ZIP)](https://github.com/Podly27/sat-tracker-for-icom/releases/download/sat-setup-1.6-windows11-preview/SAT-Tracker-Setup-1.6-Windows11.zip)** · [Setup release notes and checksums](https://github.com/Podly27/sat-tracker-for-icom/releases/tag/sat-setup-1.6-windows11-preview)

Setup covers all five combinations below and needs no Python. Back up the entire SD card, extract the ZIP, run `SAT-Tracker-Setup.exe` and check the drive, model and firmware before clicking **Install**. Setup reads the ICAP files on the card. Verify the firmware on the radio separately.

For manual installation, choose the ZIP in the last column. Each row lists a **test build** for the exact [SQ6EMM firmware and ICAP runtime](https://github.com/sq6emm/icom-custom-firmware) shown. The Icom base version alone is insufficient. Stock Icom firmware, Open705 and BI1BIF are unsupported. These packages do not install firmware.

| Radio | Icom base | SQ6EMM build | SAT Tracker preview |
| --- | --- | --- | --- |
| IC-9700 E | 1.50 | `9700E150_20261119v14` | [0.85 ZIP with Python installer](https://github.com/Podly27/sat-tracker-for-icom/releases/download/sat-0.85-ic9700-preview/SAT-Tracker-IC9700-0.85-preview.zip) |
| IC-705 E | 1.40 | `705E140_20261119v14` | [0.46 E ZIP](https://github.com/Podly27/sat-tracker-for-icom/releases/download/sat-0.46-ic705-preview/SAT-046-705E-v14-v17-preview.zip) |
| IC-705 E | 1.41 | `705E141_20261204v17` | [0.46 E ZIP](https://github.com/Podly27/sat-tracker-for-icom/releases/download/sat-0.46-ic705-preview/SAT-046-705E-v14-v17-preview.zip) |
| IC-705 J | 1.40 | `705J140_20261119v14` | [0.46 J ZIP](https://github.com/Podly27/sat-tracker-for-icom/releases/download/sat-0.46-ic705-preview/SAT-046-705J-v14-v17-preview.zip) |
| IC-705 J | 1.41 | `705J141_20261204v17` | [0.46 J ZIP](https://github.com/Podly27/sat-tracker-for-icom/releases/download/sat-0.46-ic705-preview/SAT-046-705J-v14-v17-preview.zip) |

**IC-705 E and J use different apps.** Each regional ZIP covers both v14 and v17. Use the named release assets above for previews. **Code → Download ZIP** contains the [older builds in the repository](#repository-builds).

### Choose satellites and set priorities

Windows Setup 1.6 includes a [graphical SAT.CFG editor](docs/CONFIG.md#windows-setup-16-satellite-editor) for IC-9700 E and IC-705 E/J. You can change the list without reinstalling SAT.

1. With the radio off and the card backed up, select the correct drive and radio in Setup. Click **Edit satellites**.
2. Tick **Use** for **1–8 satellites** from the 20 FM presets. Use **Move up** and **Move down** to set the order.
3. Click **Save to SD card**, confirm the order and [refresh orbital data if needed](docs/CONFIG.md#windows-setup-16-satellite-editor). Safely eject the card.

**Rank 1** wins when multiple enabled satellites with usable orbits are visible. If none are visible, SAT chooses the earliest rise. To follow only ISS, enable only ISS. [See the priority example](docs/CONFIG.md#priority-example).

### First test and diagnostic logs

- **[IC-9700 E 0.85](https://github.com/Podly27/sat-tracker-for-icom/releases/tag/sat-0.85-ic9700-preview)** includes SAT CHECK 0.62, AOS/LOS countdowns and automatic FM TONE/TSQL handling. It retains 0A/3E and FC/FC support. Check UTC and `SATPOS.CFG`, enable SAT/DUAL and record both VFOs and the selected side. Test in RX during a pass. After STOP, verify both VFOs and the original selection. If AUX changes unexpectedly, the bands may remain exchanged. Restore any differences manually before transmitting.
- **[IC-705 E/J 0.46](https://github.com/Podly27/sat-tracker-for-icom/releases/tag/sat-0.46-ic705-preview)** supports GPS, manual position and AUTO fallback. **On v17, run CHECK only for the first test.** Stay in FM receive with SAT DECODE inactive. Open **MENU → SET → Apps → SAT 046 E** or **SAT 046 J**. No GPS fix is needed for CHECK. Note the result and press STOP. Hardware confirmation of the v17 CI-V and GPS checks is pending.

**IC-9700 E FAST mode** — Both installers keep existing settings. Without `SATUI.CFG` the default is LIVE. To enable FAST, back up the existing file and copy `diagnostics/FAST/SATUI.CFG` from either ZIP to `IC-9700/Apps/SATUI.CFG` with the radio off. FAST can briefly defer new CI-V commands when Apps visibility changes while targeting one Doppler correction per second.

**Known limitation** — Apps usually opened on the first tap but sometimes needed a second. STOP worked on the first tap. Work on touch responsiveness will continue. In the FAST receive test, SAT CHECK matched all 1,240 bytes after STOP, including MAIN TSQL and SUB TONE. Run SAT CHECK after STOP before changing settings or powering off. Band swaps may change stored band frequencies. Copy `SATCHK.LOG` separately.

Before starting SAT again, return the card to Windows, click **Refresh** in Setup and select the correct card. Choose **Export both logs** on IC-9700 (`SATLIVE.LOG` and `SATNET.LOG`) or **Export SATDIAG.LOG** on IC-705. Check the detected version and log time. Review the ZIP in Documents before sharing. Keep position files, TLS state and card backups private.

## IC-705

![SAT tracking ISS on IC-705](docs/images/sat-ic705.png)

The IC-705 uses Wi-Fi for orbital updates. Its native SAT DECODE window shows pass information, geometry and uplink/downlink frequencies. The photograph shows operator-controlled TX. SAT does not start transmissions.

**IC-705 J tested:** Dana **VE3DS** tested [SAT 0.42-J1](sd-card/IC-705-J/README.md) on a physical Japanese IC-705 and confirmed that it works. Thank you, Dana! Use its separate app and matching J runtime bundle.

## IC-9700

**[Choose satellites in SAT.CFG](docs/CONFIG.md#ic-9700-quick-start)** · The five supplied profiles are editable. Enable 1–8 at a time, comment out unused rows with `#` and put preferred satellites first for overlapping passes. For a single target, leave only its row enabled. Restart SAT TRACKER after saving the file.

![SAT TRACKER on IC-9700 (0.64 screenshot)](docs/images/sat-ic9700.png)

Start **SAT TRACKER** from Apps. It downloads orbital data over LAN, then starts tracking automatically. If the download fails, it tries valid saved data. No separate updater or PC/NAS gateway is needed during operation.

The app uses native SAT/DUAL operation with the downlink on MAIN and uplink on SUB. Doppler correction continues during operator-controlled TX. Position is configured in `SATPOS.CFG`. Tracking details appear on the Apps panel.

Since **0.67**, SAT keeps the startup refusal reason on screen until STOP. See the [IC-9700 troubleshooting guide](sd-card/IC-9700/README.md#startup-troubleshooting). On an IC-9700 with SAT disabled, the panel displayed `Enable SAT / DUAL` until the operator pressed STOP.

Since 0.66, SAT refreshes only changed Apps rows. The owner reported faster menus. We have yet to confirm whether the earlier freeze is resolved. SAT retains three generations of size-limited logs.

## Repository builds

The `main` branch contains these earlier v14 builds. Follow the guide for the version you installed. The preview ZIPs above include their own instructions.

| Radio | App in `main` | Guide |
| --- | --- | --- |
| IC-705 E | 0.42-DECODE | [IC-705 E guide](sd-card/IC-705/README.md) |
| IC-705 J | 0.42-J1 | [IC-705 J guide](sd-card/IC-705-J/README.md) |
| IC-9700 E | 0.67 | [IC-9700 E guide](sd-card/IC-9700/README.md) |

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

Development sources, analyses, diagnostic apps and logs remain local.

Experimental software, without warranty. Predictions do not confirm that a satellite repeater is operational. Check its current operating information before transmitting. The IC-9700 E test covered reception before ISS rise. Verify both VFOs before transmitting.

ICAP and the required firmware are by [Dawid SQ6EMM](https://github.com/sq6emm/icom-custom-firmware). The IC-705 DECODE approach was inspired by [EA5JLJ's SKIM](https://github.com/ea5jlj/skim-ic705).

[Satellite configuration](docs/CONFIG.md) · [Orbital data](docs/TLE.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Checksums for `main`](sd-card/SHA256SUMS.txt)

---

If you enjoy SAT Tracker, you can [buy me a coffee](https://www.buymeacoffee.com/ok2ikt). Completely optional — thanks for your support!

<a href="https://www.buymeacoffee.com/ok2ikt"><img src="docs/images/buy-me-a-coffee.png" alt="Buy me a coffee QR code" width="110"></a>
