# Design Decisions

Why things are the way they are — the questions that otherwise get re-litigated.

## Why the FSBL is built from embeddedsw, not Vitis

`xsct` is deprecated, and it was the last hard AMD software dependency — the
reason [building-without-vivado.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/building-without-vivado.md) used to
say *"this skips Vivado, it does not skip Vitis"*, and the reason the container
carried Xvfb, GTK3, WebKit and the SWT stack.

The sources `xsct` instantiates **are** AMD's public embeddedsw: 23 of 27 files
matched byte-for-byte. The real work was the 21 *generated* files that describe
this specific hardware design, which are committed under `firmware/fsbl/generated/`
with a semantic staleness check (`hwcheck.py`) rather than a hash — the XSA
carries a `TIMESTAMP` that changes on every Vivado run.

Given Vitis's own compiler, the result is **byte-identical**. A board has booted
the distro-toolchain build.

## Why bootgen is built from source

It was the last AMD *binary*, and the only reason Vivado had to be installed for
an `--xsa` build that never ran it. AMD publishes it under Apache-2.0 and it
builds in about five seconds. It is used **always**, not only when Vivado is
absent — picking whichever `bootgen` happens to be present would make the output
depend on what else is installed.

## Why the kernel toolchain is the distro's

Buildroot supplied two things: the root filesystem and a prebuilt Linaro 7.3
toolchain. Only the first is Buildroot's job. With the distro's ARM Linux
compiler (`gcc-arm-linux-gnueabi` or `arm-linux-gnueabihf-gcc`) building U-Boot
and the kernel, Buildroot is needed only for the factory root filesystem.

The FSBL build strips every Xilinx directory from `PATH`. Vivado's
`settings64.sh` puts Vitis's own GCC there, and otherwise the same sources would
compile differently depending on whether Vitis is installed.

## Why Buildroot is still here

See [[The Two Firmware Targets]]. Short version: the factory target is where the
FPGA design is built, it is the byte-for-byte factory reconstruction, and its
ramdisk can be the boot fallback on a Debian card.

## Why libiio is pinned on the Debian target

`iiod` is the daemon every host tool talks to, and libiio probes
`BLOCK_FREE_IOCTL` to decide whether the high-speed cyclic path is available —
falling back to `read()/write()` **silently** when it is not. An `apt upgrade`
could therefore break every transmit tool with no error message. Pinned at
`0.26-2` via `Package: src:libiio`, in the overlay rather than as a dpkg hold so
a rebuilt card carries it. This also blocks security updates for libiio, which is
the right trade on a board whose network is a USB cable and the wrong one for
anything internet-facing.

## Why the device tree is not casually changed

On the factory target it recompiles byte-for-byte identical to the factory
board's, which the provenance claim rests on. Patches 0008 (`gpio-line-names`)
and 0011 (probe-time attenuation) are the two exceptions, each kept as its own
patch so dropping them restores the factory `.dtb`.

## Why releases are gated on the board

A release whose artefacts were never booted is a guess. See [[Release History]].
