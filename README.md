# Zettlab D6U front LCD dashboard for TrueNAS

A reworked version of the `lcd-stats` script from [henryxwong/zettlab-ubuntu](https://github.com/henryxwong/zettlab-ubuntu) for **TrueNAS** (tested on TrueNAS 27.0.0-RC.1 on a Zettlab D6U).

**Credits go to [henryxwong](https://github.com/henryxwong)** for the original script, the reverse engineering of the front LCD (172x640 eDP panel, framebuffer layout, backlight) and the original dashboard. See his [front-lcd-control.md](https://github.com/henryxwong/zettlab-ubuntu/blob/main/front-lcd-control.md) for the hardware details. This repository contains an adaptation with a new layout; all credit for the original work belongs to him.

## Layout

The screen is drawn as a 640x172 landscape canvas and rotated for the panel. There are two kinds of screens.

### Standard screen (always available)

- **Header:** hostname, a red fan pill (for example `FAN D2`) that only appears when a fan has a problem, the clock, the link speed, two small port icons (green = link up, red = down) and the main IP address.
- **Pools:** one dial per ZFS pool (up to 4, `boot-pool` is skipped) with the percentage used in the centre and the free space (TB, GB or MB) and the pool name below it. The ring is green, amber from 75% and red from 90% used. If a pool is not `ONLINE`, a red outer ring appears and the health state (for example `DEGRADED`) replaces the pool name. If a pool is `ONLINE` but `zpool status` reports device or data errors, the outer ring is amber and the label reads `ERRORS`.
- **CPU and memory:** two horizontal bars that fade from green through yellow to red as they fill. The CPU temperature sits next to the label.
- **Disks:** one letter per drive along the bottom: `A`, `B`, ... for SATA disks (`sda`, `sdb`, ...) and `0`, `1`, `2` for NVMe drives. Green means healthy, amber means a warning, red means failing, grey means unknown (for example a sleeping disk that has not been read yet).

### Details screen (only when something is wrong)

When there is at least one warning or failure, the display alternates between the standard screen and a details screen. Each stays for `page_seconds` (60 s by default). The details screen lists every issue with a coloured dot, a tag (`FAN`, `POOL`, `CPU`, `NET`, `DISK D`, `NVME 1`), the problem and the specifics. Four issues fit on a page; more are spread over several pages, most severe first. CPU and memory usage are not shown here. When all issues are gone, the display stays on the standard screen.

At the bottom of the details screen a line shows the written data and wear of every NVMe drive, for example `NVMe 1: 12.0 of 1200 TB  0% worn`. Set `always_details=1` to show this screen all the time.

These conditions raise an issue:

- a fan that is commanded to spin but reports almost no RPM,
- a pool that is not `ONLINE`, or is above the usage warning or critical level,
- a pool that reports device or data errors, or is resilvering,
- a pool that was never scrubbed, or whose last scrub is older than `scrub_warn_days` (a scrub in progress is not flagged),
- CPU temperature above `cpu_warn` or `cpu_crit`,
- a network port with no link,
- any drive check in the table below.

### When a drive letter changes colour

The letter shows the worst of the checks below.

| Check | Amber | Red |
|---|---|---|
| Temperature | at or above the warn limit | at or above the critical limit |
| SMART overall health | - | FAILED |
| SATA reallocated, reported uncorrectable, pending and offline uncorrectable sectors (attributes 5, 187, 197, 198) | value above 0 | value increased since the previous reading |
| SATA command timeout and CRC errors (188, 199) | value increased since the previous reading | - |
| NVMe critical warning | temperature or reliability warning while spare is above its threshold | spare below threshold, read-only mode or backup failure |
| NVMe available spare | within 10 points of its threshold | at or below its threshold |
| NVMe percentage used | at or above `nvme_wear_warn` (80) | at or above `nvme_wear_crit` (90) |
| NVMe written data against the rated TBW (`tbw_N` set) | at or above `nvme_wear_warn` percent of the rating | at or above `nvme_wear_crit` percent |
| NVMe media and data integrity errors | value above 0 | value increased since the previous reading |

"Increased" means higher than at the previous SMART reading since the script started, so a counter that was already non-zero at startup shows amber first. Unsafe shutdowns and power cycle counts are not used for alerts.

Pool errors per disk are not mapped to drive letters. TrueNAS lists pool members by partition ID, which cannot be mapped to `sda`/`nvme0` reliably, so pool problems are shown on the pool dial and in the details screen instead.

## Changes compared to the original

- **New layout** as described above (dials with free space, bars, drive letters, network and fan status) and a **details screen** that alternates with it when something is wrong.
- **Disk usage per ZFS pool.** The original adds up all mounted filesystems, which on TrueNAS counts the free space of every dataset again and gives wildly wrong totals. This version uses `zfs list` on each pool's root dataset (used and available), which is the same accounting as the TrueNAS web UI, plus `zpool list` for the health state and `zpool status` for errors and scrub age.
- **SMART based drive status** for SATA and NVMe, not only temperature, plus **SSD wear and TBW** for NVMe drives.
- **Network status** for the two onboard ports. The ports come from `nics` in the config, otherwise from the bond (`bond0` by default), otherwise the first two physical interfaces.
- **IP detection** without configuration: the address on the bond, else the address on the default route, else the first non-virtual interface. `route_probe` is only an optional override.
- **Thresholds in a config file** (`/etc/lcd.config` or any path with `--config`).
- **Lower refresh rate** to reduce load on the NAS: redraw every 10 s, SMART data every 5 minutes, pool usage cached for 60 s.
- **Fonts and paths** are relative to the script folder, so the whole thing can live on a pool. Inter is used if present in `fonts/Inter-Bold.otf`, otherwise DejaVu Sans Bold.

## Install (keep it on a pool so it survives TrueNAS upgrades)

TrueNAS replaces the root filesystem on every update. Anything you put under `/usr`, `/etc` or install with `apt` is lost. Put everything on one of your pools instead, for example `/mnt/pool1/apps-data/lcd`:

```
mkdir -p /mnt/pool1/apps-data/lcd/fonts && cd /mnt/pool1/apps-data/lcd
curl -L -O https://raw.githubusercontent.com/mvanas/zettlab-truenas-lcd/main/lcd-stats
curl -L -O https://raw.githubusercontent.com/mvanas/zettlab-truenas-lcd/main/lcd.config
chmod +x lcd-stats

# Pillow in a virtualenv on the pool (python3.13-venv is needed once to create it)
apt install python3.13-venv
python3 -m venv venv
./venv/bin/pip install pillow

# optional: Inter font (otherwise DejaVu is used)
curl -L -o Inter-4.1.zip https://github.com/rsms/inter/releases/download/v4.1/Inter-4.1.zip
python3 -c "import zipfile; z=zipfile.ZipFile('Inter-4.1.zip'); [z.extract(n,'.') for n in z.namelist() if n.startswith('extras/otf/Inter-') and n.split('/')[-1] == 'Inter-Bold.otf']"
cp extras/otf/Inter-Bold.otf fonts/

# test: draws one frame
./venv/bin/python lcd-stats --once --config /mnt/pool1/apps-data/lcd/lcd.config
```

The `python3.13-venv` package from `apt` is removed by an upgrade, but the venv you already created on the pool stays. If a TrueNAS upgrade changes the system Python, delete `venv` and create it again.

## Configuration

Settings are read from a simple `key=value` file. The default location is `/etc/lcd.config`, but TrueNAS wipes `/etc` on upgrades, so keep the file on the pool and pass it with `--config`. Missing keys or a missing file fall back to the defaults below. Edit the file and send `SIGHUP` (`pkill -HUP -f lcd-stats`) to reload it without restarting.

| Key | Default | Meaning |
|---|---|---|
| `cpu_warn`, `cpu_crit` | 85, 95 | CPU temperature (C) for amber and red |
| `nvme_warn`, `nvme_crit` | 60, 70 | NVMe temperature (C) |
| `hdd_warn`, `hdd_crit` | 47, 55 | SATA disk temperature (C) |
| `pool_warn_pct`, `pool_crit_pct` | 75, 90 | Pool usage (%) for amber and red |
| `scrub_warn_days` | 35 | Days since the last scrub before a pool is flagged; a pool that was never scrubbed is flagged too. 0 turns the check off |
| `nvme_wear_warn`, `nvme_wear_crit` | 80, 90 | NVMe Percentage Used (and percent of rated TBW) for amber and red |
| `tbw_N` | not set | Rated TB written for NVMe drive N (`tbw_1=1200` for `nvme1n1`). Optional |
| `fan_min_rpm` | 200 | A fan that is commanded to spin below this RPM raises the fan alert |
| `fans_ignore` | empty | Comma separated fan names to ignore (`D1`, `D2`, `CPU`) |
| `interval` | 10 | Seconds between redraws |
| `smart_every` | 30 | Redraws between SMART reads (30 x 10 s = 5 min) |
| `page_seconds` | 60 | Seconds each screen stays while the details screen is active |
| `details_enabled` | 1 | Set to 0 to disable the details screen |
| `always_details` | 0 | Set to 1 to show the details screen even when nothing is wrong |
| `route_probe` | empty | Optional address used to find the local IP; normally not needed |
| `bond` | bond0 | Bond interface whose address and member ports are used |
| `nics` | empty | Optional comma separated names of the two ports, for example `eno1,eno2` |
| `font` | empty | Optional path to a TTF/OTF font |

## Start at boot

In the TrueNAS UI go to **System > Advanced > Init/Shutdown Scripts** and add two *Command* entries, type *Post Init*:

```
echo 96000 > /sys/class/backlight/intel_backlight/brightness
```
```
nohup /mnt/pool1/apps-data/lcd/venv/bin/python /mnt/pool1/apps-data/lcd/lcd-stats --config /mnt/pool1/apps-data/lcd/lcd.config >/var/log/lcd.log 2>&1 &
```

These entries are stored in the TrueNAS configuration, so they survive upgrades.

Manual start / stop:

```
/mnt/pool1/apps-data/lcd/venv/bin/python /mnt/pool1/apps-data/lcd/lcd-stats --config /mnt/pool1/apps-data/lcd/lcd.config
pkill -f lcd-stats
```

## Preview without the LCD

```
./venv/bin/python lcd-stats --demo --png /tmp/standard.png --page 0
./venv/bin/python lcd-stats --demo --png /tmp/details.png --page 1
```

`--demo` uses sample data, `--png` writes an image instead of drawing on the framebuffer and `--page` selects the standard (0) or details (1) screen.

## Requirements and notes

- The LCD must not be disabled on the kernel command line (`video=eDP-1:d` must not be present).
- Run it as root. `smartctl`, `zpool` and `zfs` are part of TrueNAS, and SMART is read with `-n standby`, so sleeping disks are not woken up.
- Drives are discovered automatically (`sd*` and `nvme*`). The letters are spaced out to fit, but the row is designed for about 12 to 16 drives.
- NVMe written data is calculated from "Data Units Written" (1 unit = 512,000 bytes). SATA SSD write counters are not read, because the attribute differs per vendor.
- The fan alert uses the first hwmon device with `fan1_input` and `pwm1`. A fan only counts as faulty when it is commanded to spin and reports almost no RPM.
- Pool usage and free space follow ZFS accounting, like the TrueNAS web UI: space reserved for fully provisioned zvols counts as used even before it is written, so the dial can show a higher percentage than `zpool list`. Sizes are shown in decimal units (TB, GB, MB), so they look about 7-10% higher than the GiB/TiB values in the UI.

## License

The upstream repository does not currently state a license. Please check with the original author before reusing or redistributing this code.
