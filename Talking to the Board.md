# Talking to the Board

Everything here was run against a live board.

## What am I talking to?

```bash
iio_attr -d                 # 4 devices
iio_info | head -40
```

```
iio:device0, ad9361-phy               the radio
iio:device1, xadc                     the Zynq's own ADC
iio:device2, cf-ad9361-dds-core-lpc   FPGA transmit core
iio:device3, cf-ad9361-lpc            FPGA receive core
```

The last two are **PL fabric IP** — they exist only because the FSBL loaded the
bitstream. Resolve devices **by name, never by index**; the numbering can move.

## Where the radio is tuned

```bash
iio_attr -c ad9361-phy altvoltage0 frequency    # RX LO
iio_attr -c ad9361-phy altvoltage1 frequency    # TX LO
iio_attr -c ad9361-phy voltage0 | grep -E 'rssi|hardwaregain|rf_bandwidth'
```

A live signal meter:

```bash
watch -n0.5 'iio_attr -c ad9361-phy voltage0 rssi'
```

## Die temperatures without any tooling

```bash
awk '{printf "%.1f C\n", ($1*503.975/4096)-273.15}' \
    /sys/bus/iio/devices/iio:device1/in_temp0_raw     # Zynq
iio_attr -c ad9361-phy temp0 input                    # AD9361, millidegrees
```

That `awk` line is the XADC transfer function from the datasheet. Or from your
PC: `./devkit temps`, which is live by default and keeps min, max and the
direction of travel.

## The clock tree in one line

```bash
iio_attr -d ad9361-phy tx_path_rates
# BBPLL:983040000 DAC:122880000 T2:122880000 T1:61440000 TF:30720000 TXSAMP:30720000
```

## Transmitter state

```bash
iio_attr -d ad9361-phy | grep -E 'tx_disable|tx_temp_limit'
cat /sys/bus/iio/devices/iio:device2/tx_dma_underflow_count
cat /sys/bus/iio/devices/iio:device2/tx_starve_timeout_ms
```

## What a sysfs file really is

`/sys` is not storage. Reading `out_voltage0_hardwaregain` calls into the
AD9361 driver, which reads a register over SPI and formats the answer as text.
The **size is always 4096** (one page) whatever the content, the timestamp is
when the driver created the entry, and the value changes under you. That is why
`cat` and `echo` are enough to drive a radio — and why anything else on the
board can change a setting underneath you.

## Housekeeping

```bash
systemd-analyze blame | head        # what costs boot time (Debian target)
journalctl -b -p warning            # this boot's warnings
systemctl list-units 'fishball-*'   # the five custom units
```

## Busybox vs Debian

On the **factory** target some habits do not transfer: no `pkill`, no full
`ps`, no `sftp` (dropbear provides `scp` only). On **Debian** they are all
there, and `apt install` works — but see [[Design Decisions]] on why libiio is
pinned.

More: [talking-to-the-board.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/.claude/skills/fishball7020-firmware/references/talking-to-the-board.md)
