# Transmitter Safety

**Read this before anything radiates.** The common variant of this board has a
**power amplifier**, which changes the arithmetic that most Pluto advice assumes.

## The numbers that matter

| | |
|---|---|
| Transmit power, flat out | about **+19 dBm** — the self-test's capped estimate, never metered |
| RX input rating | about **+2.5 dBm** |
| Minimum pad for a TX→RX loopback | **20 dB**, and measure through exactly 20 dB |
| Attenuation at boot | **−89.75 dB**, once the driver has probed. Before that, every power-on emits a few milliseconds from the chip's own calibration, on both ports |

A loopback without an attenuator destroys the receiver. Bigger pads than 20 dB
let the board's own TX→RX leakage into the result.

## What protects you, without configuration

| | |
|---|---|
| **Device-tree default** | `adi,tx-attenuation-mdB = 89750`, applied by `ad9361_setup()` before any userspace runs (after the power-on calibration burst) |
| **Boot quiesce** | `fishball-rf-quiesce` (Debian) / `tx_quiesce` in `S21misc` (Buildroot). On Debian, **iiod does not start unless it succeeded** — no proven mute, no SDR service |
| **Stream teardown** | patch 0004 returns the DAC to DDS when a buffer is torn down |
| **Starve mute** | `tx_starve_timeout_ms = 250` — if the program feeding a normal stream dies, TX mutes within 250 ms |
| **Gain not clobbered** | patch 0005 — an attenuation set before streaming survives the unmute |

The first two are independent layers: if the boot quiesce fails to run, the
board still reads −89.75 dB, because the device tree has already set it.

## What is off until you arm it

| | |
|---|---|
| `tx_temp_limit` | **0 = OFF.** Nothing refuses to transmit when the die is hot. |
| `tx_cyclic_timeout_ms` | **0 = OFF in the driver**: outliving its program is what a cyclic transmit is *for*. **The modern Debian root arms it at 60000 (60 s) at every boot**, from `fishball-rf-quiesce`. The factory Buildroot ramdisk does not, so there it stays off unless you set it after each boot |

To arm the thermal cutout (millidegrees, so 70 °C is 70000):

```bash
# run on the board
echo 70000 > /sys/bus/iio/devices/iio:device0/tx_temp_limit
```

Above it, requests to *lower* attenuation are refused and muting still works —
the failure direction is silence, never a stuck-on transmitter. It does **not**
survive a reboot.

## Checking the current state

```bash
# run on the board
D=/sys/bus/iio/devices/iio:device0
cat $D/out_voltage0_hardwaregain $D/out_voltage1_hardwaregain   # want -89.750000 dB
cat $D/tx_disable          # 1 = latched off
cat $D/tx_temp_limit       # 0 = thermal protection OFF
```

## The rule that is easy to get wrong

**Set TX attenuation *after* a buffer starts, then read it back.** With patch
0005, starting a stream restores a cached attenuation when the chip looks muted —
so writing −89.75 dB *before* opening a buffer guarantees nothing during it. The
one exception is a one-shot buffer, which has finished by then.

Depth: [transmitter-safety.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/transmitter-safety.md) ·
[measured-performance.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/measured-performance.md)
