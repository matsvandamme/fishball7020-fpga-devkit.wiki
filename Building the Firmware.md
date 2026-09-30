# Building the Firmware

## What you actually have to install

As of **v1.7** the answer changed, and most older write-ups about this board are
now wrong. Nothing from AMD is required to *rebuild* the firmware:

| | needed? | runs? |
|---|---|---|
| **Vivado 2022.2** | only to synthesise the bitstream — and not even installed if you use `--xsa` | no, with `--xsa` |
| **Vitis** | **no.** Nothing here uses it; the `xsct` path was deleted 2026-09-28 | no |
| `gcc-arm-none-eabi` + `libnewlib-arm-none-eabi` | yes — builds the boot loader | yes |
| `gcc-arm-linux-gnueabi` | yes — builds Linux and U-Boot | yes |
| `g++` + `libssl-dev` | yes — builds `bootgen` (~5 s) | yes |
| AMD's embeddedsw and bootgen | fetched and built by `./devkit setup` | yes |

> **`gnueabi`, not `gnueabihf`.** The hard-float package makes U-Boot fail with
> `unrecognized -march target: armv5` on a board that is ARMv7. The cause is
> three steps away: Ubuntu's hard-float compiler defaults to
> `-mfloat-abi=hard`, U-Boot probes `-march=armv7-a` which specifies no FPU,
> and `cc-option` falls through to `armv5`, which GCC 11 does not accept.
> Neither U-Boot nor the kernel uses floating point. `./devkit doctor` names this
> mistake specifically.

Full instructions: [building.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/building.md).

## The seven stages

```
[1/7] HDL           Vivado: synth -> impl -> bitstream -> hardware platform
[2/7] FSBL          from embeddedsw, with gcc-arm-none-eabi
[3/7] U-Boot        distro cross-compiler
[4/7] kernel        uImage + device tree
[5/7] root filesystem   Buildroot — the ONLY stage that still needs it
[6/7] uEnv.txt      generated from the just-built U-Boot
[7/7] packaging     bootgen combines FSBL + bitstream + U-Boot into BOOT.bin
```

`--hdl-only` reuses the kernel, U-Boot and rootfs: about 20 minutes instead of 70.

## Without Vivado at all

Given a hardware platform from a release, `--xsa` skips stage 1 entirely:

```bash
gh release download v1.7 -p system_top.xsa \
  --repo matsvandamme/fishball7020-fpga-devkit
./devkit build --xsa $PWD/system_top.xsa --hdl-only
```

**The modern target always works this way** — it never runs Vivado, and builds
its own `BOOT.bin` (FSBL, U-Boot and bootgen, the same sources as the factory
target) from the XSA you give it:

```bash
# run from: the repo root
./devkit setup --target modern
./devkit container build --target modern --xsa "$(./firmware-modern/fetch-pinned-xsa.sh)"
```

`fetch-pinned-xsa.sh` fetches the factory release XSA that
`firmware-modern/factory-xsa.pin` names (v1.7) and checks its sha256. From that XSA
the modern `BOOT.bin` reproduces v1.7's own: FSBL and bitstream byte-identical.

The factory path was re-run with `XILINX_DIR=/nonexistent`, no `$DISPLAY` and nothing
from AMD on `PATH`, and produced the same `BOOT.bin` a board had booted.
See [building-without-vivado.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/building-without-vivado.md).

## Two traps that cost hours

* **Delete the Vivado project before any HDL or coefficient change.**
  `build_hdl.tcl` reuses an existing `pluto.xpr` rather than re-running
  `system_bd.tcl`, so a changed block design is *silently ignored* and you flash
  the old bitstream.
  `rm -rf src/hdl/projects/pluto/pluto.{xpr,cache,gen,hw,ip_user_files,runs,sim,srcs,sdk}`
* **Simulate before you synthesise.** `./devkit sim` checks the custom HDL
  against a golden model in about a second. Synthesis takes 20 minutes and cannot
  tell you the logic computes the wrong thing.

## Is it reproducible?

Yes, to within the clock. A clean clone of the same commit reproduces
`BOOT.bin` to **5 bytes** — U-Boot's build timestamp — with the FSBL loadable
image and the bitstream **bit-identical**. The device tree recompiles
byte-for-byte identical to a factory unit's, which is a load-bearing provenance
claim: see [provenance.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/provenance.md).
