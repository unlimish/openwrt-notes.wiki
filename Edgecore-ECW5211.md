## UART access

ECW5211 has been embedded UART pins by Grove 4 pins on the PCB.

Recommended cable: [Grove turn 4pin - DuPont line mother cable (Amazon JP)](https://amzn.to/4l7Ooba)

| Baud rate | Data Bits | Stop Bits | Parity | Flow Control |
|---------|-----------|-----------|--------|--------------|
| 115200    | 8         | 1         | none   | none         |

> [!WARNING]
> DON'T PUT 5V! It will be damaged to the device.


### Enter U-boot command console

```shell
screen /dev/tty.usbserial-0001 115200
```

Power on the device, an once Hit any key to stop autoboot is visible hit Enter key

## Install openwrt

### Set device and TFTP server IP addresses
```shell
setenv ipaddr 192.168.1.11 # set the desired device IP address
setenv serverip 192.168.1.2 # set the desired TFTP server IP address
```


### Load the initramfs image via TFTP

``` shell
tftpboot 0x84000000 openwrt-ipq40xx-generic-edgecore_ecw5211-initramfs-uImage.itb # load Initramfs image
bootm # run the image from RAM
```


### Install to squashfs

```bash
scp --O openwrt-ipq40xx-generic-edgecore_ecw5211-squashfs-sysupgrade.bin root@192.168.1.1:/tmp
sysupgrade -n openwrt-ipq40xx-generic-edgecore_ecw5211-squashfs-sysupgrade.bin
```


Change `bootargs` and `bootcmd`

```shell
setenv bootargs 'ubi.mtd=rootfs'
setenv bootcmd 'bootipq'
saveenv
```

## ref
- [Edgecore ECW5211 L T - sartura/replica](https://github.com/sartura/replica/wiki/Edgecore-ECW5211-L-T)