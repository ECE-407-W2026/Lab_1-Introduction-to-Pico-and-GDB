# Howto set up for gdb commandline debugging of RP2040 (Pico)

This HOWTO provides instructions to set up for gdb commandline use with the RP2040 processor, specifically as implemented by the Raspberry Pi Pico.

Where necessary, Linux, MacOS, and Windows specific instructions are identified.

We follow the [Raspberry Pi guide](https://pip-assets.raspberrypi.com/categories/610-raspberry-pi-pico/documents/RP-008276-DS-1-getting-started-with-pico.pdf?disposition=inline) on setting up a second Pico as a debug probe.

It's assumed that the `pico-sdk` and `picotool` have been installed and configured.

## Install the debugprobe

Follow instructions from https://github.com/raspberrypi/debugprobe

```
git clone https://github.com/raspberrypi/debugprobe
cd debugprobe/
git submodule update --init --recursive
mkdir build
cd build
# make sure PICO_SDK_PATH set
cmake -DDEBUG_ON_PICO=ON ..
make
```
Make sure the debug probe Pico has been plugged in and is in bootsel mode (hold the boot button down while powering on the Pico and confirm it shows up as a memory storage device)
```
cp debugprobe\_on\_pico.uf2 /Volumes/RPI-RP2/
```
LED should come on and stay on


gdb relies on the [Open On-Chip Debugger](https://openocd.org) (openocd).

## Install openocd

In a convenient place (.e.g, ~/Development) install and build openocd.

**_Note_* If openocd is installed using `sudo make install` it will overwrite or interfere with any other version you might have installed. You can choose not to install it and whenever it's needed, just invoke the executable from your build directory.

Below it's assumed we have a project directory named `Development`.

**Linux**

```
cd ~/Development
sudo apt install automake autoconf build-essential texinfo libtool libftdi-dev libusb-1.0-0-dev
git clone https://github.com/raspberrypi/openocd.git --branch picoprobe --depth=1 --no-single-branch
cd openocd
./bootstrap
./configure --enable-picoprobe ①
make -j4
sudo make install
```

**MacOS**

It's assumed you have Homebrew installed and configured.

```
cd ~/Development
brew install libtool automake libusb wget pkg-config gcc texinfo
git clone https://github.com/raspberrypi/openocd.git --branch picoprobe --depth=1
cd openocd
export PATH="/usr/local/opt/texinfo/bin:$PATH"
./bootstrap
./configure --enable-picoprobe --disable-werror
make -j4
sudo make install
```

It is likely you will run into a problem with a missing header file
`src/target/arm_disassembler.c:30:10: fatal error: 'capstone/capstone.h' file not found`

There is an issue in `src/target/arm_disassembler.c` and `src/target/a64_disassembler.c` with the include <capstone/capstone.h> not found.

Edit the files to change 
`#include <capstone/capstone.h>`
to
`#include <capstone.h>`
and `make -j4` again.

You may want to change the path permanently by modifying your `.bashrc` or `.zshrc`.

Check that openocd is working;

```
openocd --version
      

Open On-Chip Debugger 0.11.0-g4f2ae61 (2025-12-07-20:29)
Licensed under GNU GPL v2
For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html
```

## openocd server
With the pico as debug probe plugged into your computer, start the server.


```
sudo src/openocd -s tcl -f interface/cmsis-dap.cfg -f target/rp2040.cfg -c "adapter speed 5000"

Password: ****

Open On-Chip Debugger 0.11.0-g4f2ae61 (2025-12-07-20:29)
Licensed under GNU GPL v2
For bug reports, read
        http://openocd.org/doc/doxygen/bugs.html
Info : auto-selecting first available session transport "swd". To override use 'transport select <transport>'.
Info : Hardware thread awareness created
Info : Hardware thread awareness created
Info : RP2040 Flash Bank Command
adapter speed: 5000 kHz

Info : Listening on port 6666 for tcl connections
Info : Listening on port 4444 for telnet connections
Info : Using CMSIS-DAPv2 interface with VID:PID=0x2e8a:0x000c, serial=E6616407E3402B2D
Info : CMSIS-DAP: SWD Supported
Info : CMSIS-DAP: FW Version = 2.0.0
Info : CMSIS-DAP: Interface Initialised (SWD)
Info : SWCLK/TCK = 0 SWDIO/TMS = 0 TDI = 0 TDO = 0 nTRST = 0 nRESET = 0
Info : CMSIS-DAP: Interface ready
Info : clock speed 5000 kHz
Info : SWD DPIDR 0x0bc12477
Info : SWD DLPIDR 0x00000001
Info : SWD DPIDR 0x0bc12477
Info : SWD DLPIDR 0x10000001
Info : rp2040.core0: hardware has 4 breakpoints, 2 watchpoints
Info : rp2040.core1: hardware has 4 breakpoints, 2 watchpoints
Info : starting gdb server for rp2040.core0 on 3333
Info : Listening on port 3333 for gdb connections
```

## Build and Debug Blink

We use the blink example program to test gdb. First build a debug version of the program

```
cd <path>/blink
mkdir build
cd build
cmake -DCMAKE\_BUILD\_TYPE=Debug ..
make
```
We are ready to debug. Make sure the openocd server is running.

On MacOS
```
arm-none-eabi-gdb blink.elf
```

On Linux
```
gdb-multiarch blink.elf
```

Now we should be able to set up for debugging. The commands used are as follows,

```
target remote localhost:3333

load

monitor reset init

b main

continue

list
```

A session is show below.

```
GNU gdb (Arm GNU Toolchain 14.3.Rel1 (Build arm-14.174)) 15.2.90.20241229-git
Copyright (C) 2024 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "--host=aarch64-apple-darwin20.6.0 --target=arm-none-eabi".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<https://bugs.linaro.org/>.
Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.

For help, type "help".
Type "apropos word" to search for commands related to "word"...
/Users/knud/.gdbinit:2362: Error in sourced command file:
Scripting in the "Python" language is not supported in this copy of GDB.
Reading symbols from blink.elf...
(gdb) target remote localhost:3333
Remote debugging using localhost:3333
0x10000c10 in timer_time_reached (timer=0x40054000, t=32750394)
    at /Users/knud/.pico-sdk/sdk/2.1.1/src/rp2_common/hardware_timer/include/hardware/timer.h:323
323	    uint32_t hi = timer->timerawh;
(gdb) load
Loading section .boot2, size 0x100 lma 0x10000000
Loading section .text, size 0x35a8 lma 0x10000100
Loading section .rodata, size 0x874 lma 0x100036a8
Loading section .binary_info, size 0x1c lma 0x10003f1c
Loading section .data, size 0x1c8 lma 0x10003f38
Start address 0x100001e8, load size 16640
Transfer rate: 14 KB/sec, 3328 bytes/write.
(gdb) monitor reset init
target halted due to debug-request, current mode: Thread 
xPSR: 0xf1000000 pc: 0x000000ea msp: 0x20041f00
target halted due to debug-request, current mode: Thread 
xPSR: 0xf1000000 pc: 0x000000ea msp: 0x20041f00
(gdb) b main
Breakpoint 1 at 0x10000308: file /Users/knud/Development/RaspberryPi/pico/blink/blink.c, line 44.
Note: automatically using hardware breakpoints for read-only addresses.
(gdb) continue
Continuing.
target halted due to debug-request, current mode: Thread 
xPSR: 0x01000000 pc: 0x00000184 msp: 0x20041f00

Thread 1 hit Breakpoint 1, main () at /Users/knud/Development/RaspberryPi/pico/blink/blink.c:44
44	int main() {
(gdb) list
39	    // Ask the wifi "driver" to set the GPIO on or off
40	    cyw43_arch_gpio_put(CYW43_WL_GPIO_LED_PIN, led_on);
41	#endif
42	}
43	
44	int main() {
45	    int rc = pico_led_init();
46	    hard_assert(rc == PICO_OK);
47	    while (true) {
48	        pico_set_led(true);
(gdb) 
```

Now we can set a breakpoint at the `pico_set_led(true);` statement

```
(gdb) b blink.c:48
Breakpoint 2 at 0x10000312: file /Users/knud/Development/RaspberryPi/pico/blink/blink.c, line 48.
(gdb) 
```
If we `continue`, we see the LED flash once and we are at our breakpoint again.

```
(gdb) continue
Continuing.
target halted due to debug-request, current mode: Thread 
xPSR: 0x01000000 pc: 0x00000184 msp: 0x20041f00

Thread 1 hit Breakpoint 2, main () at /Users/knud/Development/RaspberryPi/pico/blink/blink.c:48
48	        pico_set_led(true);
(gdb) 
```