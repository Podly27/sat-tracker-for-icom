# Choosing satellites with SAT.CFG

## Windows Setup 1.6 satellite editor

[Download Windows Setup 1.6 for Windows 11 (ZIP)](https://github.com/Podly27/sat-tracker-for-icom/releases/download/sat-setup-1.6-windows11-preview/SAT-Tracker-Setup-1.6-Windows11.zip) · [Release notes and checksums](https://github.com/Podly27/sat-tracker-for-icom/releases/tag/sat-setup-1.6-windows11-preview)

Use the editor on your PC to choose **1–8 active satellites from up to 20 cross-band FM profiles**. It edits `IC-9700/Apps/SAT.CFG` for IC-9700 E or `IC-705/Apps/SAT.CFG` for IC-705 E/J. If SAT is already installed, you can change the list without reinstalling.

1. Press **STOP**, wait for the radio settings to return, then power off. Insert the SD card into your PC and back it up.
2. Extract the ZIP and run `SAT-Tracker-Setup.exe`. Click **Refresh**, check the drive letter, model and region, then click **Edit satellites**. If the card contains both radios, select the one you want to configure.
3. Tick **Use** or press **Space** on a row to toggle it. Setup keeps your existing selection. A new configuration starts with five active profiles. If eight are already active, clear one before enabling another.
4. Select a row and click **Move up** or **Move down**. Check the **Rank** column. Only enabled rows get a rank, and **1** is the highest priority.
5. Click **Save to SD card**. Review the file path and priority order, then confirm. Setup backs up the previous file in a `SAT-backup-...` folder under the selected radio and writes disabled rows with a leading `#`. Reopen the editor to verify your selection. **Cancel** discards unsaved changes.
6. Saving changes only `SAT.CFG`. For a first installation or to fetch fresh [orbits](TLE.md) on your PC, enable **Download current orbits** and click **Install 0.85** (IC-9700) or **Install 0.46** (IC-705). Setup keeps your saved list.
7. Safely eject the card and return it to the radio. Start in receive mode. On IC-705, run **CHECK** first.

### Priority example

Enable only ISS and SO-131. Move ISS to **Rank 1** and SO-131 to **Rank 2**. Assuming both have usable orbits, SAT makes the following choices when selecting a pass.

| Passes at your location | SAT selects |
| --- | --- |
| Both satellites are above the horizon | ISS, because it ranks first |
| Only SO-131 is above the horizon | SO-131, even though ISS ranks first |
| Neither is visible yet | Whichever rises first. ISS wins a tie |

To track **only ISS**, clear **Use** for every other satellite. [More about automatic selection](#how-automatic-selection-works)

### Custom profiles

Use **Edit** to change a profile or choose a preset. **Add** creates a disabled row. If all 20 slots are full, edit an unused row or use **Remove** to free a slot. Check the [profile fields and frequency limits](#profile-format-and-default-list) before saving. Some presets are historical or operate on a schedule. Check availability before use.

## IC-9700 quick start

For [Windows Setup 1.6](#windows-setup-16-satellite-editor), use the graphical editor above. The steps below cover manual editing.

SAT Tracker 0.85 ships with five FM profiles. **Enable 1–8 satellites at a time** in `IC-9700/Apps/SAT.CFG`. You can keep a longer list, for example 10–20 short rows, by putting `#` at the start of every unused row. The ninth active row makes the configuration invalid. The Apps panel selects passes automatically. There is no on-screen satellite picker in 0.85.

1. Press **STOP**, wait for the radio settings to return, power off and put the SD card in your computer. Back up `SAT.CFG`.
2. Open the file in a plain-text editor. In Windows Notepad, choose **Save as type → All files** if using Save As. Keep the name `SAT.CFG`, without a `.txt` extension. Use ASCII characters and save without a byte order mark (BOM).
3. **To track only the ISS**, leave its row active and put `#` before every other satellite row. To include SO-50 too, remove the `#` before SO-50. Move your preferred satellite higher in the file to give it priority when passes overlap.

   ```text
   # NAME,NORAD,DOWNLINK_MHz,UPLINK_MHz,TX_CTCSS_Hz
   ISS,25544,437.800,145.990,67.0
   #SO-50,27607,436.795,145.850,67.0
   #AO-91,43017,145.960,435.250,0
   #AO-123,61781,435.400,145.850,67.0
   #SO-131,101101,436.888,145.925,0
   ```

4. Save, safely eject the card and return it to the radio. Check UTC and your position in `SATPOS.CFG`. Start **SAT TRACKER** in receive mode. The IC-9700 requests [orbital data](TLE.md) for the enabled rows over LAN. With only ISS enabled and a usable orbit, the startup panel shows `Usable satellites: 1/1`. No app reinstall is required.

Keep the **entire file under 2,048 bytes** for the IC-9700 LAN updater, including comments and line endings. Keep each row short (at most 158 ASCII characters before the line ending). If the file grows too large, keep a master copy on your computer and copy only your selected rows to the card.

### How automatic selection works

SAT considers enabled profiles with usable orbits. A satellite above the horizon takes priority over a future pass. If several are above the horizon, the first active row wins. Otherwise SAT chooses the earliest predicted rise, using row order to break ties. Switching waits for RX. Putting ISS first does not restrict tracking to ISS. For that, disable every other row.

If startup reports `Invalid SAT.CFG`, check the number of enabled rows, duplicate names or IDs, and the five fields below. If a newly added satellite has no usable orbit, check `SATNET.LOG` and the NORAD ID. Restore your backup if needed.

## Profile format and default list

On IC-705 E and J the file is `IC-705/Apps/SAT.CFG`. The same row format and eight-profile limit apply. See the [IC-9700 guide](../sd-card/IC-9700/README.md) for position settings.

```text
# NAME,NORAD,RX_MHz,TX_MHz,CTCSS_Hz
ISS,25544,437.800,145.990,67.0
SO-50,27607,436.795,145.850,67.0
AO-91,43017,145.960,435.250,0
AO-123,61781,435.400,145.850,67.0
SO-131,101101,436.888,145.925,0
```

To add a satellite, copy an existing row and replace all five fields with verified values. Use commas between fields, decimal points in numbers and no spaces around commas.

| Field | What to enter |
| --- | --- |
| `NAME` | Unique name of 1–6 uppercase letters, digits or hyphens |
| `NORAD` | Unique decimal catalog ID, 1–339999 |
| `RX_MHz` | Nominal downlink frequency in MHz |
| `TX_MHz` | Nominal uplink frequency in MHz |
| `CTCSS_Hz` | Supported uplink tone in Hz, or `0` for no tone |

SAT calculates Doppler corrections from the nominal frequencies. RX tone squelch is disabled. Use cross-band FM profiles with one frequency in 144–148 MHz and the other in 430–440 MHz. IC-705 J restricts VHF profiles and targets to 144–146 MHz. Only LEO orbits with periods of 80–110 minutes are supported. Adding a row does not add support for linear transponders, CW, FT4 or FT8.

**SO-50** — normal access uses 67 Hz. For the separate 74.4 Hz activation carrier, stop SAT first. Transmit the carrier manually for two seconds, release PTT and restart SAT. SAT does not transmit an activation carrier.

**AO-91** — this profile uses no TX tone. Operate only in sunlight. Predictions are geometric and do not filter eclipses or confirm repeater availability. Check current satellite operating information before use.
