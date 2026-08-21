### Welcome to the CTP-wrt74 wiki!

# So lah, want to know how i make this? ok bro.

> I don't have the time for making this more beautifil ( add stuffs etc ) so go suffer in this text hell.

---

## SPEACIAL ATTENTION NEEDED!!

For anyone might or not know, OpenWRT image builder use a specific gcc code (v25.12.1) that will only allow exact or a newer recent version of gcc compiler to be used. (Ex: gcc 13.3 requires gcc 13.3 or 14.1 ). Not too new or old, just arround that.

Lucky if you are on that version of gcc, if not then use a docker image come with that gcc version.

## 1.Find the requirement for a new device ( on different version ):

For that, please use linux or linux docker image, setup the build environment (check [this for Linux](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem)) and clone the desired openwrt version repo using (--single-branch) or (checkout).

After that, we are ready to find the criteria for adding new device, run:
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

For the ``generic-tp-link.mk`` and ``01.leds``, just open and reuse the line created for WDR6500 - relplacing anything relevant to WDR6500 to WDR 7400

``generic-tp-link.mk``:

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

For ``01-leds`` duplicate the wdr6500 lines and replace any ``wdr6500`` to ``wdr7400``

## Editing the ``.dts`` and ~~``02-networks``~~

For the ``.dts``:

change the offset of the 5G caldata: from 2000 to 5000, as for why modifying only this much? -> bc the fw find and read ART at this offset and range,duh. Not like manually intergrate it.