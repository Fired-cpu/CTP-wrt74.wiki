# Welcome to the CTP-wrt74 wiki!

> I don't have the time for making this more beautifil ( add stuffs etc ) so go suffer in this text hell.

---

## SPEACIAL ATTENTION NEEDED!!

**To compile OpenWRT image with (``make``), prepare a suitable Docker image or check if current gcc is compatible.** 

## To get the modify list: 
**Note:** Each versions/devices has differnet target list. Just modify what was shown in the command result!

**Before this**, Please do set up the Building environment as instructed by OpenWRT Developer guide. [Anchored Portal](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem)

## Get the repo:

First method ( clone branch ):

```
git clone -b sweetr74 --single-branch https://github.com/Fired-cpu/CTP-wrt74
# -b: branch
# --single-branch: clone only the specified (sweetr74) branch
```
Second method ( clone tag with ``checkout`` ):

```
git clone https://github.com/Fired-cpu/CTP-wrt74
git tag # list all tags ( Q for exit )
git checkout v25.12.1 #revert/ change the cloned to the specified tag.

## Get list:
```
grep -lri wdr6500 target/

# This will list the required file for building a device if you
# use the WDR6500 as base template ( this require modifying files and adding missing required stuff)
```

Result should be like this (on v25.12.1):
```
target/linux/ath79/image/generic-tp-link.mk
target/linux/ath79/dts/qca9561_tplink_tl-wdr6500-v2.dts
target/linux/ath79/generic/base-files/etc/board.d/02_network
target/linux/ath79/generic/base-files/etc/board.d/01_leds
```
## Modify:

### 1.``generic-tp-link.mk``:

```

endef
TARGET_DEVICES += tplink_tl-wdr6500-v2
# ADD this below this line

define Device/tplink_tl-wdr7400-v2
  $(Device/tplink-8mlzma)
  SOC := qca9561
  DEVICE_MODEL := TL-WDR7400
  DEVICE_VARIANT := v2
  DEVICE_PACKAGES := kmod-usb-core kmod-usb2 kmod-usb-ledtrig-usbport \
	kmod-ath9k kmod-ath10k-ct ath10k-firmware-qca988x-ct
  IMAGE_SIZE := 8000k
  KERNEL := kernel-bin | append-dtb | lzma | uImage lzma
  KERNEL_INITRAMFS := kernel-bin | append-dtb | lzma | uImage lzma
  TPLINK_HWID := 0x74000002
  TPLINK_HEADER_VERSION := 1
  SUPPORTED_DEVICES += tl-wdr7400-v2
endef
TARGET_DEVICES += tplink_tl-wdr7400-v2

#ADD this above this line

define Device/tplink_tl-wdr7500-v3
  $(Device/tplink-8mlzma)

```
### 2.``01-leds``:
 copy the wdr6500 profile and make it into wdr7400

### 3.Editing the ``.dts`` and ~~``02-networks``~~

For the ``.dts``:

change the offset of the 5G caldata: from 2000 to 5000, as for why modifying only this much? -> bc the fw find and read ART at this offset and range,duh. Not like manually intergrate it.

``02-networks`` only lists LED instruction for the LAN port (or the front LED idk)