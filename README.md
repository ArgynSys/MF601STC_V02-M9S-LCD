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
- **Battery:** `815060AR` (`3.8 V`, `3000 mAh / 11.4 Wh`, max charge `4.35 V`, `GB 31241-2014`)
- **Bands (cover label):** LTE `B1 / B3 / B7 / B8 / B20 / B38 / B40 / B41`, 3G `B1 / B8`
- **Stock Web UI:** `com.wowi.nanowebyl` (`/system/priv-app/cpeweb.apk`, version **`WEB_V1.0.340#`**) — full screenshots & guide in [**WEB_UI.md**](WEB_UI.md). Listens on **TCP port `8000`** (not `80`), default IP `192.168.8.1:8000`, default login password **`admin`** (`persist.web.login.password`), SIM switch password **`zx`** (`persist.ufi.ft.simswitchpword`), default Wi-Fi password **`1234567890`** (`persist.cpe.wifi.pword`).
  - Languages: English, Русский, Español, Português, 中文.
  - Features: Overview, Wi-Fi AP (`WPA2_PSK`, QR code), Router/DHCP (`192.168.8.2–254`, 3h lease), APN, Channel Select, Upgrade (Web APK + System w/ MD5), System Password, **Modify TTL + Band Select (`B1/B3/B7/B8/B20/B38/B40/B41`)**, Other (`WRITE IMEI`, `4G / 3/4G / 3G` mode, reboot / factory reset).
- **Custom cooling mod (on this unit):** Thick metal heatsink plate added over the CPU/SoC shield area, with the plastic housing trimmed to clear it.
- **Stock Android:** `msm8916_32_512-userdebug 4.4.4 KTU84P eng.hejiapeng.20241017 test-keys`
- **Stock Build Props:** `ro.build.cust_proj=YL_MF601_LCD`, `ro.build.sw.custom.version=MF601STC_LCD_V03_ZX_DD_TN_N_241017`, `gsm.version.baseband=MF601S-EU 20230102`

> Quick access to stock Web UI over USB via ADB:
> ```bash
> adb forward tcp:18080 tcp:8000
> # Open http://127.0.0.1:18080/
> ```

> All IMEI, MAC, SN, SSID suffix, barcode, and QR code values in the photos have been redacted.

---

## Photos

### Exterior, LCD Dashboard, Battery & Antenna
| Front (LCD ON, redacted) | Battery `815060AR` & Band Label (redacted) |
|---|---|
| ![exterior_front_lcd_on](images/exterior_front_lcd_on.jpg?raw=true) | ![battery_and_band_label](images/battery_and_band_label.jpg?raw=true) |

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
Extracted from `boot.img` (`fdt_2.dts`, `MSM 8916 512MB MTP`) and confirmed via root `adb` (`/sys/kernel/debug/gpio`, `dmesg`, `/proc/cmdline`):
- **Root ADB trick on stock `userdebug`:** `adb shell` → `setprop service.adb.root 1 && busybox killall adbd` → reconnect `adb shell` (`uid=0(root)`).
- **Stock kernel cmdline panel arg:** `mdss_mdp.panel=1:spi:0:qcom,mdss_spi_st7735s_128128_cmd`
- **LCD (`132x132` RGB565 SPI, `st7735s 128128 command mode spi panel`):**
  - Bus: `blsp_spi3` (`spi@78b7000`, `SPI_MODE_0`, `CPHA=0`, `CPOL=0`, `CS_HIGH=0`, `16 MHz`), `MOSI=GPIO8`, `MISO=GPIO9`, `CS0=GPIO10`, `SCLK=GPIO11`
  - `RESET=GPIO25` (`1: 1 ms, 0: 10 ms, 1: 120 ms`), `DC=GPIO23`
  - Supplies: `vdd = 8916_l17 (2.85 V)`, `vddio = 8916_l6 (1.8 V)`
  - Backlight: `PM8916 WLED` (`bl_ctrl_wled`)
  - Resolution in stock DTB: `132x132` (`0x84x0x84`), init sequence starts with `0xFE 0xEF` (GalaxyCore-style unlock)
