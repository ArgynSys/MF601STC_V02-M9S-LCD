# Stock Web UI (`WEB_V1.0.340#`) — MF601STC_V02 (M9S-LCD)

Documentation and redacted screenshots of the stock Android web admin panel served by `com.wowi.nanowebyl` (`/system/priv-app/cpeweb.apk`).

## Quick Access & Credentials

| Setting | Value | Source Property |
|---|---|---|
| Address (Wi-Fi / LAN) | **`http://192.168.8.1:8000`** *(port `8000`, not `80`)* | `persist.cpe.gw.ip` |
| Default Login Password | **`admin`** | `persist.web.login.password` |
| SIM Switch Password | **`zx`** | `persist.ufi.ft.simswitchpword` |
| Default Wi-Fi Password | **`1234567890`** | `persist.cpe.wifi.pword` |
| Default Language | English (`en`) | `persist.web.default.lang` |

Access over USB via ADB (no host LAN config required):
```bash
adb forward tcp:18080 tcp:8000
# Open http://127.0.0.1:18080/
```

---

## Sections

### 1. Overview
Shows hardware/software/web/baseband versions, connection status, uptime, and connected clients (`SN`, `IMEI`, `MAC`, and SSID suffix redacted).

- **HW Version:** `HW1.3`
- **SW Version:** `MF601STC_LCD_V03_ZX_DD_TN_N_241017`
- **Web Version:** `WEB_V1.0.340#`
- **Baseband:** `MF601S-EU 20230102`

![Overview](images/webui/overview.png?raw=true)

---

### 2. Wi-Fi AP Settings
Wi-Fi toggle, SSID name, SSID broadcast toggle, security mode (`WPA2_PSK`), password reveal, and QR code generator (SSID suffix redacted).

![Wi-Fi AP Settings](images/webui/wifi_ap.png?raw=true)

---

### 3. Advance Settings → Router
LAN IP (`192.168.8.1`), subnet mask (`255.255.255.0`), DHCP server toggle, DHCP pool (`192.168.8.2–192.168.8.254`), lease time (`3` hours), and Ethernet mode (`LAN`).

![Router Settings](images/webui/router.png?raw=true)

---

### 4. Advance Settings → Upgrade
Supports uploading a replacement Web Server APK (`cpeweb.apk`) or a full system update package with an MD5 checksum file.

![Upgrade](images/webui/upgrade.png?raw=true)

---

### 5. Advance Settings → System Password
Change the web UI login password (default: `admin`).

![System Password](images/webui/password.png?raw=true)

---

### 6. Advance Settings → Modify TTL & Band Select
Allows overriding TTL and locking LTE bands: **`B1`, `B3`, `B7`, `B8`, `B20`, `B38`, `B40`, `B41`**.

![Modify TTL and Band Select](images/webui/ttl_band.png?raw=true)

---

### 7. Advance Settings → Other
IMEI write field (password-protected, IMEI redacted), network mode selector (`4G`, `3/4G`, `3G`), reboot, factory reset, and basic status counters (`4G`, `WIFI`, `CID`, `BID`).

![Other Settings](images/webui/other.png?raw=true)

---

### 8. Supported Languages
English, Русский язык, España, Português, 中文.

![Languages](images/webui/languages.png?raw=true)
