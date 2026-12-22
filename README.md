# POCO F3 vendor files

Closed files that only the `alioth` phones need: POCO F3, Redmi K40 and Mi 11X. The camera, sound, sensors, vibration and thermal control do not work without them. There is no source code here, only finished files and the build rules that install them.

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates) · [Project notes](https://github.com/PocoF3Releases/Agents.md)

## What is different here

- **Camera from HyperOS.** The camera service and the tuning of every lens come from Xiaomi's HyperOS for the POCO F3. Two libraries carry small fixes: correct buffer sizes for each lens, and an error instead of a crash for incomplete camera requests.
- **Sound from HyperOS.** Xiaomi's audio service with the calibration set it expects, and the data for zooming sound while filming.
- **Vibration effects.** Short samples from Xiaomi's software for clicks and ticks, and the library that turns haptic audio into vibration.
- **Longer full speed in games.** The Gaming thermal profile limits the processor only once the phone is warm. The limits for a hot phone are Xiaomi's.
- **High brightness and heat.** Xiaomi's thermal service finds the switch of our kernel that turns off high brightness mode on a hot screen.
- **Proximity sensor.** The library no longer reports an error each time the sensor is idle.
- **Newer sensor files and data firmware** (IPA), also from HyperOS.

## Use it

Run this at the top of your Synkaeon source tree. The folder must not exist yet.

```sh
git clone -b cnb https://github.com/Synkaeon-Devices/vendor_xiaomi_alioth vendor/xiaomi/alioth
```

Use it together with [device_xiaomi_alioth](https://github.com/Synkaeon-Devices/device_xiaomi_alioth) and [vendor_xiaomi_sm8250-common-alioth](https://github.com/Synkaeon-Devices/vendor_xiaomi_sm8250-common-alioth) from the same branch. [All steps](https://github.com/PocoF3Releases)

## What is in it

| Path | What it holds |
| --- | --- |
| `proprietary/vendor/lib64/camera` | Camera tuning and image processing |
| `proprietary/vendor/etc/acdbdata` | Sound calibration |
| `proprietary/vendor/etc/thermal-*.conf` | Thermal profiles, encrypted by Xiaomi |
| `proprietary/vendor/etc/vibrator` | Vibration samples |
| `proprietary/vendor/firmware` | Firmware for the speakers, vibration motor, camera and data path |
| `Android.bp`, `alioth-vendor.mk` | Generated build rules |

## Change a file

Do not edit the build rules here. The list of files and every fix are in the device tree: [`proprietary-files.txt`](https://github.com/Synkaeon-Devices/device_xiaomi_alioth/blob/cnb/proprietary-files.txt) and [`extract-files.py`](https://github.com/Synkaeon-Devices/device_xiaomi_alioth/blob/cnb/extract-files.py). Change them there and generate this tree again, otherwise the next extraction removes your change.

The camera app has its own repository: [vendor_xiaomi_camera](https://gitlab.com/johnmart19/vendor_xiaomi_camera).

## Credits

Based on [TheMuppets/proprietary_vendor_xiaomi_alioth](https://github.com/TheMuppets/proprietary_vendor_xiaomi_alioth).

The files belong to Xiaomi, Qualcomm and their suppliers. They are only for these phones. This repository contains no license that lets you use them elsewhere.
