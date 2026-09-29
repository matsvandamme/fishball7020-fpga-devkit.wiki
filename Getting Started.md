# Getting Started

The first hour, in the order that avoids the expensive mistakes.

## 1. Find the board

It appears as a USB Ethernet gadget and as a mass-storage device. The address is
**192.168.2.1** over the USB link, and the name is **fishball.local** — prefer
the name, because the address moves once the board is on a router.

```bash
iio_attr -S                      # should list FISH Ball PlutoSDR Rev.A (Z7020-AD9361)
ping fishball.local
ssh root@fishball.local          # password: analog
```

If nothing appears, see [networking.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/networking.md) — the addresses
live in QSPI flash, **not** on the SD card, which is why reflashing does not
reset them and why the card's `uEnv.txt` is a decoy.

**Then stop typing that password.** You are about to type it a few hundred times:

```bash
./devkit ssh-key                 # from the repo root
ssh fishball
```

It makes a key used for **this board and nothing else**, installs it, and adds
an `ssh fishball` shorthand. The last step logs in with `BatchMode`, which cannot
fall back to a password, so a pass proves the key did the work.

Why a dedicated key: this board has a published root password and sits on
whatever network you put it on. Your everyday key opens your other machines; a
key used for one board can be deleted without consequence. Leave the password
enabled until key login is proven — this board has no working `systemctl reboot`
and no console without the FTDI cable, so locking yourself out means a card
reader. Full reasoning:
[networking.md#logging-in-without-a-password](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/networking.md#logging-in-without-a-password).

## 2. Find out what it is running — before believing anything about it

Two firmwares exist and they behave differently. Always establish which:

```bash
cat /proc/version                # 5.15 = factory Buildroot, 6.12 = modern Debian
test -f /etc/debian_version && echo Debian || echo Buildroot
```

See [[The Two Firmware Targets]].

## 3. Is it healthy?

```bash
# run from: the repo root, on your PC
./devkit selftest --ssh
```

Read-only, never transmits. It measures supply rails, both die temperatures, the
AD9361 interface eye, the internal digital loopback and the receiver, and tells
you whether the board is damaged rather than whether it enumerates. A healthy
board reports **23 passed, 0 failed**.

## 4. Three things not to do

* **Never flash with DFU.** It has no `BOOT.bin` target, so it can never deliver
  an HDL change, and on this board it has bricked units. Use `./devkit flash`.
* **Never loop TX to RX without at least 20 dB of attenuation.** The receiver
  input is rated to about **+2.5 dBm**; plan for about **+19 dBm** out. See
  [[Transmitter Safety]].
* **Do not trust a reading from a pin configured as an output.** It returns what
  you *wrote*, not what is there.

## 5. When the radio misbehaves, look at `/mnt/jffs2` first

896 KB of QSPI flash on the board, not on the SD card. `autorun.sh` there runs at
every boot, survives reflashing the card entirely, appears nowhere in the
firmware source, and can rewrite IIO attributes underneath a running program.
Three kernel rebuilds were once spent chasing a "firmware bug" that was a script
on this partition.

## Next

* [[Talking to the Board]] — the commands worth knowing
* [[Building the Firmware]] — when you want to change something
* [your-own-project.md](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/docs/your-own-project.md) — where your code should live
