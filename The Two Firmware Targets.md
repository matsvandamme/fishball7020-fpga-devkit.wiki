# The Two Firmware Targets

Both are maintained. They are not versions of each other.

| | [`firmware/`](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/firmware) — factory | [`firmware-modern/`](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/firmware-modern) — modern |
|---|---|---|
| kernel | **5.15.0**, the vendor's fork of a fork | **6.12.0 LTS**, Analog Devices `main` |
| device tree | 1003-line flat file, decompiled from the factory `.dtb` | **228-line overlay** on ADI's `zynq-pluto-sdr.dtsi` |
| userspace | Buildroot, busybox, **RAM disk** | **Debian 13 trixie armhf + systemd**, on ext4 |
| FPGA design | **built here**, from source, with Vivado | **imported** from an XSA — never runs Vivado |
| builds `BOOT.bin` | yes | **yes**, from the XSA you give it (since [#9](https://github.com/matsvandamme/fishball7020-fpga-devkit/issues/9)) |
| release | [v1.7](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v1.7) | [v2.1](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v2.1) |

**Use `firmware-modern/` unless you specifically want the factory
reconstruction.** It is the recommended target.

## One command set, a `--target` flag

`./devkit` drives both. **Factory is the default**; add `--target modern` to
`setup`, `build`, `verify`, `flash`, `doctor`, `status` and `write-card`:

```bash
# run from: the repo root
./devkit setup --target modern      # ~0.6 GB: ADI's kernel + U-Boot/FSBL sources, no Buildroot
./devkit container build --target modern --xsa "$(./firmware-modern/fetch-pinned-xsa.sh)"
./devkit verify --target modern     # BOOT.bin's partitions, read back out of it
./devkit flash --target modern --boot-only     # or --kernel-only, --dtb-only
```

`container` supplies an ARM cross-compiler; drop it if you have
`gcc-arm-linux-gnueabi` or `arm-linux-gnueabihf-gcc`. The Debian root is built
separately, on your PC: `./devkit build --target modern --rootfs-only`. **`--xsa` is required** — the XSA is the FPGA design,
and releases carry different ones, so there is no silent default.
`fetch-pinned-xsa.sh` downloads the one a modern release is built from (the factory
release named in `firmware-modern/factory-xsa.pin`, currently **v1.7**) and checks
its sha256. Given the same XSA, the modern `BOOT.bin` is the factory one rebuilt:
FSBL and bitstream byte-identical, U-Boot differing only in its build date.

## Why the factory target still exists

1. **It is where FPGA designs are made.** `firmware-modern/` builds its own
   `BOOT.bin`, but only from an XSA — a Vivado build here, or a factory release.
2. **It can be the boot fallback.** When the card also carries the Buildroot
   ramdisk (`write-card` adds it if a factory build exists), `uEnv.txt` runs
   `sdboot_debian || run sdboot_ramdisk`. If the Debian `uImage` is missing or
   corrupt, the ramdisk brings the board up so you can fix it over the network.
   It does **not** catch a root filesystem that fails to mount; that happens
   after U-Boot has handed over.
3. **It is the byte-for-byte factory reconstruction**, which the provenance
   claim rests on. Five of its 18 patches live in its root filesystem, including
   `tx_quiesce`, which mutes both transmitters at boot. (The Debian root has its
   own, `fishball-rf-quiesce`, and iiod does not start unless it succeeded.)

## Why ADI's 6.12 and not mainline

Mainline does not carry the AD9361 driver, and that is the *smaller* half.
`IIO_BUFFER_BLOCK_FLAG_CYCLIC` is an ADI modification to **IIO core**. libiio
probes `BLOCK_FREE_IOCTL` to enable the high-speed path and falls back to
`read()/write()` **silently** without it — which would break `gpio-check`, the
self-test's loopback tone and every MCP transmit tool, with no error message.

## Is the behaviour the same?

Yes, for everything a host tool uses. Diffing every IIO device, channel and
attribute between the two kernels leaves **nine lines**, and all seven
transmitter-safety attributes are present with their 5.15 values. Four of those
lines are `label` attributes that exist on 5.15 but always return `-ENOSYS`.
[modern-kernel.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/modern-kernel.md) has the list.

## Which is on the board right now?

```bash
# run on the board
cat /proc/version
test -f /etc/debian_version && echo Debian || echo Buildroot
```

One thing differs and is the one place a hard-coded number breaks:
**the sysfs GPIO base moved** — 906 on 5.15, 512 on 6.12. The libgpiod line
number is 72 on both, because that is a property of the bitstream.