- **SIM / eSIM (`gpio-leds`, active-high, live stock state in `/sys/kernel/debug/gpio`, TLMM base `902`):**
  - `SIM_EN=GPIO24` (`gpio-926`, live stock state: **`out hi`**)
  - `SIM_SEL=GPIO49` (`gpio-951`, live stock state: **`out lo`**)
  - `ESIM_SEL=GPIO50` (`gpio-952`, live stock state: **`out lo`**)
  - `ESIM2_SEL=GPIO51` (`gpio-953`, live stock state: **`out lo`**)
  - *(Note: generic ImmortalWrt `mf601` DTS defaults `sim-en=off, sim-sel=on`, which is inverted relative to this unit's live stock state.)*
- **Buttons (`gpio-keys`, active-low):**
  - `key_wps=GPIO107` (`gpio-1009`), `key_freset=GPIO34` (`gpio-936`)
- **eMMC & Battery BMS (stock):**
  - eMMC: SK Hynix `H4G2a` (`manfid=0x90`, `oemid=0x14a`, `7,634,944` sectors × 512 B)
  - BMS profile: `qrd_skub_4v2_1400mAh`, `VOLTAGE_MAX_DESIGN=4200000`, constant `TEMP=250` (25.0 °C, no thermistor)

### Stock eMMC Partition Summary (`7,634,944` sectors × 512 B)
`modem` (p1, 64 MB), `sbl1`/`sbl1bak` (p2/p3, 512 KB), `aboot`/`abootbak` (p4/p5, 1 MB), `rpm`/`rpmbak` (p6/p7, 512 KB), `tz`/`tzbak` (p8/p9, 512 KB), `hyp`/`hypbak` (p10/p11, 512 KB), `pad` (p12, 1 MB), `modemst1`/`modemst2` (p13/p14, 1.5 MB), `misc` (p15, 1 MB), `fsc` (p16, 1 KB), `ssd` (p17, 8 KB), `splash` (p18, 10 MB), `DDR` (p19, 32 KB), `fsg` (p20, 1.5 MB), `sec` (p21, 16 KB), `boot` (p22, 16 MB), `system` (p23, 800 MB), `persist` (p24, 32 MB), `cache` (p25, 128 MB), `recovery` (p26, 16 MB), `userdata` (p27, ~2.48 GB).

---

## RF / Antenna (`PRX` vs `DRX`) & Macro PCB Notes

Closer macro inspection of the board edges (`MF601STC_V02` / `MC3326 241030-EU-P` / `ZBX 02-05 E465280`):

- **`PRX` (Primary LTE Receive/Transmit, top edge near `MC3326`):** 3 spring-finger RF contacts connecting to the main housing antenna (`50 Ω`, signal + GND), **plus** a circular gold RF/coax pad right beside them (normally covered by the thermal pad/shielding — see [prx_coax_pad.jpg](images/prx_coax_pad.jpg)). Together with the matching `DRX` coax pad, both `PRX` and `DRX` have dedicated external `50 Ω` RF feed pads for a **full MIMO 2×2** mod. Do **not** wire DC/LEDs to `PRX`, and do **not** run a second antenna in parallel on `PRX` without disconnecting the internal antenna first.
- **`DRX` (Diversity LTE Receive, bottom edge near USB-C):** 2 **unpopulated** spring-finger RF pads (`not connected` to the housing). Best candidate for adding a **second external 4G LTE (`700–2700 MHz`, `50 Ω`) antenna** for MIMO/diversity reception without disturbing `PRX`. Right beside `DRX` is a circular gold RF probe/coax test pad.
  - *Frequency note:* a `2.4 / 5 GHz` Wi-Fi antenna is poorly matched for LTE bands `B1/B3/B8/B20` (`800–2100 MHz`) — use it only on the `WCN3620` Wi-Fi PCB meander antenna (bottom corner beside the `BAT` connector), or as a `B7` (`2600 MHz`)-only experiment on `DRX`.
- **Unpopulated footprints & test pads:**
  - `ESIM2` & `ESIM3`: two unpopulated DFN8/eSIM footprints near the physical Nano-SIM slot (`SIM_EN=GPIO24`).
  - MicroSD / secondary slot outline directly above the Nano-SIM holder (unpopulated).
  - 5-pin round edge header labeled `VCC RES CLK DATA GND` (SIM/eSIM debug lines, **not** eMMC).
  - Side edge near the tactile button: labeled `RES TX RX` test pads (UART/reset).
  - Near USB-C: labeled `VBUS`, `DM`, `DP` test pads and 3-pin `BAT` (`+` / `-`) connector.

| `PRX` (coax RF pad + 3 springs) | `DRX` + `VBUS`/`DM`/`DP` + `BAT` + Wi-Fi meander | `RES` / `TX` / `RX` edge | SIM + unpopulated MicroSD |
| :---: | :---: | :---: | :---: |
| ![PRX coax RF pad](images/prx_coax_pad.jpg) | ![DRX and USB/BAT](images/drx_pads_usb_bat.jpg) | ![RES TX RX edge](images/uart_res_tx_rx_edge.jpg) | ![SIM and MicroSD](images/sim_microsd_closeup.jpg) |

---

## Кратко (RU)
Полный разбор платы **`MF601STC_V02`** (M9S / M9S-LCD, `MSM8916` + `H9TQ32A4GTMC` + `PM8916` + `WCN3620` + `WTR4905` + `S5643-11`):
- Все IMEI, MAC, SN, хвост SSID, штрих- и QR-коды на фото замазаны.
- **Аппаратный EDL (`05c6:9008`)**: замкнуть **синий** пятак (средний верхний неподписанный квадрат, `0 V`, `GPIO_37` / `FORCE_USB_BOOT`) на **красный** (`FB`, `~1.8 V`) до подключения USB, подержать 2–3 сек и отпустить.
- Верхние 5 круглых пятаков `VCC RES CLK DATA GND` — это **SIM/eSIM**, не eMMC.
- **Не перезаписывайте** родные `sbl1`/`rpm`/`tz`/`hyp`/`cdt` из сторонних `flash.zip` — гарантированный кирпич до инициализации USB.
- **Кастомный мод охлаждения:** толстая металлическая пластина на зону CPU/SoC, пластиковый корпус подпилен под неё.
