# Choosing satellites with SAT.CFG

## IC-9700 quick start

SAT Tracker 0.73 ships with five FM profiles. **Enable 1–8 satellites at a time** in `IC-9700/Apps/SAT.CFG`. You can keep a longer list, for example 10–20 short rows, by putting `#` at the start of every unused row. The ninth active row makes the configuration invalid. The Apps panel selects passes automatically. There is no on-screen satellite picker in 0.73.

1. Press **STOP**, wait for the radio settings to return, power off and put the SD card in your computer. Back up `SAT.CFG`.
2. Open the file in a plain-text editor. In Windows Notepad, choose **Save as type → All files** if using Save As. Keep the name `SAT.CFG`, without a `.txt` extension. Use ASCII characters and save without a byte order mark (BOM).
3. **To track only the ISS**, leave its row active and put `#` before the other four. To include SO-50 too, remove the `#` before SO-50. Move your preferred satellite higher in the file to give it priority when passes overlap.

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
