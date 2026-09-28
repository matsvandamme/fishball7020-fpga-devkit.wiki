# The Two Firmware Targets

Both are maintained. They are not versions of each other.

| | [`firmware/`](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/firmware) — factory | [`firmware-modern/`](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/firmware-modern) — modern |
|---|---|---|
| kernel | **5.15.0**, the vendor's fork of a fork | **6.12.0 LTS**, Analog Devices `main` |
| device tree | 1003-line flat file, decompiled from the factory `.dtb` | **228-line overlay** on ADI's `zynq-pluto-sdr.dtsi` |
| userspace | Buildroot, busybox, **RAM disk** | **Debian 13 trixie armhf + systemd**, on ext4 |
| holds the bitstream | **yes** — the only source of `BOOT.bin` | no |
| release | [v1.7](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v1.7) | [v2.0](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v2.0) |

**Use `firmware-modern/` unless you specifically want the factory
reconstruction.** It is the recommended target.

## Why the factory target still exists

Three reasons, and none of them is nostalgia:

1. **It holds the only bitstream.** `firmware-modern/` has no FPGA build; its
   `BOOT.bin` comes from here.
2. **It is the boot fallback.** The card's `uEnv.txt` runs
   `sdboot_debian || run sdboot_ramdisk`. If the Debian `uImage` is missing or
   corrupt — the failure a bad card write actually causes — the Buildroot ramdisk
   brings the board up so you can fix it over the network instead of with a card
   reader. It does **not** catch a root filesystem that fails to mount; that
   happens long after U-Boot has handed over.
3. **Five of the 17 patches live in its rootfs**, including `tx_quiesce`, which
   mutes both transmitters before anything can stream.

## Why ADI's 6.12 and not mainline

Mainline does not carry the AD9361 driver, and that is the *smaller* half.
`IIO_BUFFER_BLOCK_FLAG_CYCLIC` is an ADI modification to **IIO core**. libiio
probes `BLOCK_FREE_IOCTL` to enable the high-speed path and falls back to
`read()/write()` **silently** without it — which would break `gpio-check`, the
self-test's loopback tone and every MCP transmit tool, with no error message.
Mainline would have been a functional regression dressed as an upgrade.

## Is the behaviour the same?

The IIO contract was diffed device-by-device, channel-by-channel. The whole
residual delta is **nine lines**, and all seven transmitter-safety attributes are
present reading their 5.15 values. One of those nine turned out to be 5.15 being
the broken one: four `label` attributes existed but always returned `-ENOSYS`.

## Which is on the board right now?

```bash
cat /proc/version
test -f /etc/debian_version && echo Debian || echo Buildroot
```

One thing genuinely differs and is the one place a hard-coded number breaks:
**the sysfs GPIO base moved** — 906 on 5.15, 512 on 6.12. The libgpiod line
number is 72 on both, because that is a property of the bitstream.
