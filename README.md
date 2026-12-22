# TP-Link XZ000-G3 v1 Firmware (English) — ONT Lab variant successor

English firmware for the **TP-Link XZ000-G3 v1** GPON ONU (EcoNet EN7521SCU, 16 MB NOR, dual bank).

- Firmware version: `3.1.5 build 261222 Rel.sp4rkiop`
- Custom version: `sp4rkiop | ONT Lab 1.1`
- Full English web interface
- Tested on: XZ000-G3 (BR) V1

## Download

`XZ000-G3_EN_sp4rkiop_3.1.5_261222.bin`

SHA256:

```
945e2905c635789bcef5c887b2b0b95ca3e54dfcbcd562c9987d274592322a60
```

## How to flash

1. Open the ONU web UI (default `http://192.168.0.1`, admin / admin).
2. Go to **Management → Firmware Upgrade**.
3. Select the `.bin` file and upload.
4. The ONU writes the image and reboots (about 1–2 minutes).

After an upgrade the ONU may return to its default LAN address `192.168.1.1` with the default login. Set it back to your preferred network afterwards.

> Flash at your own risk. Do not cut power during the upgrade. The dual-bank design helps recovery, but a bad flash can still leave the device needing a serial console.

## Credits

- Custom firmware base: **ONT Lab** by Triple Oxygen — https://ont-lab.tripleoxygen.net
- Original device firmware: TP-Link XZ000-G3 v1
- English UI translation and version customization: sp4rkiop
