# Welcome to U-Boot for the CompuLab i.MX6UL SOM!

This Wiki page will provide some basic information about U-Boot
for the CompuLab i.MX6 UltraLite System-on-Module. For more information
about the module itself, please visit the
[CompuLab product side](http://www.compulab.co.il/products/computer-on-modules/cl-som-imx6ul-freescale-imx6-ultralite-system-on-module/).

## Toolchain for i.MX6

There are a number of different toolchains available for i.MX6.
For bare metal code, such as U-Boot is, you can use a GCC toolchain
without a specific dependence to a tailored user space. I prefere
the latest Linaro cross toolchain for Linux ABI as released by the
[Linaro Toolchain Working Group](https://wiki.linaro.org/WorkingGroups/ToolChain)

Pre-built versions that run on generic Linux or Windows are available at
http://releases.linaro.org/components/toolchain/binaries/.
Ubuntu 10.10 (Maverick) and later include pre-built versions of the toolchain.
Try running:

    sudo apt-get install gcc-arm-linux-gnueabi


## Compiling latest U-Boot for CL-SOM-iMX6UL

This is probably old-hat to most readers, but here are the steps to get and
compile the latest U-Boot for CL-SOM-iMX6UL.

    git clone git@github.com:lipro-compulab/cl-som-imx6ul-u-boot.git
    cd cl-som-imx6ul-u-boot
    git checkout -b production origin/cl-som-imx6ul-2015.10

    export ARCH=arm
    export CROSS_COMPILE=arm-linux-gnueabi-

    make cl_som_imx6ul_defconfig
    make u-boot-with-spl-cl.imx

In English, these steps are:

* Clone the U-Boot sources from
  https://github.com/lipro-compulab/cl-som-imx6ul-u-boot
* Check out the production branch, and ...
* Set your `PATH` and `CROSS_COMPILE` environment variables to point at your
  cross compiler, and the `ARCH` variable to arm, and ...
* Choose the proper configuration for your board, and ...
* Compile

The output is the file `u-boot.imx` as discussed later ...
