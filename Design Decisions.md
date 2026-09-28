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
toolchain. Only the first is Buildroot's job. Moving the second to
`gcc-arm-linux-gnueabi` removed stage `[1b/7]` and took Buildroot out of every
build except the rootfs.

It also fixed a reproducibility bug: Vivado's `settings64.sh` puts Vitis's
`gnu/` on `PATH`, so the FSBL was compiled by Xilinx's GCC 11.2 on a machine
that had Vitis and the distro's 10.3 on one that did not — same sources, two
binaries, silently. The FSBL build now strips Xilinx directories from `PATH`.

## Why Buildroot is still here

See [[The Two Firmware Targets]]. Short version: it holds the only bitstream, it
is the boot fallback, and five patches live in its rootfs including the
transmitter quiesce.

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

It recompiles byte-for-byte identical to the factory board's, which is a
load-bearing provenance claim. Patch 0008 (`gpio-line-names`) is the single
deliberate exception, kept as its own patch so dropping it restores the factory
`.dtb`.

## Why releases are gated on the board

A release whose artefacts were never booted is a guess. See [[Release History]].
