# Release History

Two lines, in parallel. **v1.x is the factory target; v2.x is the modern one** —
the release workflow infers which from the tag.

| | | |
|---|---|---|
| [**v1.7**](https://github.com/matsvandamme/fishball7020-fpga-devkit/releases/tag/v1.7) | factory | The first release that needs **nothing from AMD** to rebuild: FSBL from embeddedsw, `bootgen` from AMD's Apache-2.0 source, kernel and U-Boot on the distro toolchain. Ships `system_top.xsa`. |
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
