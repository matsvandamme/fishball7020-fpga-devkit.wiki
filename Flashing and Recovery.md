# Flashing and Recovery

## The rule

**Flash with `./devkit flash`. Never DFU.** DFU has no `BOOT.bin` target, so it
can never deliver an HDL change, and on this board it has bricked units.

`./devkit flash` mounts `/dev/mmcblk0p1` on the running board, backs the card up
to `firmware/.flash-backups/<stamp>/`, md5-verifies each copy **before** swapping
it in, keeps the old files as `*.prev`, unmounts cleanly, reboots, and reports
success only once `/proc/uptime` has reset and the md5s match.

| flag | when |
|---|---|
| `--boot-only` | an HDL or bitstream change |
| `--kernel-only` | a driver or kernel change — fast, and recoverable over the network |
| `--dtb-only` | a device-tree patch |
| `--rootfs-only` | the RAM disk |
| `--all` | a release |

**Modern target:** add `--target modern` and it flashes
`firmware-modern/output/` instead (`--boot-only`, `--kernel-only`, `--dtb-only`).
`--all` and `--rootfs-only` are refused there: the Debian root is the card's second
partition, not a file on `/boot` — use `write-card` for that.
## What to rebuild when you change something

| changed | rebuild | flash |
|---|---|---|
| HDL / block design | `--hdl-only` (factory), or `./devkit build --target modern --boot-only --xsa FILE` | `BOOT.bin` |
| a kernel driver | the kernel alone (~2 min) | `uImage` |
| device tree | the dtb | `devicetree.dtb` |
| rootfs | Buildroot (`./devkit build`), or the Debian root (`./devkit build --target modern --rootfs-only`) | `uramdisk.image.gz` with `flash --rootfs-only` / the ext4 root with `write-card` |

## Making a card from scratch

Two writers, for the two layouts:

```bash
# run from: the repo root
# FACTORY: one FAT32 partition, boots the Buildroot ramdisk, self-contained
./tools/make-sd-card.sh /dev/sdX --dry-run
./tools/make-sd-card.sh /dev/sdX

# DEBIAN: vfat /boot + ext4 root
./devkit write-card --target modern --dry-run /dev/sdX   # the device checks, nothing written
sudo ./devkit write-card --target modern /dev/sdX
sudo ./devkit write-card --target modern --image card.img  # a NEW image file, for testing
sudo ./devkit write-card --target modern --from "$HOME/Downloads" /dev/sdX  # a downloaded release
```

Both refuse anything that is not a removable **whole disk** and make you type the
device name back. There is no `--force`. `make-sd-card.sh` also refuses a disk
holding `/` or `/home`; `write-card` unmounts the card's partitions and refuses if
any is still mounted or in use as swap.

`write-card` writes the modern build's `BOOT.bin` (or `BOOT_BIN=/path` if you set
it) and nothing else — it checks the file is a bootable `BOOT.bin` first, and warns
if its FPGA bitstream differs from the card you are overwriting.

`write-card` also refuses a `rootfs.tar` older than `firmware-modern/debian/overlay/`
and names the files that would be missing: a stale root silently drops fixes that
are in the overlay.

## Recovery

**A bad `BOOT.bin` removes the network route entirely** — it lives inside
`BOOT.bin`, so if the board will not boot, the only way in is a card reader.

So the safe way to try a new boot loader is a **second card**: write it, swap it
in, and if it does not come up, swap back. Make a spare factory card with
`make-sd-card.sh` before you need it.

The **BOOT DIP switch** (next to `RST`) selects SD (`0 0`, the default), QSPI
(`1 0`) or JTAG (`1 1`).

Depth: [flashing.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/flashing.md) · [how-it-works.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/how-it-works.md)
