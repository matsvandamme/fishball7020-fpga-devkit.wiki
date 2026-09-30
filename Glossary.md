# Glossary

Jargon this project cannot avoid, defined once.

| term | what it means here |
|---|---|
| **Zynq** | The chip. Two ARM Cortex-A9 cores (**the PS**, processing system) and an FPGA (**the PL**, programmable logic) on one die. |
| **PS / PL** | Processing System / Programmable Logic — the CPU half and the FPGA half. |
| **AD9361** | The radio transceiver. Two receive and two transmit chains, 70 MHz–6 GHz. |
| **FSBL** | First Stage Boot Loader. ~90 KB, the first code the ARM cores run. Its job is to wake the DDR memory and load the next thing. Nothing else can run before memory works. |
| **U-Boot** | Loads Linux from the SD card and hands over. |
| **BOOT.bin** | One file containing FSBL + bitstream + U-Boot. What the Zynq's BootROM reads first. |
| **bitstream** | The compiled FPGA design (`system_top.bit`), loaded into the PL by the FSBL. |
| **XSA** | Hardware platform — a zip holding the bitstream plus the board-specific processor setup (`ps7_init.c`). Given one, you can build firmware without running Vivado — the modern target always does (`--xsa`). |
| **ps7_init.c** | Board-specific DDR and clock setup, generated from the FPGA design. The FSBL compiles it. Not the same as `ps7_init_gpl.c`, which is U-Boot's twin. |
| **embeddedsw** | AMD's public source for the FSBL and its drivers (MIT). Replaced Vitis here in September 2026. |
| **bootgen** | Packages FSBL + bitstream + U-Boot into `BOOT.bin`. Built from AMD's Apache-2.0 source. |
| **BSP** | Board Support Package — the drivers the FSBL needs to talk to the UART, SD controller and so on. |
| **cross-compiler** | A compiler that runs on your PC but produces code for another processor. `gcc-arm-none-eabi` targets the bare-metal FSBL; `gcc-arm-linux-gnueabi` (or `arm-linux-gnueabihf-gcc`) targets Linux and U-Boot. |
| **IIO** | Industrial I/O — the Linux subsystem for ADCs, DACs and sensors. The AD9361 and the FPGA's capture/playback blocks all appear here. |
| **iiod** | The daemon that serves IIO over the network, on TCP 30431. Every host tool talks to it. |
| **sysfs** | `/sys` — a filesystem that is really a driver interface. Reading a file calls into the kernel; the size and timestamp are meaningless. |
| **ENSM** | Enable State Machine — the AD9361's operating state (`fdd`, `sleep`, …). |
| **DDS** | Direct Digital Synthesis — the FPGA tone generator the DAC falls back to when no stream is running. |
| **Buildroot** | Builds the factory root filesystem. Since September 2026 that is *all* it does here. |
| **defconfig** | A saved set of kernel or Buildroot build options. |
| **WNS** | Worst Negative Slack — the timing margin on the critical path. Positive is good. |
| **dBFS / dBc / dBm** | Relative to full scale / relative to the carrier / absolute power in milliwatts. |
