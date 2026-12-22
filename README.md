# MF601STC_V02 (M9S / M9S-LCD / MF800-H907Pro) — Hardware EDL (9008) Test Point

Confirmed **hardware EDL (`05c6:9008`, `QHSUSB__BULK`)** entry procedure for the **`MF601STC_V02`** PCB (`MC3326 / 241030-EU-P`), commonly sold as **M9S / M9S-LCD** (also sharing the same PCB layout as [MF800-H907Pro](https://github.com/PTHyperdrive/MF800-H907Pro)).

This works **even on a hard-bricked device** where `SBL1` hangs before USB initialization and `DP -> GND` / reset button methods do **not** work.

---

## Hardware Confirmed
- **PCB:** `MF601STC_V02` (`MC3326 / 241030-EU-P`)
- **Model:** M9S / M9S-LCD (`MIFI601-JSWD`)
- **SoC:** Qualcomm `MSM8916-6VV` (Snapdragon 410)
- **eMCP:** SK Hynix `H9TQ32A4GTMC` (BGA-221, 4 GB eMMC = `7,634,944` × 512 B sectors + 512 MB RAM)
- **PMIC:** Qualcomm `PM8916`
- **Stock Android:** `msm8916_32_512-userdebug 4.4.4 KTU84P` (`MF601STC_LCD_V03_ZX_DD_TN_N_241017`)

---

## Test Point Location

The 4 square gold test pads are located along the board edge next to `TX` / `RX` (1.8 V UART) and `RES`:

| Pad | Color in photo | Measured state (no battery, USB only) | Function |
|---|---|---|---|
| Middle-top (unmarked square) | **Blue** | `0 V` (not shorted to GND) | **`FORCE_USB_BOOT` (`GPIO_37`, active-HIGH `1.8 V`)** |
| Right-top (labeled `FB`) | **Red** | `~1.8 V` | **`+1.8 V` source** |
| Bottom (labeled `RES`) | — | `~1.8 V` | Reset line |
| Left-top (unmarked square) | — | `0 V` (not shorted to GND) | Unused / not required |
| Round pads `TX` / `RX` | — | `1.8 V` UART | Serial console |

> **Note:** The 5 round pads along the opposite edge labeled `VCC RES CLK DATA GND` are for **SIM/eSIM**, **not** eMMC.

### Full PCB
![MF601STC_V02 full PCB](images/mf601stc_v02_full.jpg)

### Test point area
![MF601STC_V02 test point region](images/mf601stc_v02_region.jpg)

### Exact pads to bridge (Blue ↔ Red)
![MF601STC_V02 EDL test point](images/mf601stc_v02_edl_testpoint.jpg)

---

## How to Enter EDL (`05c6:9008`)

1. **Disconnect battery and USB cable.** Wait ~5 seconds.
2. Bridge the **Blue pad** (middle-top unmarked square) to the **Red pad** (`FB`, `+1.8 V`).
   - Using a **1–4.7 kΩ resistor** is recommended for safety, though a brief direct bridge worked on this board.
3. While holding the bridge, **plug in the USB cable**.
4. Hold for **2–3 seconds**, then **release**.
5. Verify the device enumerates as Qualcomm EDL mode:
   ```text
   idVendor=05c6, idProduct=9008, Product: QHSUSB__BULK
   Bus 001 Device XX: ID 05c6:9008 Qualcomm, Inc. Gobi Wireless Modem (QDL mode)
   ```

---

## Recovery Example (`bkerler/edl`)

```bash
# Verify connection and GPT
edl printgpt --loader=prog_emmc_firehose_8916.mbn

# Restore full raw eMMC backup (3.7 GB / 7,634,944 sectors)
edl wf full_emmc.bin --loader=prog_emmc_firehose_8916.mbn

# Reboot
edl reset --loader=prog_emmc_firehose_8916.mbn
```

---

## Important Warning
On `MF601STC_V02`, **do not overwrite** the stock `sbl1`, `rpm`, `tz`, `hyp`, or `cdt` partitions with generic OpenStick / ImmortalWrt `flash.zip` bootloaders — doing so causes `SBL1` to hang before USB initialization (hard brick). Always take a full eMMC dump first.

---

## Кратко (RU)
На плате **`MF601STC_V02`** (M9S / M9S-LCD, `MSM8916` + `H9TQ32A4GTMC`) для входа в аппаратный **EDL (`05c6:9008`)** даже при мёртвом `SBL1`:
1. Отключите АКБ и USB.
2. Замкните **синий** пятак (средний верхний неподписанный квадрат, `0 V`, `GPIO_37` / `FORCE_USB_BOOT`) на **красный** пятак (`FB`, `~1.8 V`) — лучше через резистор `1–4.7 кОм`.
3. Удерживая перемычку, подключите USB, подождите 2–3 секунды и отпустите.
4. Устройство определится как `05c6:9008` (`QHSUSB__BULK`).
5. Верхний ряд `VCC RES CLK DATA GND` — это **SIM/eSIM**, не eMMC.
