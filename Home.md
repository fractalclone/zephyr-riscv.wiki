# Zephyr port to riscv32 architecture
The Zephyr Project is a small, scalable real-time operating system for use on resource-constrained systems supporting multiple architectures.

RISC-V is an open-source instruction set architecture.

This repository provides a port of Zephyr for the riscv32 architecture. Following the zephyr architecture, the port has been splitted into
three parts:
- riscv32 architecture support
- riscv32-based SOC support
- riscv32 board support

riscv32 architecture support is a generic riscv port for handling boot, interrupts/exceptions/fault and context-switching.

The riscv32-based SOC support accounts for SOC-specific:
- system layout
- interrupt handling
- bit manipulation operations
- atomic operations
- peripheral/bus support, such as, timer,  uart, gpio, i2c, spi, etc

The riscv32 board support characterizes the configuration of a given riscv32-based SOC for a particular board. For example,
`zedboard_pulpino` is a configuration of the `pulpino-soc` for the `zedboard`.

`zephyr-riscv` currently handles the following SOCs:
- riscv32-qemu, supporting the sifive machine model
- pulpino

The riscv32 port has been pushed for review to the Zephyr Project repository at https://gerrit.zephyrproject.org

## Compiling `zephyr-riscv` for the `qemu_riscv32` board
Requirements:
- latest `riscv-gnu-toolchain` compiled for riscv32 
- latest `riscv-qemu` supporting the sifive machine model

### Getting and compiling the `riscv-gnu-toolchain`
```sh
$ git clone --recursive https://github.com/riscv/riscv-gnu-toolchain
$ cd riscv-gnu-toolchain
$ ./configure --prefix=/opt/riscv --with-xlen=32 --with-arch=RV32IMAFD
$ sudo make -j
```
After compilation, the `riscv-gnu-toolchain` shall be found at `/opt/riscv`

### Getting and compiling `riscv-qemu`
```sh
$ git clone https://github.com/riscv/riscv-qemu
$ cd riscv-qemu
$ git submodule update --init pixman
$ ./configure --target-list=riscv64-softmmu,riscv32-softmmu --prefix=/opt/riscv
$ make -j
$ sudo make install
```
After compilation, `qemu-system-riscv32` shall be found at `/opt/riscv/bin`

### Get `zephyr-riscv` and compile a sample app for the `qemu_riscv32` board
Gettting the `zephyr-riscv` sources
```sh
$ git clone https://github.com/fractalclone/zephyr-riscv.git
$ cd zephyr-riscv
```
Within the `zephyr-riscv` directory, setup the zephyr environment variables as follows:
```sh
$ source zephyr-env.sh
```
Configure zephyr to use the `riscv-gnu-toolchain` by exporting the following environment variables:
```sh
$ export RISCV32_TOOLCHAIN_PATH=/opt/riscv
$ export ZEPHYR_GCC_VARIANT=riscv32
```
Compile the `philosophers` sample app for the `qemu_riscv32` board as follows:
```sh
$ cd samples/philosophers
$ make BOARD=qemu_riscv32
```
Once compiled, the `zephyr.elf` file shall be found at `samples/philosophers/outdir/qemu_riscv32/zephyr.elf`

### Running 'zephyr.elf' within `qemu-system-riscv32`
Within the `philosophers` directory:
```sh
$ /opt/riscv/bin/qemu-system-riscv32 -kernel outdir/qemu_riscv32/zephyr.elf -m 32 -machine sifive -nographic
```

To exit qemu, press `Ctrl-a x`
