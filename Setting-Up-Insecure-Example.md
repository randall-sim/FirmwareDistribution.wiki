from [This Video](https://www.youtube.com/watch?v=jNR9Q5Rl4yQ)

## Step 1: Compile Firmware

```shell
cd firmware
make

# CD into the firmware and run the make command
# compiled firmware will be in firmware/gcc/main.bin
```

## Step 2: Build Bootloader

```shell
cd tools
python3 ./bl_build.py

# compiles bootloader and bundles firmware
# compiled bootloader is in tools/gcc/main.axf
# axf files = things that are compiled by ARM
```

## Step 3: Run + connect to the Bootloader

```shell
cd tools
python3 ./bl_emulate.py
```

Create 3 more terminals and connect to the bootloaders with netcat (nc) with 
-U flag (indicates that it is connecting to a domain socket)
A domain socket is just a UART

UART0 (Press space and enter to send a reset command (zero byte))
```shell
nc -U /embsec/UART0
```
UART1 (Insecure example: U for update, B for booting existing firmware)
```shell
nc -U /embsec/UART1
```
UART2 - for debug
```shell
nc -U /embsec/UART2
```

## Step 4: Send secure firmware with fw_protect and fw_update

When updating, make sure you close the previous ncat connections to the bootloader. The fw_update script requires those domain sockets to be open. You can reconnect to them after.

```shell
cd tools
python3 ./fw_protect.py --infile ../firmware/gcc/main.bin --outfile ../firmware/gcc/protected.bin --version 0 --message "release message" 
# in attack phase, designs are in version 2. If you can get opponents bootloader to install version 1 you get a flag 
# --message is the release message
# in ../firmware/gcc/protected.bin, that has to be delievered
```

```shell
python3 ./fw_update.py --firmware ../firmware/gcc/protected.bin
```

## GDB DEBUGGING

```shell
cd tools
python3 ./bl_emulate.py --debug
# emulate with --debug flag
```

```shell
cd tools
./bl_gdb.sh
```

```shell
b main
# put a breakpoint at the main function
c
# continue until that breakpoint
b 187
# put a breakpoint at 187
c 
# continue until breakpoint
n
# run the next line of code
```

You can print whatever variables exist at that line of execution
```
print <varname>
```

```shell
# end all qemu processes
pkill -9 qemu
```