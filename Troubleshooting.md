# Troubleshooting

Indexed by symptom. Depth in [troubleshooting.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/troubleshooting.md).

## Build

**`unrecognized -march target: armv5` while building U-Boot by hand** with a
hard-float compiler. U-Boot tests `-march=armv7-a`, which a hard-float compiler
refuses (armv7-a names no FPU), and falls back to armv5. Pass
`CC="arm-linux-gnueabihf-gcc -mfloat-abi=soft"`; `./devkit build` does this for
you. On an older checkout, install `gcc-arm-linux-gnueabi` instead.

**`fatal error: gmp.h`** at stage 4 — `sudo apt install libgmp-dev libmpc-dev libmpfr-dev`.

**`src/embeddedsw is missing`** or `bootgen` missing — run `./devkit setup`.

**U-Boot host tools fail with conflicting `fdt32_t` types** — your host has
`libfdt-dev` and U-Boot searched the system headers first. Fixed by patch 0020;
re-run `./devkit setup`.

**Your HDL change did not take effect.** `build_hdl.tcl` reuses an existing
`pluto.xpr`. Delete the project first — see [[Building the Firmware]].

**`Channel closed` from `xsct`** — you are on an older checkout; the current
build does not use `xsct`.

## Board

**Cannot find the board.** Prefer `fishball.local` over an address. The
addresses live in **QSPI flash**, not on the SD card, so reflashing does not
reset them and the card's `uEnv.txt` is a decoy. See
[networking.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/networking.md).

**It boots slowly, or shuts down and never comes back (Debian).** Your root
filesystem predates the fix for a `systemd-logind` restart loop: current images
mask logind and cap stop jobs at 20 s, and boot in about 14 s. Rebuild the root
(`./devkit build --target modern --rootfs-only`) and rewrite the card. Why:
[debian-root-reference.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/debian-root-reference.md#shutdown-and-reboot).

**ssh works, but nothing can open the radio (Debian).** iiod was held back on
purpose: it `Requires=fishball-rf-quiesce`, so if the boot-time transmitter mute
could not be proven there is no SDR service at all. The network and USB console
still come up. `journalctl -b -u fishball-rf-quiesce -u iiod` on the board says
why; fix it, then `systemctl start iiod` (it re-runs the quiesce first and starts
only if it passes) or reboot. Never run `/usr/sbin/iiod` directly — that is the
one way around the check that says the transmitter is quiet.

**The radio ignores your settings.** On the factory firmware, look at
`/mnt/jffs2/autorun.sh`: QSPI flash, runs at every boot, survives reflashing,
appears in no source tree. On Debian nothing runs it; check
`systemctl list-units --failed` and the journal instead.

**Transmit is silent.** Four causes in order of likelihood: no gain was ever set
(it boots at −89.75 dB); the stream starved for 250 ms and the watchdog muted it;
`tx_disable` is latched; `tx_temp_limit` is armed below the die temperature.
`./devkit temps` shows the last two.

**`apt` cannot resolve anything.** The board has no default route unless it is
on a router — its USB link is a private /24 to your PC. Either plug in Ethernet,
or NAT for it from the host.

**Signature errors from `apt` (`Not live until …`).** The board's clock is
wrong. There is no RTC battery; `systemd-timesyncd` corrects it once there is a
route. Retry after a minute.

## Anything measured

**A pin read as an output returns what you wrote**, not what is there. A pin's
level alone never says who is driving it. See
[tx-gpio-bitmap.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/tx-gpio-bitmap.md).

**Compare spectra in absolute dBFS against a muted reference.** A normalised
spectrum can make silence look like a spray of components.
