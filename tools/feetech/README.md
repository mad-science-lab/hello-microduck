# Feetech FD Debug Software and Lingying TTL Adapter(A)

> Unofficial English translation of the original. [中文原文](./README.zh-CN.md)

This directory contains the original, unmodified official Feetech Windows software package `FD1.9.8.5(250729).7z`. It has not been modified or run. After extracting it, run the FD program inside.

- Official source: https://gitee.com/ftservo/fddebug
- Package version: FD 1.9.8.5, file name dated 2025-07-29.
- SHA-256: `33b92ac03ff048238bb6455a96aec98e97f6c87a97903ac197406f6d937c7734`
- Upstream license: MIT, Copyright (c) 2024 FTServo. The full text is in `LICENSE` in this directory.
- The official package is for Windows. This repository's local SSH backend supports Mac / Windows / Linux. Do not run FD's Windows executable as a macOS app.

## Lingying can be used directly with FD

The Lingying TTL Adapter(A) is a USB-to-servo TTL bus adapter. To set the ID of a Feetech HD-1910-C001, you can use the official FD software in this directory directly. You do not need to switch to a Feetech-brand debug board for this.

1. Connect the computer and the Lingying board via USB. A COM port should appear. If it does not, check the model of the USB serial chip on the board, and install the matching driver according to the Lingying manufacturer's instructions. Do not install drivers at random just because of the "TTL" label.
2. Power the servo as described in the adapter's instructions, and check GND, power, and DATA. Connecting USB to the computer does not mean the servo's power is on. Do not use the RS-485 port as TTL.
3. **Connect only one servo at a time.** Use the `5264-3P → AMP2.0` debug cable, whose wire order you have verified, to connect the Lingying board and that servo. This cable is for a different purpose than the internal interconnect cable used in the assembled robot.
4. Extract the FD software, select the COM port for the device in Device Manager, set the baud rate to `1000000` (1 Mbps), then open the port and search.
5. When one servo is found, stop searching, select that servo, go to the parameters/programming page, change the ID to the target number, and write and save it. Never connect multiple servos with the same factory ID at once to change IDs.
6. Power off and back on, then search again using the new ID. Confirm that the model and position feedback are normal. If model recognition looks wrong, first check with the latest official version. Do not import parameters from other models.
7. While the servo is not yet installed in the frame and the horn can move freely, use position control to move it slowly to `2048`. After confirming the readback, attach the ID label, then unplug it and move on to the next one. Do not use "calibrate center" to rewrite the encoder offset in place of moving to 2048.

The numbering is based on the duck's own left and right, viewed from behind (the duck facing away from you):

| Part | ID order |
|---|---|
| Left leg | 20 yaw, 21 side swing, 22 hip pitch, 23 knee, 24 ankle |
| Right leg | 10 yaw, 11 side swing, 12 hip pitch, 13 knee, 14 ankle |
| Head | 30 neck, 31 nod, 32 head turn, 33 head tilt, 34 mouth |

If you cannot find a servo by search, check the following in order: whether the COM port appears, whether the port is occupied by other software, whether the baud rate is 1 Mbps, whether the servo has power, and the wire order and contact. When finished, close the FD serial port. Do not let two programs use the same adapter at once.
