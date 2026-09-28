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

## What to rebuild when you change something

| changed | rebuild | flash |
|---|---|---|
| HDL / block design | `--hdl-only` | `BOOT.bin` |
| a kernel driver | the kernel alone (~2 min) | `uImage` |
| device tree | the dtb | `devicetree.dtb` |
| rootfs | Buildroot, or the Debian rootfs | `uramdisk.image.gz` / the ext4 root |

## Making a card from scratch

Two writers, for the two layouts:

```bash
# FACTORY: one FAT32 partition, boots the Buildroot ramdisk, self-contained
./tools/make-sd-card.sh /dev/sdX --dry-run
./tools/make-sd-card.sh /dev/sdX

# DEBIAN: vfat /boot + ext4 root
cd firmware-modern/debian && sudo ./write-card.sh /dev/sdX
```

Both refuse anything that is not a removable USB/MMC **whole disk**, refuse a
disk holding `/` or `/home`, refuse a mounted one, and make you type the device
name back. There is no `--force`.

`write-card.sh` additionally refuses a `rootfs.tar` older than `overlay/` and
names the files that would be missing — because a card written from a day-old tar
once shipped without the `systemd-logind` mask and booted in 75 s instead of 14 s
with nothing warning.

## Recovery

**A bad `BOOT.bin` removes the network route entirely** — it lives inside
`BOOT.bin`, so if the board will not boot, the only way in is a card reader.

That is why the safe way to try a new boot loader is a **second card**: write it,
swap it in, and if it does not come up, swap back. Nothing was written to the
card that works. Keeping a spare factory card made with `make-sd-card.sh` is
worth doing *before* you need it.

The **BOOT DIP switch** (next to `RST`) selects SD (`0 0`, the default), QSPI
(`1 0`) or JTAG (`1 1`).

Depth: [flashing.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/flashing.md) · [how-it-works.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/how-it-works.md)
