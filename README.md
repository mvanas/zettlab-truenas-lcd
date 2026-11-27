# Zettlab D6U front LCD dashboard for TrueNAS

A slightly altered version of the `lcd-stats` script from [henryxwong/zettlab-ubuntu](https://github.com/henryxwong/zettlab-ubuntu) so it works on **TrueNAS** (tested on TrueNAS 27.0.0-RC.1 on a Zettlab D6U).

**Credits go to [henryxwong](https://github.com/henryxwong)** for the original script, the reverse engineering of the front LCD (172x640 eDP panel, framebuffer layout, backlight) and the dashboard design. See his [front-lcd-control.md](https://github.com/henryxwong/zettlab-ubuntu/blob/main/front-lcd-control.md) for the hardware details. This repository only contains a small adaptation; all credit for the original work belongs to him.

## Changes compared to the original

- **Disk usage per ZFS pool.** The original adds up all mounted filesystems, which on TrueNAS counts the free space of every dataset again and gives wildly wrong totals. This version reads `zpool list` and shows one row per pool (name, free space, percent used, bar). Each pool is coloured on its own: amber from 75% and red from 90% used, so a small pool that is almost full is not hidden by a large pool with lots of free space. `boot-pool` is skipped and up to 3 pools are shown.
- **Lower refresh rate** to reduce load on the NAS: redraw every 10 s (was 5 s), SMART data every 15 minutes (was every 2 minutes). Pool usage is cached for 60 s.
- **Fans shown as percent** (PWM duty cycle) with the RPM underneath. The fan hwmon device is detected automatically (first hwmon with `fan1_input` and `pwm1`).
- **Fonts and paths** are relative to the script folder, so the whole thing can live on a pool. Inter is used if present in `fonts/`, otherwise DejaVu Sans.

## Install (keep it on a pool so it survives TrueNAS upgrades)

TrueNAS replaces the root filesystem on every update. Anything you put under `/usr`, `/etc` or install with `apt` is lost. Put everything on one of your pools instead, for example `/mnt/pool1/apps-data/lcd`:

```
mkdir -p /mnt/pool1/apps-data/lcd/fonts && cd /mnt/pool1/apps-data/lcd
curl -L -O https://raw.githubusercontent.com/mvanas/zettlab-truenas-lcd/main/lcd-stats
chmod +x lcd-stats

# Pillow in a virtualenv on the pool (python3.13-venv is needed once to create it)
apt install python3.13-venv
python3 -m venv venv
./venv/bin/pip install pillow

# optional: Inter font (otherwise DejaVu is used)
curl -L -o Inter-4.1.zip https://github.com/rsms/inter/releases/download/v4.1/Inter-4.1.zip
python3 -c "import zipfile; z=zipfile.ZipFile('Inter-4.1.zip'); [z.extract(n,'.') for n in z.namelist() if n.startswith('extras/otf/Inter-') and n.split('/')[-1] in ('Inter-Medium.otf','Inter-SemiBold.otf','Inter-Bold.otf','Inter-ExtraBold.otf')]"
cp extras/otf/Inter-*.otf fonts/

# test: draws one frame
./venv/bin/python lcd-stats --once
```

The `python3.13-venv` package from `apt` is removed by an upgrade, but the venv you already created on the pool stays. If a TrueNAS upgrade changes the system Python, delete `venv` and create it again.

## Start at boot

In the TrueNAS UI go to **System > Advanced > Init/Shutdown Scripts** and add two *Command* entries, type *Post Init*:

```
echo 96000 > /sys/class/backlight/intel_backlight/brightness
```
```
nohup /mnt/pool1/apps-data/lcd/venv/bin/python /mnt/pool1/apps-data/lcd/lcd-stats >/var/log/lcd.log 2>&1 &
```

These entries are stored in the TrueNAS configuration, so they survive upgrades.

Manual start / stop:

```
/mnt/pool1/apps-data/lcd/venv/bin/python /mnt/pool1/apps-data/lcd/lcd-stats
pkill -f lcd-stats
```

## Requirements and notes

- The LCD must not be disabled on the kernel command line (`video=eDP-1:d` must not be present).
- `smartctl` and `zpool` are part of TrueNAS. SMART is read with `-n standby`, so sleeping disks are not woken up.
- Drives are discovered automatically (`sd*` and `nvme*`), up to 12 cards.
- The IP shown is found by connecting a UDP socket towards `ROUTE_PROBE` (top of the script); change it if your network uses another range.
- Pool sizes come from `zpool list` (binary units, shown as TB/GB), so they can look about 10% higher than in the TrueNAS UI.

## License

The upstream repository does not currently state a license. Please check with the original author before reusing or redistributing this code.
