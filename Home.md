# Fishball7020 / PlutoSky devkit

The **PlutoSky R1** — also sold as **7020-SDR**, **Fishball7020**,
**PlutoSky_7020_AD936X_SDR** and **Fish-Wan**. A Zynq **XC7Z020** and an
**AD9361**, reverse-engineered far enough that every file on the SD card builds
from source — and your own logic
can sit *inside* the radio's datapath rather than beside it.

> **Is this your board?** `iio_attr -S` must say
> `FISH Ball PlutoSDR Rev.A (Z7020-AD9361)`. A Z7010, an AD9363 or another Rev
> uses different pins and will not work with this firmware unchanged.
>
> The R1 ships in more than one configuration. The distributor sells it *with*
> and *without* a power amplifier, and with an AD9361 **or** an AD9363. This
> firmware targets the **AD9361** variant, and every RF figure here assumes the
> **PA is fitted** — on a board without it, the transmit power numbers overstate
> what leaves the connector.

## What do you want to do?

| | |
|---|---|
| **I just unboxed it** | [[Getting Started]] — find it, check it is healthy, learn what not to do |
| **I want a working board without building anything** | [v1.7](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v1.7) (factory): copy five files onto a card · [the latest release](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/latest) (modern): write it with `./devkit write-card` · see [[Flashing and Recovery]] |
| **I want to change the kernel or a driver** | [[Building the Firmware]] · [kernel.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/kernel.md) |
| **I want to change the FPGA** | [block-design.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/block-design.md) · [Fabric School](https://matsvandamme.github.io/fishball7020-fpga-devkit/course/) |
| **I want to transmit** | **[[Transmitter Safety]] first** — this board has a power amplifier |
| **Something is broken** | [[Troubleshooting]] |
| **I do not know what these words mean** | [[Glossary]] |

## The four commands

```bash
# run from: the repo root
./devkit doctor     # can this machine build? answers in a second
./devkit setup      # fetch sources, embeddedsw and bootgen; apply patches
./devkit build      # seven stages, 45-90 min with Vivado
./devkit flash      # onto the running board, backed up and md5-verified
```

These act on the factory target; add `--target modern` for the recommended
modern one ([[The Two Firmware Targets]]). `./devkit verify --board` is the only
thing that proves the board runs what you built. **Never use DFU** — it cannot deliver an HDL change and has bricked units
here.

## What makes this different from the vendor firmware

* **Rebuilding needs nothing from AMD.** The boot loader is compiled from AMD's
  public [embeddedsw](https://github.com/Xilinx/embeddedsw) with an ordinary
  `gcc-arm-none-eabi`, and `bootgen` is built from AMD's Apache-2.0
  [source](https://github.com/Xilinx/bootgen). Vivado synthesises the bitstream
  and nothing else — and with a released `.xsa`, not even that.
* **A transmitter that comes up muted** and mutes itself within 250 ms if the
  program feeding it dies. It is not "off unless you are transmitting": every
  power-on emits a few milliseconds before any software runs. See
  [[Transmitter Safety]].
* **A current kernel** — Linux 6.12 LTS from Analog Devices, on Debian 13, in
  place of the vendor's 5.15 on a busybox ramdisk. See [[The Two Firmware Targets]].
* **A self-test that answers "is this board damaged?"** with measurements.
* **Four header pins that tick with the transmitted waveform** — the bits the
  12-bit DAC throws away, brought out to JP5. See [tx-gpio-bitmap.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/tx-gpio-bitmap.md).

## What one board measures

| | |
|---|---|
| Transmit power, flat out | about **+19 dBm** — the self-test's capped estimate, never metered |
| Image rejection, after a TX quad calibration | **44–60 dBc** |
| TX mute depth | at least **75 dB** — every reading hit the noise floor |
| Gain slopes (56 of them) | within **1.7%** of 1.000 dB/dB |
| FPGA, default build | 94/220 DSP48s, 12 521 LUTs, WNS **+0.215 ns** (both RX channels filtered; `STOCK_RX_FILTER=1` gives 72 and +0.205) |

Full data: [measured-performance.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/measured-performance.md).
