# MF601STC_V02 (M9S / M9S-LCD / MF601 / MF800-H907Pro) — Teardown, Hardware Notes & EDL (9008)

Full hardware teardown, PCB markings, pinout notes, stock firmware/DTB facts, and **confirmed hardware EDL (`05c6:9008`) test point** for the **`MF601STC_V02`** 4G LTE MiFi router (`MC3326 / 241030-EU-P`, **M9S / M9S-LCD**).

Related PCB reference: [PTHyperdrive/MF800-H907Pro](https://github.com/PTHyperdrive/MF800-H907Pro)

---

## Hardware Summary
- **Commercial Model:** M9S / M9S-LCD (`MIFI601-JSWD`, default IP `192.168.8.1`)
- **PCB Marking:** `MF601STC_V02` (`ZBX 02-05`, `E465280`, `HF01 Z02`, `94V-0`, `13U00004A`, `2440 TS02`)
- **Board Rear / Edge Marking:** `MC3326 / 241030-EU-P`
- **Antenna Marking:** `MF601_D_DX_PRX_V1.0`
- **SoC:** Qualcomm `MSM8916-6VV` (Snapdragon 410)
- **eMCP:** SK Hynix `H9TQ32A4GTMC` (BGA-221, 4 GB eMMC = `7,634,944` × 512 B sectors + 512 MB RAM)
- **PMIC:** Qualcomm `PM8916`
- **Wi-Fi / BT:** Qualcomm `WCN3620`
- **RF Transceiver:** Qualcomm `WTR4905`
- **PA:** `SMMI S5643-11`
- **microSD slot:** Unpopulated on this unit (pads present on PCB)
- **Custom cooling mod (on this unit):** Thick metal heatsink plate added over the CPU/SoC shield area, with the plastic housing trimmed to clear it.
- **Stock Android:** `msm8916_32_512-userdebug 4.4.4 KTU84P eng.hejiapeng.20241017 test-keys`
- **Stock Build Props:** `ro.build.cust_proj=YL_MF601_LCD`, `ro.build.sw.custom.version=MF601STC_LCD_V03_ZX_DD_TN_N_241017`, `gsm.version.baseband=MF601S-EU 20230102`

> All IMEI, MAC, SN, SSID suffix, barcode, and QR code values in the photos have been redacted.

---

## Photos

### Exterior Sticker & Antenna
| Cover Sticker (redacted) | Antenna `MF601_D_DX_PRX_V1.0` |
|---|---|
| ![cover_sticker](images/cover_sticker.jpg?raw=true) | ![antenna_prx](images/antenna_prx.jpg?raw=true) |

### Full PCB Overview (Shields ON / Rear LCD)
| Front (Shields ON, redacted) | Back (LCD, redacted) |
|---|---|
| ![pcb_front_shield_sticker](images/pcb_front_shield_sticker.jpg?raw=true) | ![pcb_back_lcd](images/pcb_back_lcd.jpg?raw=true) |

| Front (Shields removed area) | Front (Unshielded close-up 1) |
|---|---|
| ![pcb_front_overview](images/pcb_front_overview.jpg?raw=true) | ![pcb_front_unshielded_1](images/pcb_front_unshielded_1.jpg?raw=true) |

### Unshielded ICs & Key Board Areas
| Unshielded close-up 2 (`H9TQ32A4GTMC` / `MSM8916` / `PM8916`) | Top edge (`MC3326 / 241030-EU-P`, unpopulated microSD) |
|---|---|
| ![pcb_front_unshielded_2](images/pcb_front_unshielded_2.jpg?raw=true) | ![pcb_top_mc3326_microsd](images/pcb_top_mc3326_microsd.jpg?raw=true) |

| Silkscreen `MF601STC_V02`, SIM & `VCC RES CLK DATA GND` (SIM/eSIM!) | USB-C, `BAT`, `VBUS`, `DM`/`DP`, Power button |
|---|---|
| ![pcb_silkscreen_sim_esim](images/pcb_silkscreen_sim_esim.jpg?raw=true) | ![pcb_usb_bat_power](images/pcb_usb_bat_power.jpg?raw=true) |

---

## Hardware EDL (`05c6:9008`) Test Point

Works **even on a hard-bricked board** where `SBL1` hangs before USB init and `DP -> GND` / reset button methods fail.

| Test Point Area | Exact Pads to Bridge (Blue ↔ Red) |
|---|---|
| ![region](images/mf601stc_v02_region.jpg?raw=true) | ![edl_tp](images/mf601stc_v02_edl_testpoint.jpg?raw=true) |

### Measured Pad States (no battery, USB only)

| Pad | Color in photo | Resistance to GND (unpowered) | Voltage (USB connected) | Function |
|---|---|---|---|---|
| Middle-top (unmarked square) | **Blue** | Open (not GND) | `0 V` | **`FORCE_USB_BOOT` (`GPIO_37`, active-HIGH `1.8 V`)** |
| Right-top (`FB`) | **Red** | Open (not GND) | `~1.8 V` | **`+1.8 V` pull-up source** |
| Bottom (`RES`) | — | Open (not GND) | `~1.8 V` | Reset line |
| Left-top (unmarked square) | — | Open (not GND) | `0 V` | Unused / not required |
| Round pads `TX` / `RX` | — | — | `1.8 V` UART | Serial console |

> **Warning:** The 5 round pads on the opposite edge labeled `VCC RES CLK DATA GND` are **SIM/eSIM**, **not** eMMC.

### Steps to Enter EDL (`05c6:9008`)
1. Disconnect **battery** and **USB**. Wait ~5 seconds.
2. Bridge the **Blue pad** (middle-top unmarked square) to the **Red pad** (`FB`, `+1.8 V`) — using a `1–4.7 kΩ` resistor is recommended for safety.
3. While holding the bridge, **plug in USB**.
4. Hold for **2–3 seconds**, then **release**.
5. Check `lsusb` / `dmesg`:
   ```text
   idVendor=05c6, idProduct=9008, Product: QHSUSB__BULK
   Bus 001 Device XX: ID 05c6:9008 Qualcomm, Inc. Gobi Wireless Modem (QDL mode)
   ```

---

## Recovery with `bkerler/edl`

```bash
# Check GPT
edl printgpt --loader=prog_emmc_firehose_8916.mbn

# Restore full raw eMMC backup (3.7 GB / 0x748000 sectors)
edl wf full_emmc.bin --loader=prog_emmc_firehose_8916.mbn

# Reboot
edl reset --loader=prog_emmc_firehose_8916.mbn
```

---

## Hard-Brick Warning (`SBL1` / `CDT`)
Do **not** overwrite stock `sbl1`, `rpm`, `tz`, `hyp`, or `cdt` partitions on `MF601STC_V02` with generic OpenStick / ImmortalWrt `flash.zip` bootloaders. On this board they hang inside `SBL1` before USB initialization (no `05c6:9008`, no `18d1:d00d`, `DP -> GND` and Reset button stop working). Always back up the full eMMC (`full_emmc.bin`) before touching anything.

---

## Stock DTB Pinout Notes (for Linux / OpenWrt ports)
- LCD (`132x132` SPI): `blsp_spi3` (`spi@78b7000`, `GPIO8..11`), `RESET=GPIO25`, `DC=GPIO23`, `WLED`
- SIM / eSIM: `SIM_EN=24`, `SIM_SEL=49`, `ESIM_SEL=50`, `ESIM2_SEL=51`
- Buttons: `key_wps=107`, `key_freset=34`

---

## Кратко (RU)
Полный разбор платы **`MF601STC_V02`** (M9S / M9S-LCD, `MSM8916` + `H9TQ32A4GTMC` + `PM8916` + `WCN3620` + `WTR4905` + `S5643-11`):
- Все IMEI, MAC, SN, хвост SSID, штрих- и QR-коды на фото замазаны.
- **Аппаратный EDL (`05c6:9008`)**: замкнуть **синий** пятак (средний верхний неподписанный квадрат, `0 V`, `GPIO_37` / `FORCE_USB_BOOT`) на **красный** (`FB`, `~1.8 V`) до подключения USB, подержать 2–3 сек и отпустить.
- Верхние 5 круглых пятаков `VCC RES CLK DATA GND` — это **SIM/eSIM**, не eMMC.
- **Не перезаписывайте** родные `sbl1`/`rpm`/`tz`/`hyp`/`cdt` из сторонних `flash.zip` — гарантированный кирпич до инициализации USB.
- **Кастомный мод охлаждения:** толстая металлическая пластина на зону CPU/SoC, пластиковый корпус подпилен под неё.
