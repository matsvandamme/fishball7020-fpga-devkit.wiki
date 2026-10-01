# Release History

Two lines, in parallel. **v1.x is the factory target; v2.x is the modern one** —
the release workflow infers which from the tag.

| | | |
|---|---|---|
| [**v1.7**](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v1.7) | factory | The first release that needs **nothing from AMD** to rebuild: FSBL from embeddedsw, `bootgen` from AMD's Apache-2.0 source, kernel and U-Boot on the distro toolchain. Ships `system_top.xsa`. |
| [**v2.2**](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v2.2) | modern | Same kernel and FPGA design (v1.7's) as v2.1. Either ARM compiler builds it; the Debian root builds from `./devkit` and is pinned (base image digest, snapshot.debian.org date) and checked in CI; documentation rewritten as quick starts and reference. |
| [v2.1](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v2.1) | modern | **Ships its own `BOOT.bin`**, built from v1.7's FPGA design (the pin in `firmware-modern/factory-xsa.pin`), so one download boots a blank card: `./devkit write-card --target modern --from DIR`. iiod fails closed on the boot TX mute; cyclic transmits bounded at 60 s. |
| [**v2.0**](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v2.0) | modern | Linux 6.12 LTS and a Debian 13 userspace. Its `debian-rootfs.tar.gz` was **replaced on 2026-09-28** — if you downloaded it before then, download it again; see the note on the release. |
| [v1.6](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v1.6) | factory | First release to carry `system_top.xsa`. |
| [v1.5](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v1.5) | factory | Both receivers survive decimation. |
| [v1.4](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v1.4) | factory | The USER LED follows the transmitter. |
| [v1.2](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v1.2) | factory | Sample-locked GPIO outputs. |
| [v1.1](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v1.1) | factory | Prebuilt firmware, TX safety, a board self-test. |
| [v1.0](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v1.0) | factory | First verified-working release. |

## What a release means here

Every published release was **booted on a board before it was published**.
For the factory target the workflow runs `./devkit verify --require-board`,
which md5-compares the card against the five files being published and fails if
the board was never contacted. A release whose artefacts were never booted is a
guess, and the gate exists to stop one being published.

`--require-board`, not `--board`: plain `verify --board` exits with the *build's*
verdict, so a board that is unreachable left that gate passing unconditionally.

For the modern target it sha256-compares every published boot file against
`/boot` on the running board, and checks both transmitters read −89.75 dB.

**Since v2.1, a modern release ships `BOOT.bin` too** (decided
2026-09-30, [#9](https://github.com/matsvandamme/fishball7020-fpga-devkit/issues/9)).
The modern target never runs Vivado, so its `BOOT.bin` is built from the XSA of
the factory release that
[`firmware-modern/factory-xsa.pin`](https://github.com/matsvandamme/fishball7020-fpga-devkit/blob/main/firmware-modern/factory-xsa.pin)
names — currently **v1.7** — and the workflow refuses any other: the XSA's hash
must match the pin *and* that release's own asset, and the bitstream inside
`BOOT.bin` must be byte-identical to it. So a v2.x carries **v1.7's FPGA design**,
which is older than what `main` builds, until the pin is moved to a newer factory
release. v2.0 has no `BOOT.bin`; take it from a v1.x release.

Because every file must match what the board booted, **cutting a v2.x means the
board runs the `BOOT.bin` built from the pin first** — v1.7's FPGA design, not
`main`'s newer one. A dry run
(`gh workflow run release.yml -f tag=main -f target=modern -f dry_run=true`)
refuses until then, and says how to rebuild. To write a card from a v2.x
download, unpack `debian-rootfs.tar.gz` to `firmware-modern/debian/rootfs.tar`,
then `sudo ./devkit write-card --target modern --from "$HOME/Downloads" /dev/sdX`,
which checks every boot file against the release's `SHA256SUMS` first.
