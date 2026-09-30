# Troubleshooting

Indexed by symptom. Depth in [troubleshooting.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/troubleshooting.md).

## Build

**`unrecognized -march target: armv5` while building U-Boot** — on an ARMv7
board. You installed `gcc-arm-linux-gnueabi**hf**`; this build wants
`gcc-arm-linux-gnueabi` (soft float). The hard-float compiler defaults to
`-mfloat-abi=hard`, U-Boot probes `-march=armv7-a` which has no FPU, and
`cc-option` falls through to `armv5`. `./devkit doctor` catches this by name.

**`fatal error: gmp.h`** at stage 4 — `sudo apt install libgmp-dev libmpc-dev libmpfr-dev`.

**`src/embeddedsw is missing`** or `bootgen` missing — run `./devkit setup`.

**U-Boot host tools fail with conflicting `fdt32_t` types** — your host has
`libfdt-dev` and U-Boot searched the system headers first. Fixed by patch 0020;
re-run `./devkit setup`.

**Your HDL change did not take effect.** `build_hdl.tcl` reuses an existing
`pluto.xpr`. Delete the project first — see [[Building the Firmware]].

**`Channel closed` from `xsct`** — not reachable any more; the xsct path was
deleted on 2026-09-28. If you see it you are on an older checkout.

## Board

**Cannot find the board.** Prefer `fishball.local` over an address. The
addresses live in **QSPI flash**, not on the SD card, so reflashing does not
reset them and the card's `uEnv.txt` is a decoy. See
[networking.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/networking.md).

**It boots slowly, or shuts down and never comes back.** A `systemd-logind`
restart loop. Fixed 2026-09-28 by masking logind plus
`system.conf.d/fishball.conf`. Measured: boot 75 s → 14 s, reboot ~29 min-and-dead
→ 41 s. If you have it, your rootfs predates the fix — rebuild it
(`firmware-modern/debian/build.sh`) and rewrite the card.

**ssh works, but nothing can open the radio (Debian).** iiod was held back on
purpose: it `Requires=fishball-rf-quiesce`, so if the boot-time transmitter mute
could not be proven there is no SDR service at all. The network and USB console
still come up. `journalctl -b -u fishball-rf-quiesce -u iiod` on the board says
why; fix it, then `systemctl start iiod` (it re-runs the quiesce first and starts
only if it passes) or reboot. Never run `/usr/sbin/iiod` directly — that is the
one way around the check that says the transmitter is quiet.

**The radio ignores your settings.** Look at `/mnt/jffs2/autorun.sh` — QSPI
flash, runs at every boot, survives reflashing, appears in no source tree.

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
spectrum once made silence look like "a spray of components".
