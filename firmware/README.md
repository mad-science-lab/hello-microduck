# Hello MicroDuck Firmware R1 Preview

> Unofficial English translation of the original. [中文原文](./README.zh-CN.md)

If you use the R3 system card, see also the [Hello R3 V360 add-on package](V360.md).

This firmware is based on the R1 system image of the community project `kissqy/Microduck-kissqy`, and is adapted for the Radxa ZERO 3W and the Feetech HD1910 assembly that matches that image. The community image is based on Pollen Robotics' official Microduck 0.15.1. This is not an official release.

## Changes

1. **Boot configuration write fix**: automatically applies the `repair-armbian-env.py` script, which was originally not included in the release package of the community source. The Armbian USB storage optimization function only writes the boot configuration when its contents change, and uses a synchronized, atomic replacement. This reduces the risk of the configuration becoming empty after a restart or power loss. This does not guarantee a fix for power, TF card, or other boot failures.
2. **Unified default password**: the `radxa` login and the first-time Wi-Fi setup hotspot both use the unified password specified by the user. The first-time hotspot setup does not require setting a new system password. The login password hash and the hotspot-derived key are injected at build time through an encrypted GitHub Actions Secret. The source code does not store the password or derived key. After flashing the card, you can still change the system password yourself with `passwd`.
3. **Camera pixel calibration**: rotation of 0/90/180/270°, left-right and up-down mirroring, and ±45° fine adjustment. Apply in this order: direction first, then mirroring, and finally fine adjustment. The transform is done before media splitting, so WebRTC, the raw `media.frame`, screenshots, the JPEG/H264 streams, and detection all use the same image. The metadata reports the transformed dimensions and `rotate=0`, which avoids rotating twice.

The calibration is saved to `/etc/robot/camera-calibration.json` and is still read after a restart. If saving fails or the camera fails to restart, the original configuration is restored. Fine adjustment keeps the frame size, and may produce black borders and cropping. After the transform, the camera intrinsics in the sensor's raw coordinate system are no longer published. Visual localization applications need to recalibrate the intrinsics.

The motion service in the base image is still R17 V164 / control.40. What was recompiled this time is `mediad`, based on V167 source code. This does not claim that the whole motion firmware has been upgraded to V167.

## Flashing and use

1. From this project's Release, download `hello-microduck-zero3w-r1-preview.img.xz` and `SHA256SUMS`, and verify the SHA256.
2. Use the custom image feature of Armbian Imager to flash the TF card. Flashing overwrites all data on the selected card.
3. After powering on, connect to the `Microduck-kissqy` hotspot using the unified default password specified for this release. Visit `http://10.42.0.1:8088` to configure your home Wi-Fi. The system user is `radxa`, and the login password is the same unified default password.
4. Use SSH from your computer to set up the calibration backend tunnel. Replace `机器人IP` with the actual address:

   ```bash
   ssh -N -L 127.0.0.1:8091:127.0.0.1:8091 radxa@机器人IP
   ```

5. Keep the SSH window open, open `http://127.0.0.1:8091` in your browser, and save and apply the calibration. The page operates the mainboard files directly and is not saved as a browser preview setting. SSH uses the same system password. The backend service only listens on the mainboard's loopback address.
6. In the original controller, reconnect the camera and set the original controller's **preview rotation to 0°**. This firmware rotates the actual image 90° clockwise by default.

The pixel transform has an extra computational cost. Upstream testing found that high-resolution software rotation caused temperature increases and frame drops. This image uses the `360p30` that the existing firmware supports by default. We recommend first verifying the temperature and actual frame rate before increasing the image quality.

## Build and verification

The `Hello firmware` GitHub Actions workflow checks out a pinned upstream commit, applies the patches, runs the Linux boot-write fault test, the calibration persistence/restore test, and a real GStreamer pixel-transform test. It then compiles the ARM64 `mediad` and builds the image.

Pinned inputs:

- Source: `kissqy/Microduck-kissqy@fc0cb40ad6c8da3628e0404abb45035b53bcbe16`
- Base image: `microduck-zero3w-0.15.1-R1.img.xz`
- Base image SHA256: `75da978b5d56acd9e4146256431732381de84523bb683e4ab7ac9f0580a7bce5`
- Rust: 1.99.1; output: AArch64 Linux ELF.

During image generation, the boot files, kernel/device-tree links, password hash, Wi-Fi setup page, and service enablement status are checked. The compiled program is loaded in the image's own userspace and its plugin is checked. After unmounting, a read-only ext4 check is run.

**This is a preview version that has not yet been acceptance-tested by flashing a new image on a real robot.** Passing software tests, file system checks, and dynamic library loading does not replace a mainboard boot test. After flashing, confirm: normal multiple restarts, reasonable controlled power-loss restarts, network and SSH recovery, calibration persistence, consistency across all image consumers, and temperature/frame rate. Existing cards that cannot boot cannot be repaired by a userspace update package; they need offline recovery or re-flashing.

## Sources and license

The community and official license boundaries are retained. The firmware Rust workspace is Apache-2.0. The Armbian boot script patch is GPL-2.0-only. The community-original provisioning pages, controller, and some models in the base image are used under their original licenses. This version is for personal, non-commercial testing and does not re-license any upstream content.

- [Community project and per-component licenses](https://github.com/kissqy/Microduck-kissqy/blob/main/LICENSE)
- [Community image R1 notes](https://github.com/kissqy/Microduck-kissqy/blob/main/docs/releases/public-image-r1.md)
- [Official Microduck](https://github.com/pollen-robotics/microduck)

The calibration code, build scripts, and tests newly written in this directory are released under Apache-2.0. Modifications to existing upstream files follow their respective licenses.
