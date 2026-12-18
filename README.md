# Embedded Computer Systems 2024 — ETFBL Project Report

## Assignment

**Topic 5**

Provide support for controlling an FM radio receiver (FM Click add-on board featuring the Si4703 integrated circuit). Develop a simple command-line application that allows the user to control the radio receiver.

## System Configuration

For this project, the manual approach to configuring the embedded system, covered in laboratory exercises [1](https://github.com/etf-unibl/urs-2025/blob/main/lab-01/lab-01.md), [4](https://github.com/etf-unibl/urs-2025/blob/main/lab-04/lab-04.md), [5](https://github.com/etf-unibl/urs-2025/blob/main/lab-05/lab-05.md), and [6](https://github.com/etf-unibl/urs-2025/blob/main/lab-06/lab-06.md), was used.

## Additional Configuration

The `de1-soc-handoff.patch` patch was applied by navigating to the U-Boot directory and executing the following command:

```bash
git apply de1-soc-handoff.patch
```

The variables from `boot-env.txt` were added manually using the `setenv`, `editenv`, and `saveenv` commands.

The `socfpga.rbf` file must be copied to the FAT32 partition of the SD card.

Since the Si470x driver uses interrupts, the following node must be added to the device tree:

```dts
gpio_fpga: gpio@ff200000 {
    interrupt-parent = <&intc>;
    compatible = "altr,pio-1.0";
    reg = <0xff200000 0x10>;
    interrupts = <0 40 3>;
    altr,ngpio = <16>;
    altr,interrupt-type = <IRQ_TYPE_EDGE_FALLING>;
    #gpio-cells = <2>;
    gpio-controller;
    #interrupt-cells = <2>;
    interrupt-controller;
};
```

## Adding the Driver

In the kernel configuration, navigate to **Device Drivers** and enable **Multimedia Support**.

Then, under Multimedia Support, enable:

- Media core support → Video4Linux core
- Media drivers → Radio adapters → Silicon Labs Si470x FM Radio Receiver support (including Silicon Labs Si470x FM Radio Receiver support with I2C).

## Device Tree

An example device tree configuration for the device can be found in the Linux source tree under `Documentation/devicetree/bindings/media/i2c/si470x.txt`.

The I2C address must be changed to `0x10`, and the appropriate GPIO pins must be configured.

```dts
&i2c2 {
    status = "okay";

    si4703@10 {
        compatible = "silabs,si470x";
        reg = <0x10>;

        interrupt-parent = <&gpio_fpga>;
        interrupts = <0 IRQ_TYPE_EDGE_FALLING>;
        reset-gpios = <&gpio_fpga 1 GPIO_ACTIVE_HIGH>;
    };
};
```

Connect GPIO0 to the GP2 pin of the FM Click board and GPIO1 to its RST pin.

## v4l-utils

The device can be controlled using the tools provided by `v4l-utils`.

The tools were cross-compiled using the following commands:

```bash
cd v4l-utils-1.24.1/
./bootstrap.sh
export PKG_CONFIG_LIBDIR=$SYSROOT/usr/lib/pkgconfig
CC=arm-linux-gcc PKG_CONFIG="pkg-config --static" LDFLAGS="--static -static" ./configure --host=arm-linux --prefix=/usr --disable-shared
make
make install DESTDIR=~/rootfs
```

## Running the Application

After powering on the board, if the driver was built as a kernel module, it can be loaded using:

```bash
modprobe i2c:si470x
```

The following output should appear:

```text
[   11.750068] mc: Linux media interface: v0.10
[   11.861615] videodev: Linux video capture interface: v2.00
[   12.017001] si470x 1-0010: DeviceID=0x1242 ChipID=0x1200
[   12.022306] si470x 1-0010: This driver is known to work with firmware version 12, but the device has firmware version 0.
[   12.022306] If you have some trouble using this driver, please report to V4L ML at linux-media@vger.kernel.org
```

The device should now appear as `/dev/radio0`.

To test the device, execute:

```bash
v4l2-ctl -d /dev/radio0 --set-ctrl=volume=10,mute=0 --set-freq=95.21 --all
```

However, the following error occurs:

```text
[  940.095821] video4linux radio0: tune does not complete
[  940.100955] video4linux radio0: tune timed out after 3000 ms
```

## Problem

It turns out that the tune command never completes when interrupts are enabled on the device (STCIEN bit).

Examples of similar issues reported online:

https://community.nxp.com/t5/i-MX-Processors/V4L2-radio-tuner-si4702/m-p/1233619

https://community.silabs.com/s/question/0D51M00007xeOkHSAU/si4703-cannot-enable-stc-seek-tunecomplete-interrupt?language=it

## Solution

Using interrupts for communication with the device is not necessary; polling can be used instead.

For this purpose, the following library was used:

https://github.com/cmumford/si470x

The RST pin is now connected directly to an additional 3.3V pin to power on the FM Click board.

## Compiling the Library

```bash
cd si470x
mkdir -p build && cd build
cmake .. -DCMAKE_C_COMPILER=$HOME/x-tools/arm-etfbl-linux-gnueabihf/bin/arm-linux-gcc
cmake -DCMAKE_BUILD_TYPE=Release .. && cmake --build .
```

## Compiling the Example

The library author also provided usage examples.

One of the examples (`si470x_examples-master/example/unix/rdsdisplay.cc`) was adapted for this project.

It is compiled in a similar way:

```bash
cd si470x_examples-master
mkdir -p build && cd build
cmake .. -DCMAKE_C_COMPILER=$HOME/x-tools/arm-etfbl-linux-gnueabihf/bin/arm-linux-gcc
cmake -DCMAKE_BUILD_TYPE=Release .. && cmake --build .
```

The library in the `rds` directory must also be compiled beforehand in the same way.

Next, copy the `rdsdisplay` executable to the board.

## Running the Application

Running the application with `./rdsdisplay` displays the following menu:

```text
[t] Tune to given frequency
[u] Seek up
[d] Seek down
[v] Volume control
[q] Quit
```

The application automatically tunes to the 94.4 MHz radio station on startup.
