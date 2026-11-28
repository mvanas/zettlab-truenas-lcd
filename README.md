# Zettlab D6U front LCD dashboard for TrueNAS

A reworked version of the `lcd-stats` script from [henryxwong/zettlab-ubuntu](https://github.com/henryxwong/zettlab-ubuntu) for **TrueNAS** (tested on TrueNAS 27.0.0-RC.1 on a Zettlab D6U).

**Credits go to [henryxwong](https://github.com/henryxwong)** for the original script, the reverse engineering of the front LCD (172x640 eDP panel, framebuffer layout, backlight) and the original dashboard. See his [front-lcd-control.md](https://github.com/henryxwong/zettlab-ubuntu/blob/main/front-lcd-control.md) for the hardware details. This repository contains an adaptation with a new layout; all credit for the original work belongs to him.

## Layout

The screen is drawn as a 640x172 landscape canvas and rotated for the panel.

- **Header:** hostname, a red fan pill (for example `FAN D2`) that only appears when a fan has a problem, the clock, the link speed, two small port icons (green = link up, red = down) and the main IP address.
- **Pools:** one dial per ZFS pool (up to 4, `boot-pool` is skipped) with the percentage used in the centre. The ring is green, amber from 75% and red from 90% used. If a pool is not `ONLINE`, a red outer ring appears and the health state (for example `DEGRADED`) replaces the pool name.
- **CPU and memory:** two horizontal bars that fade from green through yellow to red as they fill. The CPU temperature sits next to the label.
- **Disks:** one letter per drive along the bottom: `A`, `B`, ... for SATA disks (`sda`, `sdb`, ...) and `0`, `1`, `2` for NVMe drives. Green means healthy, amber means a warning, red means failing, grey means unknown (for example a sleeping disk that has not been read yet).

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
| NVMe percentage used | at or above `nvme_wear_warn` | - |
| NVMe media and data integrity errors | value above 0 | value increased since the previous reading |

"Increased" means higher than at the previous SMART reading since the script started, so a counter that was already non-zero at startup shows amber first.

Pool errors per disk are not shown. TrueNAS lists pool members by partition ID, which cannot be mapped to `sda`/`nvme0` reliably, so pool health is shown on the pool dial instead.

## Changes compared to the original

- **New layout** as described above (dials, bars, drive letters, network and fan status).
- **Disk usage per ZFS pool.** The original adds up all mounted filesystems, which on TrueNAS counts the free space of every dataset again and gives wildly wrong totals. This version reads `zpool list`, so each pool has its own dial and health state.
- **SMART based drive status** for SATA and NVMe, not only temperature.
- **Network status** for the two onboard ports. The ports are read from the bond (`bond0` by default) and fall back to the first two physical interfaces.
- **Thresholds in a config file** (`/etc/lcd.config` or any path with `--config`).
- **Lower refresh rate** to reduce load on the NAS: redraw every 10 s, SMART data every 15 minutes, pool usage cached for 60 s.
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

Thresholds are read from a simple `key=value` file. The default location is `/etc/lcd.config`, but TrueNAS wipes `/etc` on upgrades, so keep the file on the pool and pass it with `--config`. Missing keys or a missing file fall back to the defaults below. Edit the file and send `SIGHUP` (`pkill -HUP -f lcd-stats`) to reload it without restarting.

| Key | Default | Meaning |
|---|---|---|
| `cpu_warn`, `cpu_crit` | 85, 95 | CPU temperature (C) for amber and red |
| `nvme_warn`, `nvme_crit` | 60, 72 | NVMe temperature (C) |
| `hdd_warn`, `hdd_crit` | 47, 55 | SATA disk temperature (C) |
| `pool_warn_pct`, `pool_crit_pct` | 75, 90 | Pool usage (%) for amber and red |
| `nvme_wear_warn` | 80 | NVMe percentage used for amber |
| `fan_min_rpm` | 200 | A fan that is commanded to spin below this RPM raises the fan alert |
| `fans_ignore` | empty | Comma separated fan names to ignore (`D1`, `D2`, `CPU`) |
| `interval` | 10 | Seconds between redraws |
| `smart_every` | 90 | Redraws between SMART reads (90 x 10 s = 15 min) |
| `route_probe` | 192.168.1.10 | Address used to find the local IP; change it if your network uses another range |
| `bond` | bond0 | Bond interface whose member ports are shown |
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
./venv/bin/python lcd-stats --demo --png /tmp/preview.png
```

`--demo` uses sample data and `--png` writes an image instead of drawing on the framebuffer.

## Requirements and notes

- The LCD must not be disabled on the kernel command line (`video=eDP-1:d` must not be present).
- Run it as root. `smartctl` and `zpool` are part of TrueNAS, and SMART is read with `-n standby`, so sleeping disks are not woken up.
- Drives are discovered automatically (`sd*` and `nvme*`). The letters are spaced out to fit, but the row is designed for about 12 to 16 drives.
- The fan alert uses the first hwmon device with `fan1_input` and `pwm1`. A fan only counts as faulty when it is commanded to spin and reports almost no RPM.
- Pool sizes come from `zpool list` (binary units), so percentages can differ slightly from the TrueNAS UI.

## License

The upstream repository does not currently state a license. Please check with the original author before reusing or redistributing this code.
